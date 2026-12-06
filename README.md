# Smart — 智能知识库与个性化学习管理系统

Smart 是一个面向个人学习的智能知识库系统。用户上传自己的资料后，系统借助 AI 引擎自动切分知识点，并据此生成学习计划、练习题与动画讲解，形成「资料 → 知识点 → 计划 → 练习 → 反馈」的完整闭环。

业务数据全部存放在 Smart 自己的数据库中，AI 能力通过适配层调用外部 DeepTutor 引擎，两者进程隔离、单向取数，更换 AI 平台不影响历史数据。

---

## 目录

- [核心特性](#核心特性)
- [系统架构](#系统架构)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [数据模型](#数据模型)
- [接口概览](#接口概览)
- [关键机制](#关键机制)
- [测试与验证](#测试与验证)
- [常见问题](#常见问题)
- [安全说明](#安全说明)
- [许可证](#许可证)

---

## 核心特性

### 账号与权限

- 注册、登录、JWT 鉴权，登录态本地保存。
- 角色分为学生（`student`，注册默认）与管理员（`admin`）。
- 管理员可停用账号、重置密码，并访问管理后台；普通用户访问管理接口返回 403。
- 管理员不可停用自身账号；注册页只能创建学生账号。

### 知识库

- 新建 / 删除知识库，删除前会检查关联的知识点、题库与学习计划，由用户确认是否级联删除。
- 上传 PDF、Word、Markdown 等文档，由引擎异步解析并建立索引。
- 支持网页链接、联网搜索、书籍检索的结果直接入库。
- 文档在线预览：文本类文档直接展示提取正文，PDF 提供原始文件入口，链接类资源可跳转原网页。
- 文档与链接支持删除，删除后同步刷新列表与计数。
- 知识库问答采用连续聊天流，支持携带多轮历史上下文。

### 知识点

- 一键把资料切分为 8–20 个具体知识点，按章节分层，自动去重、幂等落库。
- 知识点以树状图或网状图展示，支持拖拽平移、滚轮缩放、点击节点查看详情。
- 知识点解析由 AI 生成结构化 Markdown，公式通过 LaTeX 图片服务渲染。
- 解析结果带缓存，同一知识点二次打开秒开；并发请求共享同一个 Promise，避免重复调用。
- 动画讲解按知识点类型自动选择 SVG 动画或左右分栏 HTML 交互演示，后端 3 小时缓存 + 前端 24 小时缓存。

### 学习计划

- 选择知识库、学习天数、每日时长与考试时间，自动生成按天分组的计划。
- 每天分为「学习」与「复习」两类任务：新知识点进入学习块，已学知识点按遗忘曲线节点进入复习块。
- 首日不排复习，最后一天只排复习；每日复习任务上限 4 个，超出部分自动顺延。
- 复习优先于新学分配时间，避免新学任务占满当日配额导致复习无法排期。
- 每个知识点带 1–5 星重要度与不超过 20 字的判断依据，前端按档位着色展示。
- 支持完成任务、跳过任务、重置计划与跨天顺延。

### 题库与练习

- 题库按知识库划分，支持文档批量导入（IMPORT）与 AI 出题（AI）两种来源。
- AI 出题支持「按重要程度分配」：5 星加题、4 星基准、3 星减题、1–2 星跳过，并返回分配明细。
- 自定义题量与分值：选择题、判断题、主观题分别配置，未设置时使用默认值。
- 支持按原顺序或随机打乱作答，支持不限时或 15/30/45/60 分钟倒计时，最后 60 秒高亮，超时自动交卷。
- 全部作答完成后一键提交，逐题回显得分与对错，最后展示成绩单与错题解析。
- 客观题规则判分，主观题走 AI 判分并按 0–100 分折算实得分。
- 错题自动进入错题本，可按知识点重新生成练习。

### 映射适配层

- 将外部文档片段与本地知识点自动建立映射关系。
- 四级匹配：路径精确匹配 → 别名表 → LLM 语义相似度 → 人工审核。
- 匹配结果先写入暂存表隔离，通过校验后才进入正式映射表；人工审核结果回写别名表，越用越准。
- 知识库名称在引擎中无精确匹配时，自动回退到引擎中第一个就绪的知识库。

### 反馈与管理后台

- 学生提交使用反馈，查看回复、删除自己的记录。
- 管理员按状态、类型、关键词筛选反馈，支持回复与关闭工单。
- 管理后台提供用户管理（列表、停用/启用、重置密码）与总览统计。

---

## 系统架构

```
┌──────────────────────────────────────────────┐
│  浏览器                                        │
│  web/index.html（单文件 SPA，无构建步骤）        │
└──────────────────┬───────────────────────────┘
                   │ REST + JWT
                   ▼
┌──────────────────────────────────────────────┐
│  Smart 业务层（FastAPI，默认 8004）             │
│  账号 / 知识库归属 / 知识点 / 计划 / 题库        │
│  练习 / 判分 / 错题 / 反馈 / 管理后台            │
│  ┌────────────────────────────────────────┐  │
│  │ AIProvider 抽象接口（Protocol）          │  │
│  │   └─ DeepTutorProvider（当前实现）       │  │
│  └────────────────────────────────────────┘  │
└───────────┬──────────────────┬───────────────┘
            │ REST（元数据）     │ WebSocket v2.0（AI 能力）
            ▼                  ▼
┌──────────────────────────────────────────────┐
│  DeepTutor 引擎（独立进程，默认 8001）           │
│  文档解析 / RAG 检索 / 知识点切分 / 出题 / 判分  │
│  / 动画讲解 / 语义相似度                         │
└──────────────────────────────────────────────┘
```

设计原则：

1. 业务数据主权在 Smart 自建数据库，AI 能力归引擎，引擎不可用时业务层降级返回而非整体崩溃。
2. 业务层只依赖 `AIProvider` 抽象接口，不直接依赖 DeepTutor 实现；替换点集中在 `adapter/container.py` 一处。
3. 所有业务数据按 `user_id` 隔离，跨用户不可见、不可操作。
4. 前端为单文件应用，改完刷新即生效，无需打包。

---

## 技术栈

| 层次 | 选型 |
| --- | --- |
| 后端框架 | Python 3.12 + FastAPI + Uvicorn |
| ORM / 数据库 | SQLAlchemy 2.0 + SQLite（生产可切 MySQL） |
| 鉴权 | JWT（python-jose）+ bcrypt（passlib） |
| 前端 | 原生 HTML / CSS / JavaScript，单文件 `web/index.html` |
| HTTP / WS 客户端 | httpx + websockets |
| AI 引擎 | DeepTutor（独立进程，REST + WebSocket v2.0） |
| 测试 | pytest |

---

## 目录结构

```
D:\Smart\
├── src\smart\
│   ├── api\
│   │   ├── main.py                 # FastAPI 入口、路由注册、静态页面挂载
│   │   ├── deps.py                 # JWT 解析、require_admin 等依赖
│   │   └── routers\
│   │       ├── auth.py             # 注册 / 登录 / 当前用户
│   │       ├── knowledge.py        # 知识库、文档、链接、问答、知识点切分
│   │       ├── question.py         # 题库、AI 出题、判分
│   │       ├── plan.py             # 学习计划与每日任务
│   │       ├── practice.py         # 组卷、提交、结算、断点续练
│   │       ├── visualize.py        # 知识点动画讲解与缓存管理
│   │       ├── mapping.py          # 映射同步与人工复核
│   │       ├── wrong.py            # 错题本
│   │       ├── feedback.py         # 用户反馈
│   │       ├── admin.py            # 管理后台
│   │       └── deeptutor_proxy.py  # 引擎文件代理
│   ├── adapter\
│   │   ├── provider\
│   │   │   ├── ai_provider.py          # AIProvider Protocol 与数据结构
│   │   │   └── deep_tutor_provider.py  # DeepTutor 远程实现（WS v2.0）
│   │   ├── matcher\pipeline.py         # 四级映射流水线
│   │   └── container.py                # Provider 单例注入
│   ├── knowledge\service.py        # 知识点切分、查询、解析缓存
│   ├── plan\service.py             # 排期算法（遗忘曲线 + 重要度）
│   ├── practice\service.py         # 组卷与批改
│   ├── question\service.py         # 题库与重要度缓存
│   ├── wrong\service.py            # 错题本
│   ├── user\service.py             # 账号与管理员逻辑
│   ├── jobs\daily.py               # 每日回流协程（默认关闭）
│   ├── models.py                   # SQLAlchemy ORM 模型
│   ├── config.py                   # 全部配置项
│   └── db.py                       # engine、Session、SQLite PRAGMA
├── web\index.html                  # 单文件前端
├── docs\                           # 设计任务书、代码说明书、测试报告
├── tests\smoke.py                  # 冒烟测试
├── smart_dev.db                    # SQLite 开发库（不入版本库）
├── .env.example                    # 环境变量样例
├── pyproject.toml
└── AGENTS.md                       # 项目开发约定与排错手册
```

---

## 快速开始

### 前置条件

- Python 3.12（3.11+ 均可）
- 可用的 DeepTutor 引擎源码，例如 `c:\Users\syf09\Documents\GitHub\DeepTutor`
- Windows PowerShell 5 或任意类 Unix Shell

### 1. 安装 Smart 依赖

```powershell
Set-Location 'D:\Smart'
python -m pip install -e .
```

### 2. 准备配置

```powershell
Copy-Item .env.example .env
```

所有配置项都有代码内默认值，本地开发不填也能跑通。上线前务必修改 `JWT_SECRET` 与数据库密码。

### 3. 启动 DeepTutor 引擎（8001）

```powershell
Set-Location 'c:\Users\syf09\Documents\GitHub\DeepTutor'
python -m deeptutor serve --port 8001
```

引擎就绪后，`http://127.0.0.1:8001/docs` 可访问，`GET /api/knowledge-bases/configs` 返回 200。

### 4. 启动 Smart 业务层（8004）

```powershell
Set-Location 'D:\Smart'
$env:PYTHONPATH='D:\Smart\src'
python -m uvicorn smart.api.main:app --host 0.0.0.0 --port 8004
```

必须让工作目录停留在 `D:\Smart`。数据库已配置绝对路径，但初始化时的部分 SQL 操作仍依赖当前目录。

### 5. 访问

| 地址 | 说明 |
| --- | --- |
| http://localhost:8004/ | 前端单页应用 |
| http://localhost:8004/docs | Swagger 接口文档 |
| http://localhost:8004/health | 健康检查 |
| http://localhost:8001/docs | DeepTutor 引擎接口文档 |

首次启动会自动建表，无需手动执行 SQL。

---

## 配置说明

配置读取顺序为「环境变量 > `.env` > 代码默认值」，定义在 `src/smart/config.py`。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `APP_NAME` | 智能知识库与个性化学习管理系统 | 应用名称 |
| `DEBUG` | `true` | 调试模式 |
| `DB_URL` | `sqlite:///D:/Smart/smart_dev.db` | 数据库连接串，生产可换 MySQL |
| `DEEPTUTOR_BASE_URL` | `http://localhost:8001` | 引擎 REST 地址 |
| `DEEPTUTOR_WS_URL` | `ws://localhost:8001/ws` | 引擎 WebSocket 地址 |
| `DEEPTUTOR_TIMEOUT` | `15` | 引擎调用超时（秒） |
| `JWT_SECRET` | `change-me-in-prod` | JWT 签名密钥，上线必须替换 |
| `JWT_ALGORITHM` | `HS256` | JWT 算法 |
| `JWT_EXPIRE_MINUTES` | `1440` | 登录有效期（分钟） |
| `SEMANTIC_SIMILARITY_THRESHOLD_AUTO` | `0.85` | 语义相似度达到该值自动入库 |
| `SEMANTIC_SIMILARITY_THRESHOLD_REVIEW` | `0.60` | 达到该值进入人工审核，低于则丢弃 |
| `DAILY_ROLLOVER_ENABLED` | `false` | 每日定时回流开关 |
| `DAILY_ROLLOVER_HOUR` | `0` | 触发小时 |
| `DAILY_ROLLOVER_INTERVAL_SECONDS` | `300` | 巡检间隔（秒） |

生成生产用密钥：

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

---

## 数据模型

所有表定义在 `src/smart/models.py`，共 15 张：

| 表名 | 说明 |
| --- | --- |
| `t_user` | 账号：用户名、密码哈希、昵称、角色、启用状态 |
| `t_knowledge_base` | 知识库归属：库名 + `user_id` |
| `t_kb_resource` | 知识库文档 / 链接资源记录 |
| `t_knowledge_point` | 知识点：科目、章节、名称、类型、解析正文、掌握度、遗忘曲线状态 |
| `t_learning_plan` | 学习计划：科目、考试日期、每日时长、总天数、状态 |
| `t_plan_task` | 每日任务：类型（学习/复习/练习）、日期、时长、状态、题目列表 |
| `t_question_bank` | 题库：名称与关联知识库 |
| `t_question` | 题目：类型、难度、题干、选项、答案、解析、来源 |
| `t_attempt_record` | 单题作答明细 |
| `t_practice_record` | 一次练习的汇总记录与得分 |
| `t_wrong_book` | 错题本 |
| `t_mapping_alias` | 人工沉淀的别名表（L2 匹配来源） |
| `t_mapping_staging` | 映射暂存区（待审核 / 已通过 / 已拒绝） |
| `t_mapping_chunk_point` | 正式映射表，业务查询唯一入口 |
| `t_feedback` | 用户反馈与管理员回复 |

SQLite 连接约定：每会话设置 `journal_mode=DELETE` 与 `busy_timeout=30000`，不使用 WAL，不启用 `pool_pre_ping`。

---

## 接口概览

所有业务接口统一带 `/api` 前缀，除注册、登录外均需 `Authorization: Bearer <token>`。

| 前缀 | 模块 | 代表接口 |
| --- | --- | --- |
| `/api/auth` | 账号 | `POST /register`、`POST /login`、`GET /me` |
| `/api/knowledge` | 知识库与知识点 | `GET /deeptutor/kbs`、`POST /deeptutor/kbs/{kb}/upload`、`POST /deeptutor/kbs/{kb}/analyze`、`POST /deeptutor/kbs/{kb}/ask`、`GET /points/tree`、`GET /points/{id}/explanation` |
| `/api/question` | 题库 | `GET/POST /banks`、`POST /banks/{id}/upload`、`POST /banks/{id}/ai-paper`、`POST /ai-generate`、`POST /judge` |
| `/api/plan` | 学习计划 | `POST /`、`GET /plans`、`GET /plans/{id}/days`、`POST /tasks/{id}/complete`、`POST /tasks/{id}/skip`、`POST /rollover` |
| `/api/practice` | 练习 | `GET /tasks/{id}`、`POST /tasks/{id}/submit`、`POST /tasks/{id}/finish`、`POST /kp/{id}/generate` |
| `/api/visualize` | 动画讲解 | `GET /kp/{id}`、`DELETE /kp/{id}/cache`、`DELETE /cache` |
| `/api/mapping` | 映射适配层 | `POST /sync`、`GET /review-queue`、`POST /review/{id}/approve`、`POST /review/{id}/reject` |
| `/api/wrong` | 错题本 | `GET /list`、`DELETE /{id}`、`POST /{id}/generate` |
| `/api/feedback` | 反馈 | `POST ""`、`GET /mine`、`DELETE /{id}` |
| `/api/admin` | 管理后台 | `GET /overview`、`GET /users`、`POST /users/{id}/status`、`POST /users/{id}/reset-password`、`GET /feedback` |
| `/api/deeptutor` | 引擎代理 | `GET /kbs`、`GET /{kb}/raw` |

完整字段与请求体以 `http://localhost:8004/docs` 为准，接口文档由代码自动生成，无手写文档。

---

## 关键机制

### 知识点切分

1. Smart 从引擎收集知识库资料正文，优先取网页来源的 Markdown，其次取较大的普通文档，单篇截断、总量封顶。
2. 通过 `chat` 能力加提示词，要求模型返回 `chapter`、`name`、`type` 的 JSON 数组，并附上已有知识点用于去重。
3. Smart 侧清洗代码块标记、解析 JSON、容忍中英文字段名，非法类型归为 `concept`。
4. 按「用户 + 科目 + 章节 + 名称」幂等写入，重复执行不会产生重复知识点。

注意：引擎没有独立的「切分知识点」接口，切分是业务层组合 `chat` 能力与提示词实现的。

### 四级映射匹配

| 级别 | 依据 | 置信度 |
| --- | --- | --- |
| L1 路径精确 | 文档路径与「科目/章节/名称」规范化后互相包含 | 1.0 |
| L2 别名表 | 人工沉淀的别名命中片段文本 | 0.95 |
| L3 语义相似度 | LLM 判断片段与知识点的语义接近程度 | 按阈值分档 |
| L4 人工审核 | 介于两个阈值之间进入暂存队列，审核后回写别名 | — |

L3 分数不低于 `0.85` 直接入库；介于 `0.60` 与 `0.85` 之间写入暂存表；低于 `0.60` 丢弃。正式映射写入 `t_mapping_chunk_point`，以 `chunk_ref` 唯一约束保证幂等。

### 学习计划排期

- 遗忘曲线节点：记忆类为第 1/4/11/25/55 天，概念类为第 3/10/24/54 天，流程类为第 3/10/24 天，设计类为第 14/42 天。
- 第 1 天只排学习任务，最后一天只排复习任务。
- 先按当天时长分配复习任务，剩余额度再分配给新学知识点。
- 每日复习上限 4 个，超出部分顺延到后续日期，不丢弃。
- 剩余知识点按剩余可分配天数均分，并受每日时长约束。
- 重要度 5 星加 1 题、4 星基准、3 星减 1 题（最少 1 题）、1–2 星不出题。

### 图谱连线

图谱不存储关系边，每次渲染时由前端现算：

- 树状视图：根节点连章节，章节连本章知识点，纯粹按 `chapter` 分组。
- 网状视图：章节 hub 连本章知识点形成结构线；同章节知识点首尾相连形成环线；跨章节按名称二元组 Dice 相似度取 top2、分数不低于 0.16 的连接绘制绿色虚线。

跨章节连线只反映名称字面相似，系统不自动推理知识点之间的前置、因果或相关关系。

### AI 调用与容错

- 引擎调用统一走 WebSocket v2.0 的 `start_turn` 协议，字段为 `content`、`knowledge_bases`、`tools`、`capability`。
- 需要模型直接返回正文时显式传 `tools=[]`，避免引擎自动挂载 `exec` 工具把结果写进文件。
- `DeepTutorProvider` 的 WS 调用失败会返回空字符串而不抛异常，上层必须判断空值并走降级（静态 SVG、默认分等）。
- 动画讲解接口返回 `cached` 标识；后端缓存 3 小时，前端 localStorage 缓存 24 小时。

---

## 测试与验证

```powershell
Set-Location 'D:\Smart'
$env:PYTHONPATH='D:\Smart\src'

# 冒烟测试
python tests\smoke.py

# 使用 pytest（若已安装 dev 依赖）
python -m pytest
```

人工验收建议覆盖：

1. 注册 → 登录 → 进入主界面，未登录请求被拦截。
2. 上传文档 → 一键切分 → 知识点以 Markdown 正确渲染。
3. 新建计划 → 按天查看任务 → 完成或跳过 → 进度与掌握度更新。
4. 组卷 → 全部作答 → 一键提交 → 逐题回显 → 成绩单与错题解析。
5. 两个不同账号之间知识库、知识点、计划、练习记录互不可见。
6. 停掉 DeepTutor 引擎后，业务层给出明确提示且其他模块仍可使用。

---

## 常见问题

**接口返回 500，日志出现 `unable to open database file`**

多为 SQLite 连接池被后台协程污染。确认 `DAILY_ROLLOVER_ENABLED=false`，并重启业务层以重建连接池。

**知识库列表为空**

先检查 8001 端口的 DeepTutor 引擎是否启动。知识库列表依赖引擎返回数据，引擎停止时业务库数据不会丢失，启动后刷新即可恢复。

**前端改动不生效**

浏览器缓存了旧版 JS。使用 `Ctrl+Shift+R` 强制刷新，后端已为首页设置 `Cache-Control: no-store`。

**动画讲解一直转圈**

依次排查：业务层是否启动、引擎 WS 是否可连、返回内容是否只是几百字符的兜底 SVG。真实 AI 动画的 `render_content` 通常超过 1000 字符。

**管理员登录后卡在「登录中」**

确认登录成功后隐藏了所有登录相关页面；管理员登录页若未隐藏会遮挡主界面。

**登录后提示「登录已失效」**

通常是会话切换时残留的在途请求未携带 token 导致 401。确认前端已做空 token 拦截与 401 隔离。

更多排错细节见 [AGENTS.md](AGENTS.md)。

---

## 安全说明

- 密码使用 bcrypt 加盐哈希存储，不保存明文。
- `.env` 与 SQLite 数据文件不入版本库；上线前替换 `JWT_SECRET`。
- 所有业务接口按 JWT 识别用户，跨用户数据不可见、不可操作。
- 管理员接口统一经过 `require_admin` 校验，非管理员返回 403。
- CORS 当前为全开放配置，仅适合本地开发；生产需收敛为具体域名。

---

## 许可证

本项目采用仓库根目录 [LICENSE](LICENSE) 中的许可协议。
