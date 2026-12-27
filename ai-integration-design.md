# 大模型接入与文件修改接口设计

## 目标

让合同岗在工作台内选择不同的大模型，对工作区文件提出修改要求，并经过差异预览和人工确认后写回文件。

核心约束是模型只能提出补丁，不能直接获得文件系统写权限。

## 推荐架构

```text
工作台浏览器
  -> AI Gateway
      -> Provider Adapter
          -> OpenAI 兼容接口
          -> Anthropic
          -> Azure OpenAI
          -> 本地模型服务
      -> Workspace File Service
      -> Audit Log
```

浏览器只处理会话、消息和差异展示。模型密钥、工作区路径策略和文件写入都由服务端完成。

## 统一模型适配器

后端将不同供应商转换成统一接口，业务层不直接依赖某一家模型。

```ts
type ModelMessage = {
  role: 'system' | 'user' | 'assistant' | 'tool'
  content: string | Array<{ type: 'text' | 'tool_call' | 'tool_result'; value: unknown }>
}

type ModelRequest = {
  providerId: string
  model: string
  messages: ModelMessage[]
  tools?: ToolDefinition[]
  temperature?: number
  maxTokens?: number
  stream?: boolean
}

type ModelAdapter = {
  id: string
  listModels(): Promise<ModelInfo[]>
  complete(request: ModelRequest): Promise<ModelResponse>
  stream(request: ModelRequest, onEvent: (event: ModelEvent) => void): Promise<void>
  capabilities(): ProviderCapabilities
}
```

适配器至少实现以下四类。

| 适配器 | 适用场景 | 服务端保存的配置 |
| --- | --- | --- |
| OpenAI 兼容 | 公有云或企业网关 | base URL、模型名、服务端密钥 |
| Anthropic | Claude 系列 | API endpoint、服务端密钥 |
| Azure OpenAI | 企业 Azure 租户 | endpoint、deployment、API 版本、服务端密钥 |
| Local | Ollama、vLLM 或私有化模型 | 内网地址、模型名、访问策略 |

## 文件工具接口

模型通过工具调用读取文件和生成补丁。`apply_patch` 必须在用户确认后由工作区服务执行。

```ts
type WorkspaceFileService = {
  listFiles(input: { workspaceId: string; path?: string }): Promise<FileEntry[]>
  readFile(input: { workspaceId: string; path: string; version?: string }): Promise<FileSnapshot>
  previewPatch(input: {
    workspaceId: string
    baseVersion: string
    patch: UnifiedPatch
  }): Promise<PatchPreview>
  applyPatch(input: {
    workspaceId: string
    patchId: string
    expectedVersion: string
    approvedBy: string
  }): Promise<AppliedPatch>
  rejectPatch(input: { workspaceId: string; patchId: string; rejectedBy: string }): Promise<void>
}
```

工具策略如下。

- 只允许工作区内相对路径
- 规范化路径后拒绝 `..`、绝对路径和符号链接逃逸
- 默认只允许文本文件，限制单文件大小
- 生成补丁时绑定原文件版本或哈希
- 写入前检查版本，冲突时要求重新读取并重新生成
- 每次读取、生成、审批、写入和拒绝都写入审计日志

## HTTP API

### 查询模型供应商

```http
GET /api/ai/providers
```

```json
{
  "providers": [
    {
      "id": "openai-compatible",
      "name": "OpenAI 兼容接口",
      "status": "ready",
      "models": ["gpt-4.1", "gpt-4.1-mini"],
      "capabilities": { "stream": true, "tools": true, "vision": false }
    }
  ]
}
```

### 创建 AI 会话

```http
POST /api/ai/sessions
```

```json
{
  "workspaceId": "workspace-001",
  "providerId": "openai-compatible",
  "model": "gpt-4.1-mini",
  "fileScope": ["contracts/滨江壹号"]
}
```

### 发送修改请求

```http
POST /api/ai/sessions/{sessionId}/messages
Accept: text/event-stream
```

```json
{
  "message": "把付款节点改为月度结算，并补充履约保证金说明。",
  "files": ["contracts/滨江壹号/施工总承包合同.md"]
}
```

流式事件建议统一为 `message_delta`、`tool_call`、`patch_preview`、`completed` 和 `error`。

### 预览补丁

```http
POST /api/workspaces/{workspaceId}/patches/preview
```

```json
{
  "baseVersion": "sha256:...",
  "patch": "--- a/contracts/...\n+++ b/contracts/...\n@@ ..."
}
```

响应中返回 `patchId`、文件级统计、风险提示和可渲染的统一差异。

### 应用或拒绝补丁

```http
POST /api/workspaces/{workspaceId}/patches/{patchId}/apply
POST /api/workspaces/{workspaceId}/patches/{patchId}/reject
```

应用请求必须带上当前文件版本和当前登录用户。服务端完成权限校验、版本校验、写入、备份和审计后再返回新版本。

## 前端状态流转

```text
待输入
  -> 生成中
  -> 已生成差异
  -> 用户确认
      -> 应用成功
      -> 版本冲突
      -> 写入失败
  -> 用户拒绝
```

工作台里的 AI 文件助手已经按这个流转提供了模型供应商、模型、文件路径、修改要求、差异预览、导出补丁和应用入口。

## 安全和治理

- 浏览器不保存模型密钥，统一由 AI Gateway 管理
- 发送给模型前做密钥、身份证号、手机号和内部凭据脱敏
- 对模型输出做路径校验、补丁解析和敏感文件拦截
- 对合同金额、付款条件和履约保证金变更增加高风险确认
- 支持按组织、项目和岗位做模型与文件范围权限
- 保留修改前版本，支持撤销和差异追溯
- 对模型调用记录供应商、模型、耗时、token、操作者和结果
- 设置超时、重试、限流和单次最大文件数

## 当前交付的边界

当前工作台是离线前端实现，AI 面板使用模拟模型响应来展示交互。点击“导出补丁”会生成本地 `.patch` 文件。点击“应用到文件”在离线模式下也会导出补丁并提示后端接入点，尚未直接修改本机文件。

接入真实环境时，优先实现 `AI Gateway`、`Workspace File Service` 和 `Audit Log` 三个服务，再将前端的模拟生成函数替换为上述 HTTP API。
