# Kubernetes 源码目录说明

这份文档用于快速认识 `D:\kubernetes` 根目录下各个目录和文件的作用。它不是官方文档的替代品，更像是第一次读 Kubernetes 源码时的地图。

## 先看哪里

如果只是想知道各组件从哪里启动，优先看：

```text
cmd/
pkg/
staging/
hack/
build/
```

常见入口：

```text
cmd/kube-apiserver/              kube-apiserver 入口
cmd/kube-controller-manager/     kube-controller-manager 入口
cmd/kube-scheduler/              kube-scheduler 入口
cmd/kubelet/                     kubelet 入口
cmd/kube-proxy/                  kube-proxy 入口
cmd/kubectl/                     kubectl 入口
cmd/kubeadm/                     kubeadm 入口
```

Kubernetes 的很多核心实现不直接放在 `cmd/`，`cmd/` 更多是程序入口和命令装配，真正逻辑通常会继续进入 `pkg/`、`staging/src/k8s.io/*`。

## 目录说明

### `.github/`

GitHub 相关配置目录，包括 issue/PR 模板、工作流、机器人配置等。主要服务于 Kubernetes 在 GitHub 上的协作流程。

### `.idea/`

JetBrains IDE，例如 GoLand/IntelliJ 的项目配置目录。这个目录通常是本机 IDE 生成的，不属于 Kubernetes 官方源码核心逻辑。

### `api/`

Kubernetes API 相关的规则、OpenAPI 校验、兼容性检查数据等。这里不是所有 API 类型定义的唯一位置，但会包含 API 规则校验、异常列表、swagger/openapi 相关内容。

常见用途：

```text
api/api-rules/                  API 规则和例外列表
api/openapi-spec/               OpenAPI 规格相关文件
```

### `build/`

构建系统相关脚本和 Docker 构建配置。`make`、`make quick-release`、镜像打包、release tar 包生成等都会用到这里的逻辑。

重要文件：

```text
build/root/Makefile             顶层 Makefile 实际包含的主要规则
build/README.md                 构建系统说明
build/release.sh                release 构建入口
build/common.sh                 构建公共变量和函数
build/lib/                      release、镜像、版本等构建函数
build/server-image/             kube-apiserver 等组件镜像 Dockerfile
```

构建产物一般输出到：

```text
_output/
```

### `CHANGELOG/`

各个 Kubernetes 版本的变更日志。每个大版本通常有对应的 changelog 文件，例如 `CHANGELOG-1.xx.md`。

### `cluster/`

集群部署、启动、测试辅助脚本和不同云/环境的部署模板。早期 Kubernetes 自带较多集群部署脚本，这里保留了很多相关逻辑。

常见内容：

```text
cluster/kubectl.sh              使用源码构建出的 kubectl 的包装脚本
cluster/gce/                    GCE 相关集群脚本
cluster/addons/                 集群插件、DNS、监控等部署清单
```

### `cmd/`

Kubernetes 各个二进制程序的入口目录。每个子目录通常对应一个最终可执行文件。

主要组件：

```text
cmd/kube-apiserver/             API Server 程序入口
cmd/kube-controller-manager/    控制器管理器入口
cmd/kube-scheduler/             调度器入口
cmd/kubelet/                    节点 agent 入口
cmd/kube-proxy/                 Service 网络代理入口
cmd/kubeadm/                    kubeadm 集群安装工具入口
cmd/kubectl/                    kubectl 命令行工具入口
cmd/kubectl-convert/            kubectl convert 工具入口
cmd/kubemark/                   性能/规模测试相关工具入口
```

读源码时可以从这里追踪启动流程，但不要停在这里。多数核心逻辑会被委托到 `pkg/` 或 `staging/` 下的包。

### `docs/`

仓库内文档。Kubernetes 的主要用户文档在 `kubernetes/website` 仓库，但这个目录仍会放一些开发、设计、说明性质的文档。

### `hack/`

开发、测试、生成代码、校验、构建辅助脚本的大本营。Kubernetes 很多维护流程不是手写命令，而是通过 `hack/` 里的脚本封装。

常见内容：

```text
hack/lib/                       Bash 公共函数库
hack/make-rules/                make 目标背后的实际脚本
hack/update-*.sh                生成代码、文档、依赖等更新脚本
hack/verify-*.sh                CI/提交前校验脚本
hack/local-up-cluster.sh        本地拉起一个开发用 Kubernetes 集群
hack/boilerplate/               license header 检查模板
```

注意：很多生成文件不要手工改，应该运行对应的 `hack/update-*.sh` 或 `make update`。

### `LICENSES/`

依赖和项目许可证相关文件，服务于 license 合规检查。

### `logo/`

Kubernetes logo 资源。

### `pkg/`

Kubernetes 核心业务逻辑目录之一。大量内部实现都在这里，例如调度、控制器、kubelet、registry、API server 内部逻辑等。

常见方向：

```text
pkg/kubelet/                    kubelet 核心逻辑
pkg/scheduler/                  调度器核心逻辑
pkg/controller/                 内置控制器逻辑
pkg/registry/                   API 资源存储和 REST 策略
pkg/apis/                       Kubernetes 内部 API 类型
pkg/api/                        API 相关辅助逻辑
pkg/proxy/                      kube-proxy 相关实现
pkg/kubectl/                    kubectl 中仍保留在主仓库内的逻辑
```

一般来说，读组件实现时：

```text
cmd/xxx -> pkg/xxx 或 staging/src/k8s.io/xxx
```

### `plugin/`

插件相关代码。Kubernetes 历史上有多类插件机制，例如认证、授权、准入控制、云厂商、卷插件等。部分实现会放在这里。

常见关注点：

```text
plugin/pkg/admission/           admission 插件
plugin/pkg/auth/                auth 相关插件
```

### `staging/`

非常重要。这里是 Kubernetes 拆分出去的 `k8s.io/*` 组件库的源码源头。

例如：

```text
staging/src/k8s.io/api
staging/src/k8s.io/apimachinery
staging/src/k8s.io/apiserver
staging/src/k8s.io/client-go
staging/src/k8s.io/kubectl
staging/src/k8s.io/code-generator
```

这些目录会被发布成独立 module。`go.mod` 里很多 `k8s.io/... v0.0.0` 依赖，会通过 `go.work` 或 `replace` 指向这里的本地源码。

读源码时要记住：

```text
staging/src/k8s.io/client-go    客户端库源码
staging/src/k8s.io/apimachinery API machinery 基础库
staging/src/k8s.io/apiserver    apiserver 通用框架
staging/src/k8s.io/kubectl      kubectl 主体逻辑
```

### `test/`

测试代码和测试资源。包括 e2e、集成测试、测试镜像、测试 fixture 等。

常见内容：

```text
test/e2e/                       端到端测试
test/integration/               集成测试
test/e2e_node/                  节点级 e2e 测试
test/images/                    测试镜像源码
test/fixtures/                  测试数据
```

### `third_party/`

第三方工具、patch、fork 或构建时需要的外部资源。不是 Go module vendor 的主目录，更多是构建/生成/集成时的第三方补充内容。

### `vendor/`

Go 依赖 vendor 目录。Kubernetes 使用 vendor 固定依赖，构建时通常从这里取依赖，而不是临时去网络下载所有依赖。

不要随便手工改 `vendor/`。更新依赖通常需要按仓库规则使用：

```text
hack/pin-dependency.sh
hack/update-vendor.sh
```

## 根目录文件说明

### `.generated_files`

记录生成文件相关信息，用于代码生成或校验流程。

### `.gitattributes`

Git 属性配置，例如换行、diff、语言识别等规则。

### `.gitignore`

Git 忽略规则，例如 `_output/`、临时文件、IDE 文件等。

### `.go-version`

声明推荐/要求的 Go 版本。当前源码使用 Go 1.26。

### `AGENTS.md`

给自动化编码助手或贡献者的本仓库规则说明。这里明确了生成文件、`go.mod/go.work`、`staging`、license header 等约束。

### `CHANGELOG.md`

顶层 changelog 入口，通常会指向 `CHANGELOG/` 下的具体版本日志。

### `code-of-conduct.md`

社区行为准则入口。

### `CONTRIBUTING.md`

贡献指南入口，说明如何参与 Kubernetes 开发，通常会进一步指向 community 仓库。

### `go.mod`

主 Go module 文件：

```text
module k8s.io/kubernetes
```

注意：Kubernetes 的 `go.mod` 是生成/维护流程控制的文件，不建议直接手工 `go mod tidy`。

### `go.sum`

Go module 校验和文件，记录依赖版本的哈希。

### `go.work`

Go workspace 文件。它把根模块和 `staging/src/k8s.io/*` 下的多个 module 组织成一个工作区。

这个文件很关键。没有它，IDE 或 `go list` 可能会把 `k8s.io/client-go v0.0.0` 当成远端版本去找，从而报：

```text
invalid version: unknown revision v0.0.0
```

### `go.work.sum`

Go workspace 的校验和补充文件。

### `LICENSE`

Kubernetes 主许可证，Apache License 2.0。

### `Makefile`

顶层 make 入口。这个文件很短，主要包含：

```text
include build/root/Makefile
```

真正的 make 规则在 `build/root/Makefile`。

常用命令：

```text
make
make help
make test WHAT=./pkg/kubelet
make verify
make update
make quick-release
```

### `OWNERS`

根目录代码所有者配置。Kubernetes 使用 OWNERS 机制管理 reviewer、approver、label 等。

### `OWNERS_ALIASES`

OWNERS 中可复用的人员组别名。

### `README.md`

项目总入口说明，介绍 Kubernetes 是什么、如何开始使用、如何开始开发。

### `SECURITY_CONTACTS`

安全问题联系人列表。

### `SUPPORT.md`

支持渠道说明，告诉用户遇到问题时应该去哪里求助。

## 构建输出目录

源码刚 clone 下来时通常没有 `_output/`，执行构建后会生成：

```text
_output/
```

普通开发构建：

```text
make
```

主要生成二进制，常见位置：

```text
_output/bin/
_output/local/bin/
_output/local/bin/<os>/<arch>/
```

release 构建：

```text
make quick-release
```

常见产物：

```text
_output/release-tars/
_output/release-stage/
_output/release-images/
```

## 推荐阅读路线

### 看 kube-apiserver

```text
cmd/kube-apiserver/
pkg/controlplane/
pkg/registry/
staging/src/k8s.io/apiserver/
staging/src/k8s.io/apimachinery/
```

### 看 kubelet

```text
cmd/kubelet/
pkg/kubelet/
pkg/volume/
pkg/probe/
staging/src/k8s.io/cri-api/
```

### 看 scheduler

```text
cmd/kube-scheduler/
pkg/scheduler/
pkg/scheduler/framework/
```

### 看 controller-manager

```text
cmd/kube-controller-manager/
pkg/controller/
```

### 看 kubectl/client-go

```text
cmd/kubectl/
staging/src/k8s.io/kubectl/
staging/src/k8s.io/client-go/
staging/src/k8s.io/cli-runtime/
```

## 重要注意事项

1. 不要手工修改 `zz_generated.*`、`generated.pb.go` 等生成文件。
2. 不要直接对 Kubernetes 源码运行 `go mod tidy`。
3. `staging/src/k8s.io/*` 是多个 `k8s.io/*` module 的源头。
4. IDE 打开项目时应打开 Kubernetes 根目录，并识别 `go.work`。
5. 大部分构建、校验、生成流程都通过 `make` 和 `hack/` 脚本完成。

