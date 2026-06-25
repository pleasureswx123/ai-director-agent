# Agent Harness 脚手架实施计划

> **给执行 Agent 的要求：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans` 按任务执行。所有步骤使用复选框（`- [ ]`）跟踪进度。

**目标：** 搭建 Agent Harness Control Plane 的初始 monorepo，让 API、Runtime Worker、Studio UI、PostgreSQL、Redis、MinIO 能在本地一起启动。

**架构：** 本阶段不实现完整 harness 领域模型，只建立工程形态、本地 Docker 拓扑、健康检查、种子命令入口和前端工作台外壳。Runtime 服务使用 Python，为下一阶段接入 LangGraph 作为核心执行依赖做好位置。

**技术栈：** Python 3.11、FastAPI、uv、Celery、Redis、PostgreSQL、MinIO、React、TypeScript、Vite、pnpm、Docker Compose。

---

## 文件结构

创建以下文件：

```text
.gitignore
README.md
pyproject.toml
pnpm-workspace.yaml
package.json
infra/docker-compose.yml
infra/.env.example
services/control_api/Dockerfile
services/control_api/app/__init__.py
services/control_api/app/main.py
services/control_api/app/settings.py
services/control_api/scripts/__init__.py
services/control_api/scripts/seed.py
services/runtime_worker/Dockerfile
services/runtime_worker/app/__init__.py
services/runtime_worker/app/celery_app.py
services/runtime_worker/app/main.py
libs/harness_domain/pyproject.toml
libs/harness_domain/harness_domain/__init__.py
libs/runtime_core/pyproject.toml
libs/runtime_core/runtime_core/__init__.py
libs/model_gateway/pyproject.toml
libs/model_gateway/model_gateway/__init__.py
libs/tool_runtime/pyproject.toml
libs/tool_runtime/tool_runtime/__init__.py
libs/artifact_core/pyproject.toml
libs/artifact_core/artifact_core/__init__.py
libs/trace_core/pyproject.toml
libs/trace_core/trace_core/__init__.py
libs/policy_core/pyproject.toml
libs/policy_core/policy_core/__init__.py
libs/app_templates/pyproject.toml
libs/app_templates/app_templates/__init__.py
apps/studio/package.json
apps/studio/index.html
apps/studio/src/main.tsx
apps/studio/src/App.tsx
apps/studio/src/styles.css
apps/studio/tsconfig.json
apps/studio/vite.config.ts
```

职责边界：

```text
services/control_api
  负责 HTTP API、SSE 入口和后续 Control Plane 路由。

services/runtime_worker
  负责后台执行，后续承载 LangGraph / Celery 的 Run 执行。

libs/*
  负责可复用 harness 包。本阶段只建立包边界。

apps/studio
  负责 Agent Harness Web 控制台。

infra
  负责本地开发 compose 和环境变量模板。
```

## 任务 1：根目录工作区文件

**文件：**
- 创建：`.gitignore`
- 创建：`README.md`
- 创建：`pyproject.toml`
- 创建：`pnpm-workspace.yaml`
- 创建：`package.json`

- [ ] **步骤 1：创建忽略规则**

创建 `.gitignore`：

```gitignore
.venv/
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
node_modules/
dist/
.env
infra/.env
storage/local/
*.log
```

- [ ] **步骤 2：创建 Python 工作区配置**

创建 `pyproject.toml`：

```toml
[project]
name = "agent-harness"
version = "0.1.0"
description = "Agent Harness Control Plane and Runtime"
requires-python = ">=3.11"
dependencies = []

[tool.uv.workspace]
members = [
  "services/control_api",
  "services/runtime_worker",
  "libs/harness_domain",
  "libs/runtime_core",
  "libs/model_gateway",
  "libs/tool_runtime",
  "libs/artifact_core",
  "libs/trace_core",
  "libs/policy_core",
  "libs/app_templates",
]

[tool.ruff]
line-length = 100
target-version = "py311"
```

- [ ] **步骤 3：创建 Node 工作区配置**

创建 `pnpm-workspace.yaml`：

```yaml
packages:
  - "apps/*"
```

创建 `package.json`：

```json
{
  "name": "agent-harness-workspace",
  "private": true,
  "scripts": {
    "build": "pnpm --dir apps/studio build",
    "dev:studio": "pnpm --dir apps/studio dev"
  },
  "packageManager": "pnpm@9.15.0"
}
```

- [ ] **步骤 4：创建根 README**

创建 `README.md`：

```markdown
# Agent Harness

Agent Harness 是用于构建 Agent 产品的控制面和运行时基座。

P0 采用自有 Harness Control Plane + LangGraph Runtime 的路线。Harness 负责 Agent、Run、Tool、Artifact、Trace、Approval、Model Gateway 和 Studio UI 边界。AI Director 是第一个应用模板，不是 harness 内核。

## 本地开发

复制环境变量模板：

```bash
Copy-Item infra/.env.example infra/.env
```

启动本地栈：

```bash
docker compose --env-file infra/.env -f infra/docker-compose.yml up --build
```

健康检查：

```bash
Invoke-RestMethod http://127.0.0.1:8080/health
Invoke-RestMethod http://127.0.0.1:8081/health
```

Studio 地址：

```text
http://127.0.0.1:5173
```
```

- [ ] **步骤 5：验证根文件存在**

运行：

```powershell
Get-ChildItem -Force
```

预期：输出包含 `.gitignore`、`README.md`、`pyproject.toml`、`pnpm-workspace.yaml` 和 `package.json`。

## 任务 2：Control API 服务

**文件：**
- 创建：`services/control_api/Dockerfile`
- 创建：`services/control_api/app/__init__.py`
- 创建：`services/control_api/app/settings.py`
- 创建：`services/control_api/app/main.py`
- 创建：`services/control_api/scripts/__init__.py`
- 创建：`services/control_api/scripts/seed.py`

- [ ] **步骤 1：创建 Control API Dockerfile**

创建 `services/control_api/Dockerfile`：

```dockerfile
FROM python:3.11-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN pip install --no-cache-dir fastapi uvicorn pydantic-settings

COPY services/control_api/app ./app
COPY services/control_api/scripts ./scripts

EXPOSE 8080

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

- [ ] **步骤 2：创建配置模块**

创建空文件 `services/control_api/app/__init__.py`。

创建 `services/control_api/app/settings.py`：

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "Agent Harness Control API"
    database_url: str = "postgresql+psycopg://harness:harness@postgres:5432/harness"
    redis_url: str = "redis://redis:6379/0"
    object_storage_endpoint: str = "http://minio:9000"

    model_config = SettingsConfigDict(env_file=None, extra="ignore")


settings = Settings()
```

- [ ] **步骤 3：创建 FastAPI 应用**

创建 `services/control_api/app/main.py`：

```python
from fastapi import FastAPI

from app.settings import settings

app = FastAPI(title=settings.app_name)


@app.get("/health")
def health() -> dict[str, str]:
    return {
        "status": "ok",
        "service": "control_api",
    }
```

- [ ] **步骤 4：创建种子命令入口**

创建空文件 `services/control_api/scripts/__init__.py`。

创建 `services/control_api/scripts/seed.py`：

```python
def main() -> None:
    print("seed: default workspace, mock provider, builtin tools, and ai-director template")


if __name__ == "__main__":
    main()
```

- [ ] **步骤 5：执行本地语法检查**

运行：

```powershell
python -m py_compile services/control_api/app/main.py services/control_api/app/settings.py services/control_api/scripts/seed.py
```

预期：命令退出码为 0，且没有错误输出。

## 任务 3：Runtime Worker 服务

**文件：**
- 创建：`services/runtime_worker/Dockerfile`
- 创建：`services/runtime_worker/app/__init__.py`
- 创建：`services/runtime_worker/app/celery_app.py`
- 创建：`services/runtime_worker/app/main.py`

- [ ] **步骤 1：创建 Runtime Worker Dockerfile**

创建 `services/runtime_worker/Dockerfile`：

```dockerfile
FROM python:3.11-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN pip install --no-cache-dir fastapi uvicorn celery redis

COPY services/runtime_worker/app ./app

EXPOSE 8081

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8081"]
```

- [ ] **步骤 2：创建 worker 应用文件**

创建空文件 `services/runtime_worker/app/__init__.py`。

创建 `services/runtime_worker/app/celery_app.py`：

```python
from celery import Celery

celery_app = Celery(
    "agent_harness_runtime",
    broker="redis://redis:6379/0",
    backend="redis://redis:6379/1",
)


@celery_app.task(name="runtime.ping")
def ping() -> str:
    return "pong"
```

创建 `services/runtime_worker/app/main.py`：

```python
from fastapi import FastAPI

app = FastAPI(title="Agent Harness Runtime Worker")


@app.get("/health")
def health() -> dict[str, str]:
    return {
        "status": "ok",
        "service": "runtime_worker",
    }
```

- [ ] **步骤 3：执行本地语法检查**

运行：

```powershell
python -m py_compile services/runtime_worker/app/main.py services/runtime_worker/app/celery_app.py
```

预期：命令退出码为 0，且没有错误输出。

## 任务 4：Harness 库包边界

**文件：**
- 创建：`libs/harness_domain/pyproject.toml`
- 创建：`libs/harness_domain/harness_domain/__init__.py`
- 创建：`libs/runtime_core/pyproject.toml`
- 创建：`libs/runtime_core/runtime_core/__init__.py`
- 创建：`libs/model_gateway/pyproject.toml`
- 创建：`libs/model_gateway/model_gateway/__init__.py`
- 创建：`libs/tool_runtime/pyproject.toml`
- 创建：`libs/tool_runtime/tool_runtime/__init__.py`
- 创建：`libs/artifact_core/pyproject.toml`
- 创建：`libs/artifact_core/artifact_core/__init__.py`
- 创建：`libs/trace_core/pyproject.toml`
- 创建：`libs/trace_core/trace_core/__init__.py`
- 创建：`libs/policy_core/pyproject.toml`
- 创建：`libs/policy_core/policy_core/__init__.py`
- 创建：`libs/app_templates/pyproject.toml`
- 创建：`libs/app_templates/app_templates/__init__.py`

- [ ] **步骤 1：创建包元数据**

分别创建以下文件。

`libs/harness_domain/pyproject.toml`：

```toml
[project]
name = "harness-domain"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0"]
```

`libs/runtime_core/pyproject.toml`：

```toml
[project]
name = "runtime-core"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["langgraph>=0.2.0", "pydantic>=2.0"]
```

`libs/model_gateway/pyproject.toml`：

```toml
[project]
name = "model-gateway"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0", "httpx>=0.27.0"]
```

`libs/tool_runtime/pyproject.toml`：

```toml
[project]
name = "tool-runtime"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["jsonschema>=4.0.0", "pydantic>=2.0"]
```

`libs/artifact_core/pyproject.toml`：

```toml
[project]
name = "artifact-core"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0"]
```

`libs/trace_core/pyproject.toml`：

```toml
[project]
name = "trace-core"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0"]
```

`libs/policy_core/pyproject.toml`：

```toml
[project]
name = "policy-core"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0"]
```

`libs/app_templates/pyproject.toml`：

```toml
[project]
name = "app-templates"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["pydantic>=2.0"]
```

- [ ] **步骤 2：创建包标记文件**

每个包的 `__init__.py` 使用以下内容：

```python
__all__: list[str] = []
```

- [ ] **步骤 3：验证库包目录**

运行：

```powershell
Get-ChildItem libs -Recurse -Filter pyproject.toml | Select-Object -ExpandProperty FullName
```

预期：输出列出 `libs` 下 8 个 `pyproject.toml` 文件。

## 任务 5：Studio UI 外壳

**文件：**
- 创建：`apps/studio/package.json`
- 创建：`apps/studio/index.html`
- 创建：`apps/studio/src/main.tsx`
- 创建：`apps/studio/src/App.tsx`
- 创建：`apps/studio/src/styles.css`
- 创建：`apps/studio/tsconfig.json`
- 创建：`apps/studio/vite.config.ts`

- [ ] **步骤 1：创建 Studio 包**

创建 `apps/studio/package.json`：

```json
{
  "name": "@agent-harness/studio",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 5173",
    "build": "tsc && vite build",
    "preview": "vite preview --host 0.0.0.0 --port 4173"
  },
  "dependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^5.4.11",
    "typescript": "^5.7.2",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {}
}
```

- [ ] **步骤 2：创建 Vite 和 TypeScript 配置**

创建 `apps/studio/vite.config.ts`：

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    host: "0.0.0.0",
    port: 5173
  }
});
```

创建 `apps/studio/tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ES2020"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"],
  "references": []
}
```

- [ ] **步骤 3：创建 HTML 和 React 入口**

创建 `apps/studio/index.html`：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Agent Harness Studio</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

创建 `apps/studio/src/main.tsx`：

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { App } from "./App";
import "./styles.css";

ReactDOM.createRoot(document.getElementById("root") as HTMLElement).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

- [ ] **步骤 4：创建第一版控制台外壳**

创建 `apps/studio/src/App.tsx`：

```tsx
const navItems = ["Agents", "Runs", "Artifacts", "Tools", "Models", "Approvals"];

export function App() {
  return (
    <main className="shell">
      <aside className="sidebar">
        <div className="brand">Agent Harness</div>
        <nav>
          {navItems.map((item) => (
            <button className="navItem" key={item} type="button">
              {item}
            </button>
          ))}
        </nav>
      </aside>
      <section className="workspace">
        <header className="topbar">
          <div>
            <p className="eyebrow">Control Plane</p>
            <h1>Run Console</h1>
          </div>
          <span className="status">Scaffold</span>
        </header>
        <section className="timeline">
          <div className="step">
            <span className="dot" />
            <div>
              <h2>Harness scaffold ready</h2>
              <p>Next slices will add Agent, Run, Trace, Artifact, and Approval APIs.</p>
            </div>
          </div>
        </section>
      </section>
      <aside className="detail">
        <h2>Details</h2>
        <p>Select a run step, tool call, model call, artifact, or approval item.</p>
      </aside>
    </main>
  );
}
```

创建 `apps/studio/src/styles.css`：

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family:
    Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #f6f7f9;
  color: #1b1f24;
}

button {
  font: inherit;
}

.shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr) 320px;
}

.sidebar {
  border-right: 1px solid #d9dee7;
  background: #ffffff;
  padding: 20px 14px;
}

.brand {
  font-size: 15px;
  font-weight: 700;
  margin: 0 6px 20px;
}

.navItem {
  width: 100%;
  display: block;
  border: 0;
  border-radius: 6px;
  background: transparent;
  text-align: left;
  padding: 10px 12px;
  color: #3d4654;
}

.navItem:hover {
  background: #eef2f7;
}

.workspace {
  min-width: 0;
  padding: 24px;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #d9dee7;
  padding-bottom: 18px;
}

.eyebrow {
  margin: 0 0 4px;
  font-size: 12px;
  color: #657083;
}

h1,
h2,
p {
  margin-top: 0;
}

h1 {
  margin-bottom: 0;
  font-size: 24px;
}

.status {
  border: 1px solid #b7c1d1;
  border-radius: 999px;
  padding: 6px 10px;
  font-size: 13px;
  color: #354052;
}

.timeline {
  padding-top: 24px;
}

.step {
  display: flex;
  gap: 12px;
  padding: 16px 0;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  background: #2f6fed;
  margin-top: 7px;
}

.step h2 {
  margin-bottom: 6px;
  font-size: 16px;
}

.step p,
.detail p {
  color: #657083;
  line-height: 1.5;
}

.detail {
  border-left: 1px solid #d9dee7;
  background: #ffffff;
  padding: 24px;
}
```

- [ ] **步骤 5：构建 Studio**

运行：

```powershell
pnpm --dir apps/studio install
pnpm --dir apps/studio build
```

预期：构建成功，并生成 `apps/studio/dist`。

## 任务 6：Docker Compose 本地栈

**文件：**
- 创建：`infra/.env.example`
- 创建：`infra/docker-compose.yml`

- [ ] **步骤 1：创建环境变量模板**

创建 `infra/.env.example`：

```dotenv
POSTGRES_DB=harness
POSTGRES_USER=harness
POSTGRES_PASSWORD=harness
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin
```

- [ ] **步骤 2：创建 Docker Compose 栈**

创建 `infra/docker-compose.yml`：

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - ../storage/local/postgres:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  minio:
    image: minio/minio:RELEASE.2025-04-22T22-12-26Z
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - ../storage/local/minio:/data

  control_api:
    build:
      context: ..
      dockerfile: services/control_api/Dockerfile
    environment:
      DATABASE_URL: postgresql+psycopg://harness:harness@postgres:5432/harness
      REDIS_URL: redis://redis:6379/0
      OBJECT_STORAGE_ENDPOINT: http://minio:9000
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - redis
      - minio

  runtime_worker:
    build:
      context: ..
      dockerfile: services/runtime_worker/Dockerfile
    environment:
      REDIS_URL: redis://redis:6379/0
    ports:
      - "8081:8081"
    depends_on:
      - redis

  studio:
    image: node:20
    working_dir: /workspace/apps/studio
    command: sh -c "corepack enable && pnpm install && pnpm dev"
    ports:
      - "5173:5173"
    volumes:
      - ..:/workspace
    depends_on:
      - control_api
```

- [ ] **步骤 3：启动本地栈**

运行：

```powershell
Copy-Item infra/.env.example infra/.env
docker compose --env-file infra/.env -f infra/docker-compose.yml up --build
```

预期：

```text
control_api 监听 0.0.0.0:8080
runtime_worker 监听 0.0.0.0:8081
studio 监听 0.0.0.0:5173
postgres、redis、minio 启动时没有 fatal error
```

- [ ] **步骤 4：验证健康检查**

另开一个终端运行：

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
Invoke-RestMethod http://127.0.0.1:8081/health
```

预期：

```text
status service
------ -------
ok     control_api
ok     runtime_worker
```

- [ ] **步骤 5：验证 Studio 可打开**

打开：

```text
http://127.0.0.1:5173
```

预期：页面显示 `Agent Harness`、`Run Console` 和 scaffold 时间线条目。

## 任务 7：最终验证与提交

**文件：**
- 验证前面任务创建的所有文件。

- [ ] **步骤 1：执行 Python 语法验证**

运行：

```powershell
python -m py_compile `
  services/control_api/app/main.py `
  services/control_api/app/settings.py `
  services/control_api/scripts/seed.py `
  services/runtime_worker/app/main.py `
  services/runtime_worker/app/celery_app.py
```

预期：命令退出码为 0。

- [ ] **步骤 2：执行前端构建**

运行：

```powershell
pnpm --dir apps/studio build
```

预期：命令退出码为 0。

- [ ] **步骤 3：执行 Docker 健康验证**

运行：

```powershell
docker compose --env-file infra/.env -f infra/docker-compose.yml up --build
```

预期：服务成功启动。然后验证：

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
Invoke-RestMethod http://127.0.0.1:8081/health
```

预期：两个接口都返回 `status: ok`。

- [ ] **步骤 4：提交脚手架**

如果当前目录已经初始化为 git 仓库，运行：

```bash
git add .
git commit -m "chore: scaffold agent harness workspace"
```

如果当前目录不是 git 仓库，跳过该步骤，并记录无法提交的原因。

## 自检

规格覆盖情况：

```text
已覆盖：
- Monorepo 结构
- Control API 服务边界
- Runtime Worker 服务边界
- Library 包边界
- Studio UI 外壳
- Docker Compose：PostgreSQL、Redis、MinIO、API、Worker、Studio
- 本地健康检查

下一份计划继续覆盖：
- SQLAlchemy 领域模型
- Alembic migration
- Run / Step / Tool / Artifact API
- LangGraph runtime graph
- Trace / Approval / SSE
- AI Director 样板模板
```

占位检查：

```text
本脚手架阶段没有未定义的实现占位。
seed 命令只打印种子类别，因为数据库模型会在下一阶段建立。
```

类型一致性：

```text
本阶段不引入共享领域类型。
服务名称保持一致：control_api、runtime_worker、studio、postgres、redis、minio。
```
