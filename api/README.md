# Kubernetes API 目录说明

本目录保存 Kubernetes API 的规则基线、API 发现信息和 OpenAPI 规范快照。
这些内容用于描述 `kube-apiserver` 对外提供了哪些 API、每种资源包含哪些字段，
以及 API 类型是否符合 Kubernetes 的设计约定。

## 目录结构

```text
api/
├── api-rules/       已知 API 规则违规的基线
├── discovery/       API 发现信息快照
├── openapi-spec/    OpenAPI v2 和 v3 规范快照
└── OWNERS           目录的代码审查和维护责任人
```

## `api-rules`：API 规则检查基线

该目录中的 `*_violation_exceptions.list` 文件记录已知的 API 规则违规。
代码生成时会重新扫描 Go API 类型，并将结果与这些文件比较，以阻止新增违规。

这里的“违规”通常是字段命名、JSON 标签、protobuf 标签或列表语义没有遵守
Kubernetes API 约定，不一定表示程序无法运行。已有违规往往因为 API 已经发布，
直接修正会破坏兼容性，所以作为历史例外保留；新 API 原则上不能增加例外。

详细说明见 [`api-rules/README.md`](./api-rules/README.md)。

## `discovery`：集群有哪些 API

`discovery` 保存 Kubernetes API Discovery（API 发现）接口的响应快照。
客户端第一次连接集群时，可以通过这些接口了解：

* 集群支持哪些 API Group 和 Version。
* 每个版本包含哪些资源，例如 Pod、Deployment 和 Service。
* 资源是否属于命名空间。
* 资源支持 `get`、`list`、`create`、`update`、`delete`、`watch` 等哪些操作。
* 资源的单数名、复数名、简称和 Kind。

例如：

```text
discovery/apis__apps__v1.json
```

是下面这个 API 请求的响应快照：

```http
GET /apis/apps/v1
```

其中一段内容可能类似：

```json
{
  "name": "deployments",
  "singularName": "deployment",
  "namespaced": true,
  "kind": "Deployment",
  "shortNames": ["deploy"],
  "verbs": ["create", "delete", "get", "list", "patch", "update", "watch"]
}
```

这表示集群提供 `apps/v1` 版本的 `deployments` 资源；它属于命名空间资源，
Kind 是 `Deployment`，简称是 `deploy`，并支持列出的操作。

文件名由请求路径转换而来：

```text
/api/v1       -> api__v1.json
/apis         -> apis.json
/apis/apps/v1 -> apis__apps__v1.json
```

`aggregated_v2.json` 使用聚合发现格式，把多个 Group/Version 的信息组合到一个响应中，
避免客户端逐个访问大量发现接口。

`kubectl api-resources`、RESTMapper 和动态客户端等功能都会使用 API Discovery。

## `openapi-spec`：每个 API 的结构是什么

`openapi-spec` 保存 `kube-apiserver` 对外发布的 OpenAPI 规范快照：

* `swagger.json` 是完整的 OpenAPI v2 规范。
* `v3/*.json` 是按 API Group/Version 拆分的 OpenAPI v3 规范。

OpenAPI 不仅列出资源，还描述：

* REST API 路径和 HTTP 操作。
* 请求参数和响应类型。
* Pod、Deployment 等对象包含哪些字段。
* 字段是字符串、数字、对象还是数组。
* 字段是否必填以及引用了哪个类型。
* Kubernetes 特有的列表、Patch 和 Group/Version/Kind 信息。

一个简化的 `PodSpec` 描述可能类似：

```json
{
  "type": "object",
  "properties": {
    "containers": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/io.k8s.api.core.v1.Container"
      }
    },
    "restartPolicy": {
      "type": "string"
    }
  }
}
```

这段规范表示 `PodSpec` 是一个对象，`containers` 是 Container 数组，
`restartPolicy` 是字符串。

OpenAPI 规范可用于：

* `kubectl explain pod.spec` 等字段说明。
* 客户端代码和 API 文档生成。
* YAML/JSON 编辑器的字段提示。
* 请求结构校验。
* Server-Side Apply 和 Patch 的合并语义。
* 检查 API 结构是否发生意外变化。

Kubernetes 还在标准 OpenAPI 上增加了 `x-kubernetes-*` 扩展，例如
`x-kubernetes-group-version-kind`、`x-kubernetes-list-type` 和
`x-kubernetes-list-map-keys`。详细说明见
[`openapi-spec/README.md`](./openapi-spec/README.md)。

## Discovery 与 OpenAPI 的区别

| 内容 | 回答的问题 | 示例 |
| --- | --- | --- |
| Discovery | 集群提供哪些 API、资源和操作？ | 是否存在 `apps/v1/deployments`，支持哪些 verbs |
| OpenAPI | API 的路径、参数和对象字段是什么？ | `DeploymentSpec.replicas` 是什么类型 |

可以把 Discovery 理解为 API 目录，把 OpenAPI 理解为完整的接口和数据结构说明书。

## 这些快照如何生成

`hack/update-openapi-spec.sh` 会执行以下流程：

1. 编译并启动临时 `kube-apiserver` 和 etcd。
2. 启用需要生成快照的 Kubernetes API。
3. 请求 `/api`、`/apis` 及各 Group/Version 接口，写入 `api/discovery/`。
4. 请求 `/openapi/v2`，写入 `api/openapi-spec/swagger.json`。
5. 请求 `/openapi/v3` 及其子路径，写入 `api/openapi-spec/v3/`。
6. 停止临时服务并清理环境。

更新命令为：

```bash
./hack/update-openapi-spec.sh
```

验证脚本会重新生成快照并与仓库中的文件比较。如果源码改变了 API 对外表现，
但开发者没有同步更新这些文件，验证就会失败。因此这些 JSON 文件虽然由工具生成，
仍然是 Kubernetes API 兼容性审查的重要基准。
