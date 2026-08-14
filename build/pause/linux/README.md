# pause / linux — 源码解读与原理笔记

本目录包含两个 C 源文件：

| 文件 | 用途 |
|------|------|
| `orphan.c` | 测试工具：制造孤儿进程，验证 PID 1 能否正确回收僵尸 |
| `pause.c`  | Kubernetes infra 容器主程序，充当 Pod 的 PID 1 |

---

## 一、背景：为什么需要这两个文件

### 1.1 Linux 进程树与 PID 1 的特殊性

每个 Linux 进程都有父进程（ppid）。进程退出后，内核不会立即销毁它的进程表项（`task_struct`），而是保留退出码等信息，等父进程调用 `wait()` 来"收尸"。在被收尸之前，已退出的进程处于 **僵尸状态**（`Z`，`ps` 里显示 `<defunct>`）。

PID 1 有两个特殊规则：

1. **孤儿收养**：当父进程先于子进程退出，子进程成为孤儿，内核自动将其 ppid 改为 1，挂到 PID 1 的子进程链表下。PID 1 负责调用 `wait()` 收割这些孤儿的退出状态。
2. **信号豁免**：未被显式捕获的信号（包括 SIGTERM）对 PID 1 默认无效，内核不会强制终止它。

### 1.2 容器中的问题

在普通 Linux 上，PID 1 是 `systemd` / `init`，天生带 `wait()` 循环，孤儿进程总能被清理。

但容器里，`CMD ["node", "server.js"]` 让业务进程成为 PID 1。`node`、`java`、`python` 这些应用不实现 `wait()` 循环，孤儿进程退出后变成**永久僵尸**，持续占用进程表条目（PID 资源）。系统 PID 上限默认约 32768，耗尽后无法 fork 新进程，Pod 出现诡异崩溃。

---

## 二、orphan.c — 僵尸进程测试工具

```c
int main() {
  pid_t pid = fork();
  if (pid == 0) {
    while (getppid() > 1)   // 子进程：轮询父进程是否还活着
      ;
    printf("Child exiting: pid=%d ppid=%d\n", getpid(), getppid());
    return 0;
  } else if (pid > 0) {
    printf("Parent exiting: pid=%d ppid=%d\n", getpid(), getppid());
    return 0;               // 父进程：直接退出，没有调用 wait()
  }
  perror("Could not create child");
  return 1;
}
```

### 执行流程

```
fork()
├── 父进程 (pid > 0)：打印消息，直接 return 0，没有 wait()
└── 子进程 (pid == 0)：
      while (getppid() > 1)   ← 父进程活着时，ppid 是父进程 PID (>1)，循环等待
      父进程退出后，内核把子进程 ppid 改为 1（过继给 init）
      getppid() 返回 1，循环退出
      子进程打印消息，正常退出
      → 子进程变为僵尸，等待 PID 1 调用 wait() 收割
```

### 测试意义

在 Pod 里运行此程序后执行 `ps aux | grep Z`：

- **有僵尸**：容器内 PID 1 没有正确实现进程回收，需要加 `tini`
- **无僵尸**：PID 1 行为正确

---

## 三、pause.c — Kubernetes infra 容器

### 3.1 为什么 Pod 需要 pause 容器

Kubernetes Pod 让多个容器共享同一个**网络命名空间**（同一 IP、同一套端口）。Linux 命名空间必须依附于某个进程存在，进程消失命名空间就消失，Pod 的 IP 随之消失。

**pause 容器就是命名空间的锚点进程**：

```
kubelet 启动 Pod 流程：
1. 创建 pause 容器（PID 1）
2. pause 持有网络命名空间（netns）
3. CNI 插件在此 netns 内配置 eth0、IP、路由
4. 业务容器 A、B 加入 pause 的 netns（共享同一 IP）
5. 业务容器崩溃重启 → pause 还活着 → netns 不销毁 → IP 不变
```

### 3.2 代码逐块解读

#### sigdown — 优雅退出

```c
static void sigdown(int signo) {
  psignal(signo, "Shutting down, got signal");
  exit(0);
}
```

注册为 SIGINT 和 SIGTERM 的处理函数。**必须显式注册**，否则由于 PID 1 的信号豁免规则，Kubernetes 发送的 SIGTERM 会被内核忽略，pause 永远不会退出。

#### sigreap — 回收僵尸进程

```c
static void sigreap(int signo) {
  while (waitpid(-1, NULL, WNOHANG) > 0)
    ;
}
```

注册为 SIGCHLD 的处理函数。子进程退出时内核向父进程（pause）发 SIGCHLD，`sigreap` 被触发，循环调用 `waitpid` 清理所有已退出的子进程：

- `-1`：等待任意子进程
- `WNOHANG`：非阻塞，没有僵尸则立即返回
- `SA_NOCLDSTOP`：只在子进程**终止**时触发，暂停/继续（SIGSTOP/SIGCONT）时不触发

#### 无限 pause() 循环

```c
for (;;)
  pause();
```

`pause()` 是系统调用，将进程置于可中断睡眠，CPU 占用为零，直到收到信号才返回。

- 收到 SIGCHLD → `sigreap` 处理完 → `pause()` 返回 → 循环再次 `pause()`
- 收到 SIGTERM → `sigdown` 调用 `exit(0)` → 不回来

#### getpid() == 1 检查

```c
if (getpid() != 1)
  fprintf(stderr, "Warning: pause should be the first process\n");
```

只打警告不报错（注释说明 pause 也在非 infra 场景下使用）。正常工作时 pause 必须是 PID 1，才能接收孤儿进程、让信号机制正确工作。

### 3.3 信号处理总览

| 信号 | 触发场景 | 处理函数 | 目的 |
|------|----------|----------|------|
| SIGTERM | kubectl delete pod / 滚动更新 | sigdown | 让 pause 干净退出 |
| SIGINT  | Ctrl+C 等终止场景 | sigdown | 同上 |
| SIGCHLD | 任意子进程退出 | sigreap | 回收僵尸进程 |

---

## 四、操作系统层面原理

### 4.1 fork() 内核执行流程

```
用户态调用 fork()
  → syscall 陷入内核 → do_fork() / kernel_clone()
  → 分配新 task_struct，深度拷贝父进程字段
  → COW 内存：共享物理页，页表项标为只读，写时才真正复制
  → 从 PID 位图分配新 PID，插入全局进程链表
  → 返回两次：子进程得到 0，父进程得到子进程 PID
```

### 4.2 进程状态机

```
fork() 创建
    ↓
  RUNNING（R）← 在 CPU 上执行，或在运行队列等待
    ↓ 阻塞 syscall / 等待 I/O
  SLEEPING（S）← 可被信号唤醒
    ↓ exit()
  ZOMBIE（Z）← 资源已释放，task_struct 保留退出码，等待父进程 wait()
    ↓ 父进程调用 wait()
  彻底消亡，PID 被回收
```

### 4.3 exit() 时内核做了什么

1. 释放用户态资源（fd、内存映射）
2. 将所有子进程 ppid 改为 1（过继给 init）
3. 保存退出码到 `task_struct.exit_code`
4. 向父进程发 SIGCHLD
5. 状态改为 `EXIT_ZOMBIE`，**不释放** `task_struct`
6. 调度器切走，永不再获得 CPU

### 4.4 僵尸进程的本质

进程退出后内核保留 `task_struct` 是为了让父进程能读取退出码。父进程调用 `wait()` 读走退出码后，内核才彻底删除条目，回收 PID。父进程永远不调用 `wait()` → `task_struct` 永久残留 → PID 资源泄漏。

### 4.5 写时复制（CoW）与页中断

`fork()` 不立即复制物理内存，而是把父子进程所有可写的页表项（PTE）都改为只读。当任意一方尝试写入：

1. MMU 发现 PTE 只读，触发**缺页中断**（Page Fault，第 14 号 CPU 异常）
2. 内核 `do_page_fault()` 识别这是 CoW 场景
3. 分配新物理帧，复制原页内容
4. 将写入方的 PTE 指向新帧并改为可写
5. 返回用户态，重试写指令，成功

整个 CoW 机制的底层实现就是**缺页中断**。

---

## 五、pause 容器在 Kubernetes 网络中的角色

### 5.1 CNI 插件配置了什么

每当 Pod 创建，CNI 插件（如 Flannel、Calico）在 pause 持有的 netns 内执行以下操作：

**创建 veth pair（虚拟网线）**

```
Pod 命名空间内：  eth0  ══════════  vethXXXXXX  → 宿主机，接到 cni0 网桥
```

**分配 IP 并配置路由**

```bash
# Pod 命名空间内
ip addr add 10.244.1.5/24 dev eth0
ip route add default via 10.244.1.1 dev eth0  # 网关 = cni0 网桥地址
```

**在宿主机路由表写入跨节点路由**

```
10.244.1.0/24  dev cni0          # 本节点 Pod，走本地网桥
10.244.2.0/24  via 192.168.1.11  # 去节点2 的 Pod，下一跳是节点2 物理 IP
```

### 5.2 Linux 网桥（Bridge）

`cni0` 是宿主机上的软件二层交换机，等同于一台虚拟交换机：

- 维护 FDB（MAC 地址表），记录"哪个 MAC 在哪个端口（veth）"
- 收到目标 MAC 未知的帧 → 洪泛（发给所有端口）
- 收到已知 MAC 的帧 → 精准单播转发
- `cni0` 本身有 IP（如 `10.244.1.1`），作为 Pod 子网的默认网关

**同节点 Pod 通信路径（纯二层，不经过 IP 层）：**

```
Pod A eth0 → veth → cni0（查 FDB）→ veth → Pod B eth0
```

**跨节点 Pod 通信（以 Flannel VXLAN 为例）：**

```
Pod A eth0 → veth → cni0 → flannel.1（VXLAN 封装）→ 物理网卡
  → 物理网络 → 节点2 物理网卡 → flannel.1（解封装）→ cni0 → Pod C eth0
```

VXLAN 封装结构：
```
[ 外层 IP: 节点1 → 节点2 ][ UDP 8472 ][ VXLAN 头 ]
[ 内层 IP: Pod A → Pod C ][ 实际数据 ]
```

### 5.3 Pod 网络完整拓扑

```
Pod A (10.244.1.5)    Pod B (10.244.1.7)
    eth0                  eth0
     ‖                     ‖
  vethAAA               vethBBB
     └──────────┬──────────┘
           cni0 (10.244.1.1)  ← 软件网桥，也是网关
                 │
          宿主机路由表
                 │
         flannel.1 (VXLAN)
                 │
           物理网络 eth0
                 │
         节点2 flannel.1
                 │
           cni0 (10.244.2.1)
                 │
         Pod C (10.244.2.8)
```

---

## 六、常见问题与解决方案

### 容器内出现僵尸进程

**原因**：PID 1 是业务进程，没有实现 `wait()` 循环。

**解决**：

```dockerfile
# 方案一：使用 tini 作为 init
RUN apt-get install -y tini
ENTRYPOINT ["tini", "--"]
CMD ["your-app"]

# 方案二：Dockerfile CMD 用 exec 格式，让应用直接成为 PID 1
CMD ["java", "-jar", "app.jar"]   # 正确
# CMD java -jar app.jar           # 错误：shell 成为 PID 1，java 是子进程

# 方案三：启动脚本最后用 exec 替换进程
exec java -jar app.jar
```

### SIGTERM 无法优雅停机

**原因**：使用了 shell 格式的 CMD，`/bin/sh -c` 不转发信号给子进程。

**解决**：改用 exec 格式，或在启动脚本末尾使用 `exec`。

### 跨节点 Pod 不通

**排查顺序**：
1. 检查 CNI 插件是否正常运行（`kubectl get pods -n kube-system`）
2. 检查宿主机路由表（`ip route show`）
3. 检查 flannel/calico 跨节点路由是否写入
4. 检查 iptables FORWARD 链是否有 DROP 规则（`iptables -L FORWARD`）

---

## 七、参考

- [Kubernetes pause 容器源码](https://github.com/kubernetes/kubernetes/tree/master/build/pause)
- [Linux `fork(2)` man page](https://man7.org/linux/man-pages/man2/fork.2.html)
- [Linux `waitpid(2)` man page](https://man7.org/linux/man-pages/man2/waitpid.2.html)
- [CNI 规范](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Flannel 网络模型](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md)
