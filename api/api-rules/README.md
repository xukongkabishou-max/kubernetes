# Existing API Rule Violations

This folder contains the checked-in report file of known API rule violations.
The file violation\_exceptions.list is used by Make rule during OpenAPI spec generation to make
sure that no new API rule violation is introduced into our code base.

## API Rule Violation Format

The report file [violation\_exceptions.list](./violation_exceptions.list) is in format of:

 * ***API rule violation: \<RULE\>,\<PACKAGE\>,\<TYPE\>,\<FIELD\>***

e.g.

 * ***API rule violation: names_match,k8s.io/api/core/v1,Event,ReportingController***

And the violation list is sorted alphabetically in each of the \<RULE\>, \<PACKAGE\>, \<TYPE\>, \<FIELD\> levels.

## How to resolve API Rule Check Failure

Make rule returns an error when the newly generated violation report differs from this
checked-in violation report.

Our goal is that exceptions should never be added to this list, only fixed and removed.
For new APIs, this is a hard requirement. For APIs that are e.g. being moved between
versions or groups without other changes, it is OK for your API reviewer to make an
exception.

If you're removing violations from the exception list, or if you have good
reasons to add new violations to this list, please update the file using:

 - `UPDATE_API_KNOWN_VIOLATIONS=true ./hack/update-codegen.sh`

It is up to API reviewers to review the list and make sure new APIs follow our API conventions.

**NOTE**: please don't hide changes to this file in a "generated changes" commit, treat it as
source code instead.

## API Rules Being Enforced

For more information about the API rules being checked, please refer to
https://github.com/kubernetes/kube-openapi/tree/master/pkg/generators/rules

## 中文说明：这些 API 规则在检查什么

这里的“违规”主要指 API 类型没有遵守 Kubernetes 的结构和序列化约定，
不一定表示程序存在功能错误。检查器会读取 Go API 结构体的字段名、`json` 标签、
`protobuf` 标签以及 `+listType` 等代码生成注释，然后报告不符合约定的字段。

`violation_exceptions.list` 是历史违规的基线（白名单）。生成 OpenAPI 时，工具会重新扫描违规并与
该文件比较：结果相同则通过；新增或删除条目都会导致检查失败并要求开发者审查。
其原则是接受暂时无法修改的历史兼容性问题，但不允许新 API 继续引入同类问题。

当前文件中的违规分为以下三类：

### `names_match`：Go 字段名与 JSON 字段名不匹配

Go 导出的字段名使用 `CamelCase`（也常称 PascalCase），即每个单词的首字母大写，例如
`ReportingController`、`PodSpec`。JSON 字段名通常使用 `camelCase`，即第一个单词的首字母小写，
后续单词的首字母大写，例如 `reportingController`、`podSpec`。

Go 结构体字段后的 `json` 标签决定该字段序列化成 JSON 后的名称：

```go
PodSpec PodSpec `json:"podSpec,omitempty"`
```

其中 `podSpec` 是 JSON 字段名，`omitempty` 表示值为空时可以不输出该字段。
按照 `names_match` 规则，除开头的大小写转换和缩写处理外，Go 字段名与 JSON 字段名应保持一致，
并且名称中不应包含下划线或连字符。

例如名单中的：

```text
API rule violation: names_match,k8s.io/api/core/v1,Event,ReportingController
```

对应的历史 API 字段使用了类似下面的定义：

```go
ReportingController string `json:"reportingComponent"`
```

Go 字段叫 `ReportingController`，但 JSON 字段叫 `reportingComponent`；它们不只是首字母大小写不同，
因此违反名称匹配原则。理论上匹配的 JSON 名称应是 `reportingController`。

这类历史字段通常不能直接改名，因为 JSON 字段名已经成为对外 API 契约。修改后可能破坏已有 YAML/JSON、
etcd 中保存的对象、客户端 SDK、补丁、Webhook，以及不同 Kubernetes 版本之间的通信。

### `list_type_missing`：切片缺少列表语义

Go 中的切片（slice）写作 `[]T`，例如 `[]string` 或 `[]Container`，序列化到 JSON 后通常是数组。
Kubernetes 需要知道数组在合并、Patch 和 Server-Side Apply 时应如何处理，因此除 `[]byte` 和标准资源列表的
`Items` 等特殊情况外，切片字段应通过 `+listType` 注释声明语义：

```go
// +listType=atomic
Args []string `json:"args,omitempty"`
```

常见列表语义包括：

* `atomic`：把整个数组看作一个整体，更新时整体替换。
* `set`：把数组看作无序且元素唯一的集合。
* `map`：用 `+listMapKey` 指定的字段标识每个元素，可以按元素合并。

因此，名单中的 `list_type_missing,...,CredentialProvider,Args` 表示 `Args` 是一个切片字段，
但没有声明其列表语义。缺少该信息会使工具无法明确判断数组应该整体替换还是逐项合并。

### `streaming_list_type_proto_tags`：标准 List 的 protobuf 标签不符合约定

Protocol Buffers（简称 protobuf）是 Google 开源的一种二进制数据序列化格式。
它与 JSON 的作用相似，都是把内存中的对象转换成可以存储或通过网络传输的数据；区别是 protobuf
通常体积更小、解析更快，并使用数字字段编号保持二进制协议兼容。Kubernetes 组件之间可以使用 protobuf
传输 API 对象，以减少数据体积和编解码开销。

Go 字段后的 `protobuf` 标签描述该字段在 protobuf 消息中的类型、编号和出现方式，例如：

```go
ListMeta metav1.ListMeta `json:"metadata,omitempty" protobuf:"bytes,1,opt,name=metadata"`
Items    []Example       `json:"items" protobuf:"bytes,2,rep,name=items"`
```

这里的 `1`、`2` 是 protobuf 字段编号；`opt` 表示单值字段，`rep` 表示可重复字段（列表）。
对于用于分页或流式返回资源的标准 Kubernetes `List` 类型，字段顺序和编号有固定约定：

* `TypeMeta` 不占用 protobuf 字段编号。
* `ListMeta` 使用字段编号 `1`。
* `Items` 使用字段编号 `2`，并标记为重复字段。

`streaming_list_type_proto_tags` 表示某个历史 List 类型的 protobuf 标签没有遵守上述布局。
固定布局使通用的流式 List 编解码逻辑能够一致地识别列表元数据和资源条目。

## 阅读违规条目的方法

每一条记录的格式是：

```text
API rule violation: <规则>,<Go 包>,<结构体类型>,<Go 字段>
```

例如：

```text
API rule violation: list_type_missing,k8s.io/kubelet/config/v1,CredentialProvider,Args
```

表示 `k8s.io/kubelet/config/v1` 包中 `CredentialProvider` 结构体的 `Args` 字段违反了
`list_type_missing` 规则。名单只指出定位信息；要确定具体原因，还需要查看该字段的 `json`、
`protobuf` 标签或相邻的代码生成注释。
