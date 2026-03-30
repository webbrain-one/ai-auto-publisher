# AI Auto Publisher — Roadmap

> 更新日期：2026-03-30
> 版本：v0.1.0 → v1.0

## 核心定位

**AI Auto Publisher 的核心价值不是"发文章"，而是"管文章的发布"。**

它是 AI 内容工作流的"最后一公里"中间件：接收已适配好的内容，负责路由分发、去重、重试、状态追踪和历史查询。内容生成和格式适配由上游 Agent 层负责（ADR-002）。

## 核心飞轮

```
信息采集 → 内容生成 → 多平台分发 → 数据反馈 → 策略优化 → 更好的内容
                          ↑ 本项目
```

当前项目处于飞轮的「多平台分发」环节。飞轮闭环的关键在于：发得出去 → 追踪得到 → 看得到效果 → 优化策略。

---

## v0.1.0 — 当前状态（MVP）

**已完成，可以停在这里。**

### 核心能力

| 能力 | 状态 | 说明 |
|------|------|------|
| REST API（6 端点） | 已完成 | publish / status / history / retry / platforms / health |
| MCP Server（4 工具） | 已完成 | publish_article / list_platforms / check_auth / get_publish_status |
| SQLite 持久化 | 已完成 | articles + publish_records + accounts 三表 |
| 数据库级去重 | 已完成 | 内容指纹（标题+内容前 500 字 MD5），重复时返回已有 task_id |
| 重试策略 | 已完成 | 指数退避，最多 3 次 |
| 并发控制 | 已完成 | 最多 3 平台同时发布 |
| Wechatsync Bridge | 已完成 | 9 个图文平台（知乎/掘金/CSDN/头条/简书/微博/B站专栏/WordPress/语雀） |
| 官方 API | 已完成 | 微信公众号 + Twitter |
| Playwright | 已完成 | 小红书/抖音/B站视频/YouTube（快手/TikTok 待实现） |
| 测试覆盖 | 已完成 | 40 tests passed（API / DB / Integration / Publishers） |

### 已知问题（从 review-findings.md 继承）

| ID | 问题 | 优先级 | 状态 |
|----|------|--------|------|
| P0-1 | DB 层未被调用 | P0 | **已修复** — publisher_hub.py 已完整接入 database 层 |
| P0-2 | 去重逻辑缺陷 | P0 | **已修复** — 使用 is_duplicate() 数据库级去重 |
| P0-3 | API 无认证保护 | P0 | **未修复** — 任何人可调用 |
| P1-4 | `--mode all` 阻塞 | P1 | **未修复** — uvicorn.run() 阻塞 MCP |
| P1-5 | 缺少 history API | P1 | **已修复** — GET /api/v1/history 已实现 |
| P1-6 | 缺少 retry API | P1 | **已修复** — POST /api/v1/retry/{task_id} 已实现 |
| P1-7 | DB/MCP 测试为零 | P1 | **已修复** — 40 tests 覆盖 DB + API + Integration |
| P2-8 | 同步 DB 阻塞事件循环 | P2 | 未修复 |
| P2-9 | 缺少 Dockerfile | P2 | 未修复 |
| P2-10 | 缺少结构化日志 | P2 | 未修复 |
| P2-11 | Playwright 验证不足 | P2 | 未修复 |
| P2-12 | 健康检查过于简单 | P2 | 未修复 |

**MVP 结论**：核心链路可用（发布 + 去重 + 追踪 + 重试 + 历史查询），但不适合暴露到公网（无认证），不适合高并发（同步 DB）。

---

## v0.2 — 生产安全底线

**何时做**：当你需要把服务部署到服务器，让 n8n/Dify/Cron 远程调用时。

**收益**：从"本地可用"变成"可安全部署的服务"。

| 任务 | 场景说明 | 预估工时 |
|------|---------|---------|
| API Key 认证中间件（`X-API-Key` header） | 防止未授权调用，最低安全门槛 | 2h |
| `--mode all` 修复（asyncio 并行启动 API + MCP） | 一个进程同时提供 REST + MCP，运维简化 | 2h |
| 健康检查增强（DB 连接 + Wechatsync Bridge 可达性） | 监控系统能发现问题 | 1h |
| 环境变量校验（启动时检查必填项） | 减少"启动成功但运行时报错"的情况 | 1h |

**验收标准**：`curl -H "X-API-Key: xxx" http://host:8000/api/v1/health` 返回详细健康状态。

---

## v0.3 — 性能与运维标准化

**何时做**：当你需要多人共用服务、或容器化部署到 K8s/Docker Compose 时。

**收益**：从"能用"变成"好用、可观测、可运维"。

| 任务 | 场景说明 | 预估工时 |
|------|---------|---------|
| 异步 DB（sqlalchemy[asyncio] + aiosqlite） | 并发发布时不阻塞事件循环 | 4h |
| Dockerfile + docker-compose.yml | 一键启动，包含数据卷持久化 | 2h |
| 结构化日志（JSON 格式 + 请求 ID 链路追踪） | 方便 ELK/Loki 采集分析 | 2h |
| Playwright 发布结果验证（页面元素检测替代 timeout） | 减少"以为成功实际失败"的误报 | 3h |

**验收标准**：`docker compose up -d` 一键启动，`docker compose logs -f` 看到结构化 JSON 日志。

---

## v0.4 — 发布闭环通知

**何时做**：当你在用 Cron 定时发布（无人值守），需要知道"发完了没"时。

**收益**：从"发了不知道结果"变成"发完主动通知"。

| 任务 | 场景说明 | 预估工时 |
|------|---------|---------|
| Webhook 回调（发布完成后 POST 到指定 URL） | n8n/Dify 可以接收回调触发后续流程 | 3h |
| 飞书 IM 通知（通过 lark-cli 发消息到群/个人） | Cron 跑完后飞书群收到"发布完成"消息 | 2h |
| 发布结果摘要模板（Markdown 格式，含平台+状态+链接） | 通知内容结构化、可读 | 1h |

**验收标准**：Cron 触发发布后，飞书群自动收到带平台链接的结果通知。

---

## v0.5 — 可观测性与稳定性

**何时做**：当平台和账号数量增多，需要系统化管理时。

**收益**：从"手动盯着"变成"有面板有指标"。

| 任务 | 场景说明 | 预估工时 |
|------|---------|---------|
| Dashboard（发布历史可视化，用 Streamlit 或 Next.js） | 看板查看历史发布、成功率、平台分布 | 8h |
| 平台级 Rate Limiting | 防止频繁调用触发平台风控 | 3h |
| Prometheus 指标暴露 | 发布成功率、延迟、错误率 | 2h |

---

## v1.0 — 全平台覆盖与飞轮闭环

**何时做**：当你验证了 MVP 的价值，决定正式投入时。

**收益**：从"发布工具"变成"AI for Marketing 执行层"。

| 任务 | 场景说明 | 预估工时 |
|------|---------|---------|
| Alembic 数据库迁移 | Schema 变更不丢数据 | 3h |
| TikTok/快手 Playwright 实现 | 补齐视频平台覆盖 | 6h |
| 数据反馈采集（阅读量/点赞/评论） | 闭环：发布 → 数据 → 策略优化 | 12h |
| 多账号矩阵管理 | MCN 机构场景：一个内容多账号分发 | 8h |
| OpenAPI Schema 标准化（给 Dify 用） | Dify 一键导入 | 2h |

---

## 不做的事（负收益清单）

| 不做 | 原因 |
|------|------|
| 自建 AI 内容生成引擎 | ADR-002：内容生成在 Agent 层，中间件不管 |
| 自建任务调度（Celery/Redis） | 用 n8n/Dify/Knot 的调度能力，不重复造轮子 |
| 实时数据分析 Dashboard | 先发布再说，数据反馈是 v1.0 的事 |
| 支持 50+ 平台 | 80/20 法则：17 个平台覆盖 95% 场景 |
| 多租户/SaaS 化 | 当前是个人/小团队工具，不做多租户隔离 |

---

## 与 content-publisher Skill 的关系

两者是**不同场景的解法**，不是替代关系：

| 维度 | content-publisher Skill | ai-auto-publisher |
|------|------------------------|-------------------|
| 使用者 | Cursor/Codex/OpenClaw Agent | n8n/Dify/Knot/Cron |
| 交互模式 | 人在环中，Agent 驱动 | 无人值守，API/MCP 驱动 |
| 内容生成 | 内置（Agent LLM 能力） | 外置（上游 Agent 负责） |
| 飞书支持 | lark-cli 直接调用 | 不支持（飞书在 Agent 层） |
| 去重/追踪 | ledger.yaml（轻量） | SQLite（持久化，可查询） |
| 安装门槛 | 零（Skill 文件即用） | 需 Python 环境 + 服务启动 |

**协作模式**：content-publisher Skill 可以在"分发执行"步骤中选择调用 ai-auto-publisher 的 MCP/REST API，获得去重和持久化追踪能力。
