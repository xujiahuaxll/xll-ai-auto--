# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Shape

SoulMate is a three-tier AI voice companion system with **one PRD per tier**, each driven by its own Ralph-agent branch:

| Tier | Path | Stack | Ralph branch | PRD |
|------|------|-------|--------------|-----|
| Mobile app | `soulmate_app/` | Flutter 3.5 / Dart, Riverpod, GoRouter, Isar, Dio | `ralph/soulmate-app` | `prd.json` (root) |
| Admin web | `pc-admin/` | React 19 + Vite + TypeScript, Ant Design 5, react-router-dom 7 | `ralph/soulmate-pc-admin` | `tasks/prd-pc-admin.json` |
| Backend API | `backend/` | FastAPI, async SQLAlchemy 2, PostgreSQL (asyncpg), JWT | shared | — |

The three tiers are developed against the same backend. `prd.json` and `tasks/prd-pc-admin.json` are user-story files consumed by the Ralph autonomous loop (`scripts/ralph/ralph.sh`). The loop separates roles per iteration: a developer agent (`scripts/ralph/CLAUDE.md`) implements the assigned story; a machine gate (`scripts/ralph/gate.sh`) runs tests/lint/build; an independent reviewer agent (`scripts/ralph/REVIEWER.md`) adversarially checks acceptance criteria; only then does the harness script itself flip `passes: true` (via `scripts/ralph/prd-tool.cjs` — agents must never edit prd.json). Rejections are fed back via `scripts/ralph/feedback/`; 3 strikes marks a story `blocked`. Story IDs (`US-xxx`, `PC-xxx`) appear in commit messages: `feat: PC-014 - RBAC 权限管理`.

## Common Commands

### Start everything

```bash
./start-all.sh          # boots Postgres+Redis (docker), backend, pc-admin; logs in ./logs/
./scripts/stop-all.sh   # kill backend + vite
```

Individual services: `scripts/start-backend.sh`, `scripts/start-pc-admin.sh`, `scripts/start-app.sh`, `scripts/status.sh`.

There are **three distinct launch paths** with different port maps — don't mix them up:

| Launcher | What it runs | Ports | Notes |
|----------|--------------|-------|-------|
| `start.sh` / `start.ps1` (run-tools kit) | Postgres in Docker + backend & pc-admin **on the host** | admin `3000`, API `8000`, PG `5433→5432` | Host runtimes (Node/Python) required; PIDs/logs under `run-tools-logs/`. See `RUN-TOOLS-README.md`. |
| `docker-start.sh` / `docker-start.ps1` | **Everything in Docker** (postgres, redis, backend, pc-admin behind nginx) via `docker-compose.yml` | admin `8081`, API `8080`, PG `5433`, Redis `6380` | Zero host runtimes. Ports come from root `.env` (`cp .env.docker.example .env`). See `RUN-IN-DOCKER.md`. |
| `start-all.sh` | Docker Postgres+Redis + host backend & pc-admin | admin `3000`, API `8000` | The original dev launcher documented above. |

Stop scripts pair by name: `stop.sh`/`stop.ps1`, `docker-stop.sh`/`docker-stop.ps1`, `scripts/stop-all.sh`. Docker default seed admin: `admin@example.com` / `Admin123!`.

Flutter is **never containerized**. Web build: `cd soulmate_app && flutter build web --release` (output `build/web/`); `start-web.ps1`/`stop-web.ps1` serve it locally.

### Backend (FastAPI, port 8000)

```bash
cd backend
uv venv .venv && source .venv/bin/activate
uv pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Tests (pytest + pytest-asyncio)
pytest                                    # all
pytest tests/test_safety_service.py       # one file
pytest tests/test_safety_service.py::test_name -v   # one test

# Lint / type-check
ruff check app/
mypy app/                                 # strict mode (see pyproject.toml)
```

Docs: `http://localhost:8000/docs`. Health: `/health`.

### PC Admin (Vite, **port 3000** — not 5173)

```bash
cd pc-admin
pnpm install
pnpm dev                                  # vite dev server, proxies /api → :8000
pnpm build                                # tsc && vite build
pnpm lint                                 # eslint, zero-warning policy
node verify-pages.cjs                     # Playwright smoke test against all pages
```

Note: `start-all.sh` claims port 5173 in its logs but `vite.config.ts` actually binds **3000**. Trust `vite.config.ts`.

### Flutter App

```bash
cd soulmate_app
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # regen Riverpod/Freezed/Isar
flutter run
flutter test
flutter test test/specific_test.dart
```

## Architecture

### Backend layering (`backend/app/`)

```
api/v1/endpoints/   # FastAPI routers — one per resource (auth, character, conversation, admin_*, etc.)
api/v1/router.py    # Aggregates routers under /api/v1; WS routers mounted directly in main.py
services/           # Business logic (auth, conversation, evolution, memory, safety, llm, asr, tts, ...)
models/             # SQLAlchemy 2.0 DeclarativeBase models
schemas/            # Pydantic v2 request/response models
core/               # config (pydantic-settings .env), database (async engine + get_db), security (JWT)
```

Key conventions:
- **Two JWT realms**: user tokens (`JWT_SECRET_KEY`) and admin tokens (`ADMIN_JWT_SECRET_KEY`) are independent — admin endpoints under `/api/v1/admin/*` validate against the admin secret only.
- `core/database.py` exposes `get_db()` as an async generator dependency that commits on success and rolls back on exception. New endpoints should depend on it, not construct sessions ad-hoc.
- WebSocket endpoints (`conversation_ws`) are registered on the root `FastAPI` app (see `main.py`), **not** under `/api/v1`. They live at `/ws/...`.
- Table creation runs in the `lifespan` startup hook — there is no Alembic migration flow wired up in the current code, despite the dependency being installed.
- When adding a new resource, the pattern is: model in `models/`, schema in `schemas/`, service in `services/`, endpoint module in `api/v1/endpoints/`, then add `include_router` line in `api/v1/router.py`.

### PC Admin (`pc-admin/src/`)

- **Single API surface**: `src/api/index.ts` holds the configured axios instance, all admin DTOs, and all endpoint functions. New admin features add their request/response types and methods to that one file.
- Auth: `admin_token` + `admin_refresh_token` in localStorage; the axios response interceptor auto-refreshes on 401 by hitting `/admin/auth/refresh` and replays the original request once. `PrivateRoute` in `App.tsx` gates everything except `/login`.
- Pages live in `src/pages/*.tsx` and are wired into `App.tsx` routes one-by-one — adding a page means: page file + route entry + (likely) menu item in `layouts/BasicLayout.tsx`.
- UI is **Ant Design 5 + zh-CN locale**, primary color `#1890ff`. Use AntD components; do not introduce a second UI library.
- `VITE_API_BASE_URL` (default `http://localhost:8000/api/v1`) is the only env var the admin needs.

### Flutter App (`soulmate_app/lib/`)

```
core/        constants, errors, network, storage, utils — shared infra
services/    api_service, websocket_service, storage_service, auth_service, audio_*, api_config_service
features/    auth, character, conversation, conversation_history, memories, profile, subscription
             (each feature has data/ domain/ presentation/ providers/ widgets/ pages/)
main.dart    ProviderScope → GoRouter with auth-aware redirect (splash → login/onboarding/home)
```

- **State management is Riverpod** (`flutter_riverpod` + `riverpod_generator`). Most state objects are codegen — touching them requires running `build_runner`.
- **Routing is GoRouter** with a single top-level `redirect` callback that consults `authProvider`. To add a route, register it in `_createRouter()` in `main.dart`. The router `refresh`es whenever `AuthState` changes.
- **Local DB is Isar** (`isar`, `isar_generator`) — used for offline message/character/memory cache.
- **Secrets/auth tokens** must go through `flutter_secure_storage` (already wired via `storage_service.dart`), never `SharedPreferences`.
- API base URL is resolved at runtime by `api_config_service.dart` — the splash screen tests connectivity and prompts via `ApiConfigDialog` on failure. Don't hardcode URLs.

## Conventions Specific to This Repo

- **Commits follow Ralph's format**: `feat: <STORY-ID> - <Story Title>` (e.g. `feat: PC-014 - RBAC 权限管理`). Match this when working on a PRD story.
- **`progress.txt`** at the repo root and under `scripts/ralph/` is an append-only log. The top `## Codebase Patterns` section is the canonical place for cross-story learnings — read it before starting a new story.
- The PRDs are **bilingual (Chinese-leaning)**. Acceptance criteria, story titles, and UI copy are in Chinese; code, identifiers, and commit prefixes are English.
- `verify-pages.cjs` / `verify-all.mjs` in `pc-admin/` are pre-existing Playwright scripts used as smoke tests for admin pages — prefer running them over hand-rolling new Playwright code.
- There is no CI/CD configuration in the repo; quality gates are local: backend `pytest` + `ruff` + `mypy`, pc-admin `pnpm lint` + `pnpm build`, Flutter `dart analyze` + `flutter test`.



## AI必须遵守规则
## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.


任何需要开发时（不论是新需求还是老的功能迭代，都必须遵守TDD模式）

开发时，根据任务数量来判断是否开启teams模式，尽量在任务一旦多个时候，就开启，我的要求，尽可能并行开发，但是并行也是每个人负责独立的任务，我对于效率有要求

## Teams 模式并行规则（强制）

**优先 teams 模式**：只要有 ≥ 2 个独立可并行任务（文件路径不冲突），必须开 teams 模式并行 agent，不要串行。

**并发上限 ≤ 20**，但实际开多少由「实测稳定边界」决定，不能盲目顶到 20：

### 并发数决策树（按顺序判断）

| 条件 | 推荐并发数 |
|------|-----------|
| 任务路径完全独立 + 每个 agent prompt < 1500 token + 文件 ≤ 3 | **可冲到 8-12** |
| 任务路径独立 + prompt 中等 + 文件 4-7 | **保守 4-6** |
| 任务复杂（多状态切换 / 跨服务联通 / 复杂 SQL） | **≤ 2 串行** |
| 上一批 stall 率 > 30% | **降级到 ≤ 2** |
| 重要 BUG 修复 / 主线流程 | **优先单跑**（避免被并发 stall 拖累） |

### 反 stall 规则（实测教训）

1. **极简 prompt**：每个 agent 的 prompt 控制在 ≤ 1500 token，先列文件清单 + 关键字段，不要拷贝大段需求文档
2. **拆细任务**：1 个 agent 负责 ≤ 3 文件（实测 6+ 文件 stall 率激增）。10 文件任务必须拆成 4-5 个 agent
3. **文件区域分离**：并行的 agent 文件路径不能重叠（避免锁竞争）。共享文件（如 ErrorCode.java）必须串行处理
4. **失败快速降级**：一批 agent 中 stall ≥ 30% → 立即停止后续派出，剩余任务改 ≤ 2 串行
5. **极端复杂任务专 agent**：用 specialized subagent_type（build-error-resolver / typescript-reviewer 等），别用 general-purpose

### Teams 模式适用场景

| 场景 | 是否用 teams |
|------|-------------|
| 一个 Sprint 内 ≥ 5 个独立子任务 | ✅ 必须 |
| 一个修复涉及 ≥ 3 个独立模块 | ✅ 必须 |
| 一组 ≥ 3 页面的前端开发 | ✅ 必须 |
| 单个文件的微调 | ❌ 主线程做 |
| 强依赖的串行流程（先 A 再 B 再 C） | ❌ 主线程做 |
| 调试 / 验证 / 排查根因 | ❌ 主线程做 |

### 派 agent 时强制声明

每次派 agent，在主线程 message 中必须报告：
- 派了几个（数字）
- 每个 agent 的任务一句话描述
- 文件路径不冲突的证据（agent 1 改 A/、agent 2 改 B/）
- 预估完成时间

## 交付标准（强制 · 项目最高目标）

**目标：一份"交付级、可商用、无 BUG、业务流转正常"的系统。** 不达标不算完。

### 接口完成定义（DoD - Definition of Done）

每一个需求文档中提到的接口必须满足全部 6 项才算完成：

1. **真实实现**：业务逻辑在 service 层真实写代码，**禁止** TODO/stub/throw NotImplemented
2. **真实读写数据库**：通过入参调用能真正 INSERT/UPDATE/SELECT/DELETE，可在 MySQL 验证数据
3. **真实跨服务调用**：跨 svc 的 RPC 真实联通（user-svc → product-svc 取价格快照等），不能 mock 死返回
4. **接入 Outbox/MQ**：涉及事件发布的（订单付款 / 等级变更 / 提现等）必须真实写 t_outbox + 异步 MQ 投递
5. **错误码完整**：业务异常用 ErrorCode 抛出，不能裸 RuntimeException
6. **自动化测试覆盖**：必须有单元测试 + 集成测试，覆盖正常路径 + 至少 2 个异常路径，覆盖率 ≥ 80%

### 前端页面完成定义（DoD）

每一个 UI 页面必须满足全部 5 项：

1. **页面结构完整**：所有需求文档中列出的元素都渲染出来
2. **数据真实联通后端**：调用真实 API（不是 mock 假数据），失败有错误提示
3. **交互完整**：按钮点击 / 表单提交 / 列表加载 / 下拉刷新 / 触底加载 等所有交互都工作
4. **状态管理正确**：loading / 成功 / 失败 / 空数据等所有状态都有对应 UI
5. **跨页面跳转正确**：navigateTo / redirectTo / switchTab 都能正常跳转，参数透传无误

### 端到端业务流转完成定义

每一条业务流必须能在真实环境跑通：
例如：

- **下单流转**：商品列表 → 详情 → 购物车/立即购买 → 收货地址 → 提交订单 → 微信支付 → 支付结果 → 订单详情 → 物流查询 → 确认收货
- **分销流转**：注册绑定推广人 → 下单产生佣金（FROZEN）→ 解冻定时任务 → 提现申请 → 后台审核 → 标记打款 → 钱包流水查询
- **分红流转**：等级满足 → 周期结算 → 三池清算 → 30 分钟可中止窗口 → 入账钱包
- **后台审核流转**：登录 → 待审列表 → 详情查看 → 审核操作（OTP）→ 状态变更 → 审计日志查询

### 自主执行模式（强制）

**用户说「一直执行直到完成」时**：
- 不要问用户「是否继续」「先做哪个」「要不要确认」
- 自主决策路径，自主修 BUG，自主补代码，自主跑测试
- 每完成一个里程碑（一组 DoD 闭环）按规则 push 到 GitHub
- 遇到真正阻塞（环境/权限/外部依赖）才停下报告
- 中间发现 BUG → 立即修，**不挂账 V2**
- 中间发现接口/UI 不全 → 立即补，**不挂账 V2**

