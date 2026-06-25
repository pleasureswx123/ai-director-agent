# Agent Harness Control Plane 设计规格

日期：2026-06-25  
状态：设计基准版  
适用范围：全新 Agent Harness 工程启动、P0 范围拆解、后续实现计划输入

## 1. 目标定位

本工程要打造一个支撑 Agent 产品的通用 harness 基座，而不是只服务 AI Director Agent Studio 的专用后端。

P0 的产品形态是一个完整工作台优先的 Agent Control Plane：用户可以在 Web 工作台中创建 Agent、启动 Run、观察执行过程、查看工具调用、保存产物、处理人工确认点，并通过 mock provider 跑通端到端流程。

AI Director 是首个样板应用，用来验证 harness 能否支撑内容生产型 Agent，但它不能污染 harness 内核。视频领域对象只存在于应用模板层，以 Artifact JSON schema 的形式保存。

## 2. 核心取舍

### 2.1 选择 Control Plane + Runtime Plane

系统分为两个核心面：

```text
Control Plane
  管理 Agent、Run、Tool、Artifact、Trace、Policy、Workspace 和工作台 UI

Runtime Plane
  执行 Agent Run、模型调用、工具调用、异步任务、checkpoint、resume 和 trace 写入
```

P0 可以部署在同一个 monorepo 和同一个 docker compose 中，但代码边界必须先立住，避免变成不可拆分的大单体。

P0 明确采用“自有 Harness + LangGraph Runtime”的路线：

```text
自有 Harness
  负责 Control Plane、Studio UI、Run 管理、Artifact、Trace、Approval、Model Gateway、Tool Registry、Policy

LangGraph Runtime
  负责 Agent Run 的状态图、checkpoint、interrupt、resume、tool loop 和人机协同执行语义
```

P0 不自研状态图引擎，不重新实现 LangGraph 已经提供的 checkpoint / interrupt / resume 能力。Harness 的边界是围绕 LangGraph 建立产品级控制面、产物管理、观测治理和应用模板，而不是替代 LangGraph。

### 2.2 P0 先做工具执行型 Agent

P0 的通用能力聚焦工具执行型 Agent：

1. Agent 能根据输入规划执行步骤。
2. Agent 能调用模型。
3. Agent 能调用工具。
4. 工具调用有 schema、权限、重试、超时和审计。
5. 每次执行形成 Run、Step、ToolCall、ModelCall、TraceEvent。
6. 产物保存为 Artifact，并支持版本、血缘和引用。
7. 关键步骤可以等待人工确认。

内容生产型 Agent 作为样板验证，不作为内核分类。

### 2.3 不做的事情

P0 不做：

1. 完整多 Agent 团队协作。
2. 通用低代码 workflow 画布。
3. MCP 市场。
4. 复杂权限租户系统。
5. 长期向量记忆和复杂 RAG。
6. 视频剪辑、最终合成、专业媒体处理。
7. 真实 provider 的完整适配矩阵。

P0 必须保留接口边界，使这些能力可以在后续阶段接入。

## 3. 总体架构

推荐目录结构：

```text
apps/
  studio/

services/
  control_api/
  runtime_worker/

libs/
  harness_domain/
  runtime_core/
  model_gateway/
  tool_runtime/
  artifact_core/
  trace_core/
  policy_core/
  app_templates/

infra/
  docker-compose.yml
  .env.example
  migrations/
```

模块职责：

| 模块 | 职责 |
| --- | --- |
| `apps/studio` | React 工作台，展示 Agent、Run、Trace、Artifact、Approval |
| `services/control_api` | FastAPI Control API、SSE、业务路由、认证入口 |
| `services/runtime_worker` | LangGraph / Celery 执行 Run、异步 Job、provider polling |
| `libs/harness_domain` | 通用领域模型和枚举，不引用任何具体业务 |
| `libs/runtime_core` | Run engine、tool loop、checkpoint、resume、state machine |
| `libs/model_gateway` | 文本、图片、视频、多模态、评估等 provider adapter |
| `libs/tool_runtime` | Tool registry、schema 校验、权限、执行器 |
| `libs/artifact_core` | Artifact 保存、版本、血缘、引用、storage 封装 |
| `libs/trace_core` | RunStep、TraceEvent、ModelCall、ToolCall 记录 |
| `libs/policy_core` | 成本、权限、安全、人工确认、重试、超时策略 |
| `libs/app_templates` | `ai-director` 等样板 Agent template |

默认技术栈：

```text
Frontend: React + TypeScript + Vite + TanStack Query + Zustand
Backend API: Python 3.11+ + FastAPI + Pydantic v2 + SQLAlchemy 2.x + Alembic
Runtime: Python + LangGraph 作为 P0 核心依赖
Worker: Celery + Redis
Storage: PostgreSQL + MinIO / S3-compatible object storage
Realtime: Server-Sent Events
Package: uv + pnpm
Local Dev: Docker Compose
```

## 4. 核心领域模型

### 4.1 Workspace

Workspace 是隔离容器，承载 Agent、Run、Tool、Artifact、Model Profile 和 Policy。

关键字段：

```text
id
name
slug
description
settings
created_at
updated_at
```

### 4.2 AgentDefinition

AgentDefinition 描述一个 Agent 的长期身份。

```text
id
workspace_id
name
description
agent_type
current_version_id
status
created_at
updated_at
```

### 4.3 AgentVersion

AgentVersion 是 Agent 的可运行配置快照。

```text
id
agent_id
version
instructions
model_policy
tool_policy
memory_policy
artifact_policy
approval_policy
runtime_config
template_key
created_at
```

### 4.4 Run

Run 是一次 Agent 执行实例。

```text
id
workspace_id
agent_id
agent_version_id
title
status
input_payload
output_summary
error_summary
started_at
ended_at
created_by
created_at
```

状态枚举：

```text
queued
running
waiting_approval
succeeded
failed
cancelled
timeout
```

### 4.5 RunStep

RunStep 是 Run 的可观察步骤。

```text
id
run_id
parent_step_id
step_type
name
status
input_snapshot
output_snapshot
error
started_at
ended_at
sequence
```

`step_type`：

```text
decision
model_call
tool_call
job
artifact
approval
system
```

### 4.6 ToolDefinition

ToolDefinition 是工具注册表。

```text
id
workspace_id
name
description
tool_type
input_schema
output_schema
permission_policy
timeout_seconds
retry_policy
enabled
created_at
updated_at
```

`tool_type`：

```text
builtin
http
mcp
workflow
provider
```

P0 必须实现 builtin tool。HTTP / MCP 只保留 schema 和接口边界。

### 4.7 ToolCall

ToolCall 记录一次工具调用。

```text
id
run_id
step_id
tool_id
status
input_payload
output_payload
error
duration_ms
created_at
```

### 4.8 Artifact

Artifact 是通用产物，不限定媒体类型。

```text
id
workspace_id
artifact_type
name
status
current_version_id
metadata
created_by_run_id
created_at
updated_at
```

`artifact_type`：

```text
document
image
video
audio
json
dataset
package
binary
```

### 4.9 ArtifactVersion

ArtifactVersion 保存产物内容或对象存储引用。

```text
id
artifact_id
version
storage_uri
content_text
content_json
mime_type
checksum
lineage
created_by_run_id
created_by_step_id
created_at
```

结构化业务产物优先保存到 `content_json`，大文件保存到 object storage。

### 4.10 ArtifactReference

ArtifactReference 记录引用和血缘。

```text
id
source_type
source_id
target_artifact_id
relation_type
created_at
```

`relation_type`：

```text
input
output
derived_from
approved_from
retry_of
evaluated_by
```

### 4.11 ModelProvider / ModelProfile

ModelProvider 表示供应商，ModelProfile 表示具体模型能力。

```text
ModelProvider
  id
  name
  provider_type
  base_url
  secret_ref
  enabled

ModelProfile
  id
  provider_id
  model_name
  modality
  task_types
  capability_json
  cost_policy
  enabled
```

P0 必须提供 mock provider。

### 4.12 ModelCall

ModelCall 记录一次模型调用。

```text
id
run_id
step_id
provider_id
model_profile_id
task_type
input_tokens
output_tokens
latency_ms
request_snapshot
response_snapshot
error
created_at
```

### 4.13 ApprovalItem

ApprovalItem 是人工确认点。

```text
id
workspace_id
run_id
step_id
artifact_id
approval_type
status
reason
resolved_by
resolved_at
created_at
```

状态：

```text
pending
approved
rejected
changes_requested
```

### 4.14 TraceEvent

TraceEvent 是 UI 和 SSE 使用的统一事件流。

```text
id
workspace_id
run_id
step_id
event_type
level
message
payload
created_at
sequence
```

### 4.15 MemoryEntry

P0 只做轻量长期记忆，不做复杂向量检索。

```text
id
workspace_id
scope
key
content
embedding_ref
metadata
source_artifact_id
created_by_run_id
created_at
updated_at
```

## 5. Runtime 运行链路

### 5.1 创建 Run

```text
用户在 Studio 输入任务
-> Control API 创建 Run(status=queued)
-> 写入 TraceEvent(run.created)
-> 投递 runtime job
-> SSE 推送 run.created
```

### 5.2 执行 Run

```text
Runtime Worker 加载 Run
-> 加载 AgentVersion
-> 加载 model/tool/artifact/policy 配置
-> 创建 RunStep(system: prepare_context)
-> 编译 prompt/context
-> 进入 LangGraph / tool loop
```

### 5.3 Tool Loop

```text
模型生成决策
-> Runtime 记录 ModelCall
-> 如有 tool call，校验 ToolDefinition.input_schema
-> 检查 permission_policy / cost_policy / approval_policy
-> 执行 builtin tool 或创建异步 job
-> 记录 ToolCall、RunStep、TraceEvent
-> 工具结果回写上下文
-> 模型继续判断或结束
```

### 5.4 Artifact 写入

```text
工具或模型输出结构化产物
-> artifact_core 创建 Artifact / ArtifactVersion
-> 写入 lineage 和 ArtifactReference
-> 写入 TraceEvent(artifact.created)
-> SSE 推送 asset/artifact update
```

### 5.5 人工确认

```text
触发 approval policy
-> 创建 ApprovalItem(status=pending)
-> Run status = waiting_approval
-> Runtime checkpoint
-> UI 显示待确认项
-> 用户 approve / reject / changes_requested
-> Runtime resume 或结束
```

### 5.6 完成 Run

```text
模型输出 final result
-> Runtime 汇总 output_summary
-> Run status = succeeded
-> 写入 TraceEvent(run.succeeded)
-> UI 展示最终产物、trace、耗时和错误摘要
```

失败时必须写入：

```text
Run.error_summary
RunStep.error
ToolCall.error 或 ModelCall.error
TraceEvent(level=error)
```

## 6. P0 内置工具

P0 必须提供以下 builtin tools：

| 工具 | 作用 |
| --- | --- |
| `read_artifact` | 读取 ArtifactVersion 内容 |
| `save_artifact` | 保存文本、JSON 或文件产物 |
| `list_artifacts` | 按类型、run、workspace 查询产物 |
| `request_approval` | 创建人工确认点并暂停 run |
| `create_task_plan` | 生成结构化执行计划 |
| `update_run_context` | 更新当前 Run 上下文 |
| `mock_generate_json` | 使用 mock provider 生成结构化 JSON |
| `mock_generate_image` | 生成占位图片并保存 Artifact |
| `mock_generate_video` | 生成占位视频任务和 Artifact |
| `evaluate_artifact` | 返回结构化评估结果 |

这些工具用于验证 harness 能力，不绑定 AI Director。

## 7. AI Director 样板应用

`app_templates/ai_director` 作为 P0 样板。

它包含：

```text
template manifest
default instructions
default tool bindings
sample input schema
artifact schemas
seed data
mock workflow
```

样板运行链路：

```text
输入一段故事文本
-> Agent 创建 task plan
-> 生成 DirectorBrief
-> 生成 DirectorProductionBible
-> 生成 DirectorSegmentPlan
-> 生成 2 类结构化资产，例如 CharacterCard 和 SceneCard
-> 生成一个 mock image 或 mock video artifact
-> 触发一次 approval
-> 生成 DirectorEvaluation
-> 输出 run summary
```

AI Director 相关 schema 只作为 Artifact JSON：

```text
DirectorBrief
DirectorProductionBible
DirectorSegmentPlan
DirectorVisualDecision
SegmentAudioPack
DirectorEvaluation
CharacterCard
SceneCard
StyleCard
```

严禁在 `harness_domain` 中新增 `VideoProject`、`DirectorSegment` 等领域专用表。后续如果 AI Director 产品需要独立业务表，应放在应用层服务或模板扩展中。

## 8. 工作台设计

P0 工作台不是普通聊天页，而是 Agent Run 控制台。

### 8.1 左侧导航

```text
Workspace
Agents
Runs
Artifacts
Tools
Models
Approvals
Settings
```

### 8.2 Run Detail 主工作区

Run Detail 是核心页面：

```text
顶部：Run 标题、状态、Agent 版本、开始时间、操作按钮
中间：Activity / Trace 时间线
底部：输入框或继续执行指令
```

必须展示：

1. Run 当前状态。
2. RunStep 列表。
3. ModelCall 摘要。
4. ToolCall 输入输出摘要。
5. 错误和重试。
6. Artifact 生成事件。
7. Approval 等待状态。

### 8.3 右侧详情面板

右侧面板根据选择对象切换：

```text
选中 RunStep -> 显示 step input/output/error
选中 ToolCall -> 显示 tool schema、payload、结果
选中 ModelCall -> 显示模型、token、latency、request/response 摘要
选中 Artifact -> 显示版本、预览、血缘、引用
选中 Approval -> 显示确认按钮和理由输入
```

### 8.4 Agent 页面

展示：

1. AgentDefinition。
2. 当前 AgentVersion。
3. Instructions。
4. Model policy。
5. Tool bindings。
6. Approval policy。
7. 最近 Runs。

### 8.5 Artifact 页面

展示：

1. Artifact 列表。
2. 类型筛选。
3. 版本记录。
4. 创建来源。
5. 被哪些 Run / Step 引用。
6. JSON / 文本 / 图片 / 视频基础预览。

## 9. API 边界

P0 API：

```text
GET    /api/workspaces
POST   /api/workspaces

GET    /api/agents
POST   /api/agents
GET    /api/agents/{agent_id}
POST   /api/agents/{agent_id}/versions

POST   /api/runs
GET    /api/runs
GET    /api/runs/{run_id}
POST   /api/runs/{run_id}/cancel
POST   /api/runs/{run_id}/retry
GET    /api/runs/{run_id}/steps
GET    /api/runs/{run_id}/events
GET    /api/runs/{run_id}/stream

GET    /api/tools
POST   /api/tools
GET    /api/tool-calls

GET    /api/artifacts
POST   /api/artifacts
GET    /api/artifacts/{artifact_id}
GET    /api/artifacts/{artifact_id}/versions

GET    /api/models/providers
POST   /api/models/providers
GET    /api/models/profiles
POST   /api/models/profiles

GET    /api/approvals
POST   /api/approvals/{approval_id}/approve
POST   /api/approvals/{approval_id}/reject
POST   /api/approvals/{approval_id}/request-changes

POST   /api/templates/ai-director/seed
POST   /api/templates/ai-director/runs
```

SSE 事件类型：

```text
run.created
run.started
run.updated
run.succeeded
run.failed
step.started
step.updated
step.succeeded
step.failed
model.call.started
model.call.completed
tool.call.started
tool.call.completed
artifact.created
approval.requested
approval.resolved
```

## 10. 本地开发与 Mock Provider

P0 必须在没有真实模型 key 的情况下跑通。

Docker Compose 服务：

```text
studio
control_api
runtime_worker
postgres
redis
minio
```

种子数据：

```text
default workspace
default user
default mock model provider
default mock text/image/video model profiles
default builtin tools
default ai-director agent template
sample ai-director run
```

验收命令目标：

```bash
docker compose up --build
docker compose exec control_api alembic upgrade head
docker compose exec control_api python -m scripts.seed
docker compose exec control_api pytest
pnpm --dir apps/studio build
```

## 11. 测试与验收

### 11.1 后端验收

1. 能创建 Workspace。
2. 能创建 AgentDefinition 和 AgentVersion。
3. 能创建 Run，并进入 queued 状态。
4. Runtime Worker 能消费 Run 并更新状态。
5. 能记录 RunStep、TraceEvent、ModelCall、ToolCall。
6. 能注册和执行 builtin tool。
7. 能保存 Artifact 和 ArtifactVersion。
8. 能查询 Artifact 血缘和引用。
9. 能创建 ApprovalItem，并让 Run 进入 waiting_approval。
10. Approval 通过后能 resume Run。
11. mock provider 能返回结构化 JSON、占位图片、占位视频。
12. 失败时能记录 error_summary 和错误事件。

### 11.2 前端验收

1. 能打开工作台并选择 Workspace。
2. 能查看 Agent 列表和 Agent 详情。
3. 能创建 ai-director 样板 Run。
4. Run Detail 能实时展示 Activity / Trace。
5. 能查看 ToolCall 和 ModelCall 摘要。
6. 能预览 Artifact。
7. 能处理 Approval。
8. Run 结束后能看到 output summary 和生成产物。

### 11.3 端到端验收

输入一段故事文本后，系统必须完成：

1. 创建一个 AI Director 样板 Run。
2. 生成至少 5 个 RunStep。
3. 至少记录 1 次 ModelCall。
4. 至少记录 3 次 ToolCall。
5. 至少生成 3 个 Artifact。
6. 至少触发 1 个 ApprovalItem。
7. Approval 后 Run 成功完成。
8. UI 能展示完整 trace 和 artifact lineage。

## 12. 后续阶段

### Phase 1.1：真实 Provider 接入

1. OpenAI-compatible text adapter。
2. 图片模型 adapter。
3. 视频模型 adapter。
4. provider polling。
5. 成本统计。

### Phase 1.2：更强 Runtime

1. LangGraph checkpoint 持久化。
2. Run resume 更完整。
3. Tool idempotency。
4. 更细的 retry / timeout / cancellation。

### Phase 2：多应用模板

1. 文档生成 Agent。
2. 研究分析 Agent。
3. 数据处理 Agent。
4. 自动化监控 Agent。

### Phase 3：多 Agent 和 Workflow

1. Handoff。
2. Supervisor。
3. Workflow graph。
4. 人工审批流。
5. MCP 工具接入。

## 13. 实施优先级

P0 推荐拆成 8 个实施包：

```text
Package 1: Monorepo scaffold and docker compose
Package 2: harness_domain models and migrations
Package 3: Control API for workspace / agent / run / artifact / tool
Package 4: Runtime worker and mock model/tool loop
Package 5: Artifact, trace, approval, SSE
Package 6: AI Director sample template and seed run
Package 7: Studio UI run console
Package 8: Tests and end-to-end smoke verification
```

每个包都必须保持 AI Director 与 harness 内核隔离。

## 14. 设计自检结论

本设计满足当前目标：

1. 通用 harness 优先，而不是 AI Director 专用系统。
2. 完整工作台优先，而不是 SDK-first。
3. P0 聚焦工具执行型 Agent，避免抽象过度膨胀。
4. AI Director 作为样板应用，验证内容生产场景。
5. 在没有真实模型 key 的情况下仍可通过 mock provider 端到端运行。
6. 数据模型覆盖 Run、Tool、Artifact、Trace、Approval、Model Gateway 等底座能力。
7. 后续能演进到多应用、多 provider、多 Agent 和 workflow。
