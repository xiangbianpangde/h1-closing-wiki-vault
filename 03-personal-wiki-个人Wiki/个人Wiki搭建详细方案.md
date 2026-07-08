# 个人 Wiki 搭建详细方案

生成日期：2026-07-05

本文不是基于 `00-调研总览.md` 的摘要改写，而是综合了三类材料：完整 Wiki 调研报告、X 平台补充调研、AI 秘书助手调研中的 Obsidian/长期记忆/Loop 连接部分，以及你已经建立的任务清单和文档计划。

## 0. 资料库位置索引

调研资料库根目录：

```text
C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted
```

| 内容模块 | 对应资料库位置 | 覆盖内容 |
|---|---|---|
| Wiki 主调研 | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github\report.md` | Obsidian、LLM Wiki、GitHub/B站实践、raw/wiki/assets、CLAUDE.md/AGENTS.md、Ingest/Query/Lint |
| Wiki X 平台补充 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\report.md` | X 平台经验、Karpathy LLM Wiki、OpenWiki、claude-obsidian、PARA、知识腐烂风险 |
| Wiki 知识树主表 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\00-主表.md` | Wiki 调研的结构化节点、因果链、交叉关联 |
| LLM Wiki 核心概念 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N1-LLM-Wiki-模式的核心概念与价值.md` | LLM Wiki 与传统 RAG/对话式 AI 的区别 |
| 工具与平台对比 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N2-主流工具与平台对比.md` | OpenWiki、claude-obsidian、工具选型 |
| Obsidian 实践方法 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N3-基于-Obsidian-的实践方法.md` | Obsidian 作为知识 IDE 的落地方式 |
| 数据集成与自动化 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N4-数据集成与自动化.md` | MCP、GitHub Actions、自动化摄入 |
| 知识结构策略 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N5-知识库结构与组织策略.md` | PARA、元数据、知识图谱、目录组织 |
| 社区生态与趋势 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N6-社区生态与未来趋势.md` | PaperWiki、Open Knowledge Format、Agent OS 趋势 |
| GitHub/B站原始来源库 | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github\raw\` | GitHub/B站原始抓取材料 |
| Wiki 主调研清洗库 | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github\clean\` | 已清洗的 GitHub/B站材料 |
| X 平台原始来源库 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\raw\_disambig\` | X 平台原始/去歧义材料 |
| Wiki 结构化抽取库 | `ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\extracted\` | entities、relations、schema、triples |
| 秘书助手与 Obsidian 连接 | `ai-mi-shu-zhu-shou-chang-qi-ji-yi-ri-cheng-ren-wu-guan-li-microsoft-loop-obsidian-wiki-lian-jie\tree\N3-基于Obsidian的知识管理与记忆连接.md` | Obsidian 作为 AI 记忆载体、跨会话上下文 |
| 当前任务总清单 | `C:\Users\yhn\Desktop\2026-07-02_上半年收尾与Wiki建设\01-checklists-清单\00-总清单.md` | 你的任务范围、项目收尾、Wiki、秘书助手、DB 组要求 |
| 原 Wiki 文档计划 | `C:\Users\yhn\Desktop\2026-07-02_上半年收尾与Wiki建设\03-personal-wiki-个人Wiki\个人Wiki搭建详细文档计划.md` | 你原先设定的 Wiki 文档问题、目录、抗风险要求 |

## 1. 总定位

个人 Wiki 的目标不是“把所有东西都整理得很好看”，而是建立一个长期可维护、AI 可读取、你在状态不稳定时也能恢复秩序的个人知识与文件系统。

本系统的核心判断：

- Obsidian 是个人知识库和长期记忆的主载体。
- GitHub 是版本备份、代码/文本可追溯、跨设备恢复的支撑层。
- 微信只作为临时入口，不作为最终存档位置。
- 桌面文件夹是文件中转站和项目归档区，不是长期知识结构本体。
- Loop/钉钉更适合团队协作与 DB 组任务副本，不替代个人 Wiki。

一句话：Obsidian 管“长期事实和经验”，桌面文件夹管“文件实体”，GitHub 管“版本与备份”，微信/钉钉管“消息入口”，Loop 管“协作任务”。

## 2. 设计原则

### 2.1 先能坚持，再逐步增强

你已经明确偏好“先简单能坚持，后续升级为完整强大但维护成本高”。因此本方案分两层：

- v0.1：Markdown + Obsidian + 手动流程，保证今天就能用。
- v1.0：引入 LLM Wiki、自动 ingest、lint、MCP、Loop/Graph API 等自动化能力。

v0.1 不追求全自动。它只要求你每天能把信息丢进唯一入口，并能在第二天找回任务、项目、经验和文件。

### 2.2 单一事实源

每类信息只能有一个最终权威位置：

| 信息类型 | 最终事实源 | 临时入口 |
|---|---|---|
| 项目状态 | Obsidian 项目页 | 微信、桌面、GitHub Issue |
| 项目文件实体 | 桌面/项目文件夹或 GitHub 仓库 | 微信文件、浏览器下载 |
| 个人经验 | Obsidian 经验库 | 每晚复盘、聊天记录 |
| 日程任务 | 秘书助手任务台账 | 微信、口头记录、临时便签 |
| 代码与可版本文档 | GitHub | 本地仓库 |
| DB 组协作任务 | Loop/钉钉/DB 组台账 | 群聊、会议记录 |

原则：可以有多个入口，但只能有一个归档位置。

### 2.3 原始资料不可篡改

LLM Wiki 调研中反复出现的结构是 `raw/`、`wiki/`、`assets/`：

- `raw/` 保存原始资料，只读，不修改。
- `wiki/` 保存消化后的知识页。
- `assets/` 保存图片、附件、截图等资源。

这条规则非常重要。它能避免 AI 或人工整理时把原始资料改坏，也能保证后续追溯。

### 2.4 AI 只负责整理，最终判断权在人

调研中一个核心风险是“知识腐烂”：AI 写错的内容如果进入 Wiki，会长期污染系统。因此：

- AI 生成的知识必须有来源、日期、可信度、验证状态。
- 重要结论不能只写“结论”，必须保留“来源路径”。
- 没有来源的内容只能进入 `待验证`，不能进入正式知识页。

## 3. 推荐总架构

```mermaid
flowchart LR
    WeChat["微信/临时消息"] --> Inbox["01-inbox 收集箱"]
    Desktop["桌面/袁浩岚的文件"] --> Raw["raw 原始资料"]
    GitHub["GitHub/代码仓库"] --> Raw
    Bili["B站/X/GitHub 调研资料"] --> Raw

    Inbox --> Triage["每日整理"]
    Raw --> Ingest["Ingest 消化"]
    Triage --> Wiki["wiki 结构化知识页"]
    Ingest --> Wiki
    Wiki --> Index["index 首页/索引"]
    Wiki --> Lessons["经验库"]
    Wiki --> Projects["项目页"]

    Wiki --> Lint["每周 Lint 检查"]
    Lint --> Fix["修复链接/元数据/过期内容"]
    Projects --> GitBackup["GitHub 备份"]
    Lessons --> Secretary["秘书助手长期记忆"]
```

## 4. Vault 顶层目录设计

下面是建议在 Obsidian vault 中使用的最终结构。现在不要直接批量写入你的 vault，先把它作为搭建蓝图；正式迁移时再一步一步创建。

```text
00-dashboard/
01-inbox/
02-projects/
03-areas/
04-resources/
05-wiki/
06-calendar/
07-lessons/
08-memory/
09-templates/
80-logs/
90-archive/
assets/
raw/
```

### 4.1 `00-dashboard/`

作用：系统入口。你每天打开 Obsidian 时先看这里。

建议页面：

```text
00-dashboard/
  Home.md
  Today.md
  Project-Index.md
  Task-Index.md
  Wiki-Index.md
  Risk-Dashboard.md
```

`Home.md` 必须包含：

- 今日硬任务
- 当前项目列表
- 本周必须推进事项
- 最近未整理 Inbox
- 最近逾期任务
- 快速入口：项目、经验、日程、秘书助手、DB 组

### 4.2 `01-inbox/`

作用：所有未整理内容的唯一入口。

你状态差时，不需要分类，只需要丢进这里。

建议结构：

```text
01-inbox/
  inbox.md
  wechat-capture.md
  quick-notes.md
  pending-files.md
```

规则：

- 微信里的想法、任务、文件，先写到 `wechat-capture.md`。
- 不知道放哪的内容，先写到 `inbox.md`。
- 文件实体先放桌面中转区，但必须在 `pending-files.md` 里登记。
- 每晚只清理当天新增内容，不强行补旧账。

### 4.3 `02-projects/`

作用：管理你正在做、准备收尾、已归档的项目。

结合你当前项目，建议结构：

```text
02-projects/
  active/
  closing/
    医学问诊助手.md
    ai-tutor.md
    字节比赛.md
    R-ICL.md
    学习文件集合.md
  archived/
  project-ledger.md
```

每个项目页必须回答：

- 项目目标是什么
- 当前状态是什么
- 最终产物有哪些
- 文件实体在哪里
- GitHub 仓库在哪里
- 遗留问题是什么
- 下一步是什么
- 是否继续、归档、交接、废弃
- 有哪些经验要沉淀到 `07-lessons/`

### 4.4 `03-areas/`

作用：长期责任区，不是短期项目。

建议：

```text
03-areas/
  学业.md
  科研.md
  DB组.md
  个人成长.md
  健康与生活.md
```

Area 与 Project 的区别：

- Project 有明确结束条件。
- Area 是长期维护对象。

例如“R-ICL”是项目，“科研能力建设”是 Area。

### 4.5 `04-resources/`

作用：存放可复用资料、教程、工具、论文、方法论。

建议：

```text
04-resources/
  ai-tools/
  wiki-methods/
  secretary-assistant/
  research-methods/
  courses/
  papers/
```

资料进入这里前必须完成最低消化：

- 这是什么
- 什么时候有用
- 关键方法是什么
- 与已有知识有什么关系
- 来源链接是什么

### 4.6 `05-wiki/`

作用：真正的结构化知识库，即调研中提到的 LLM Wiki 层。

建议：

```text
05-wiki/
  index.md
  log.md
  concepts/
  methods/
  tools/
  workflows/
  people/
  projects/
```

规则：

- `index.md` 是知识索引。
- `log.md` 记录重要知识变更。
- 概念页、方法页、工具页分开。
- 每页必须有来源、更新时间、可信度。

### 4.7 `06-calendar/`

作用：保存日程、计划、复盘的文本记录。

建议：

```text
06-calendar/
  daily/
  weekly/
  monthly/
  semester/
  two-month-plan.md
  next-semester-plan.md
```

日程最终由秘书助手管理，但 Wiki 要保存计划与复盘的历史记录。

### 4.8 `07-lessons/`

作用：保存“经验”，不是保存流水账。

建议：

```text
07-lessons/
  failure-patterns.md
  anti-risk-rules.md
  project-lessons/
  study-lessons/
  db-group-lessons/
```

经验页必须写成可复用规则：

- 触发场景
- 过去的问题
- 造成后果
- 下次规则
- 强制动作
- 对应项目/事件

例：

```text
当连续两天没有复盘时，不补旧账，只恢复今天，并把所有未完成任务降级成“最小可交付版本”。
```

### 4.9 `08-memory/`

作用：秘书助手读取的长期记忆层。

建议：

```text
08-memory/
  user-profile.md
  current-state.md
  current-projects.md
  task-rules.md
  risk-rules.md
  people.md
  decision-log.md
  memory-log.md
```

这是秘书助手与 Wiki 的连接点。不是所有笔记都进长期记忆，只有稳定、反复出现、未来会影响决策的信息才进入。

### 4.10 `09-templates/`

建议模板：

```text
09-templates/
  template-project.md
  template-source-note.md
  template-concept.md
  template-method.md
  template-tool.md
  template-lesson.md
  template-daily-review.md
  template-weekly-review.md
  template-decision.md
  template-person.md
```

### 4.11 `80-logs/`

作用：系统运行日志。

建议：

```text
80-logs/
  wiki-change-log.md
  ingest-log.md
  lint-log.md
  migration-log.md
```

### 4.12 `90-archive/`

作用：归档旧内容。

归档不是删除。归档必须保留：

- 原路径
- 归档日期
- 归档原因
- 是否可删除

## 5. 页面元数据规范

调研中 LLM Wiki 的关键能力来自机器可读的结构化 Markdown。建议所有核心页面使用 YAML frontmatter。

### 5.1 通用字段

```yaml
---
type: concept | method | project | source | lesson | memory | task | decision
status: draft | active | verified | stale | archived
created: 2026-07-05
updated: 2026-07-05
source:
confidence: low | medium | high
owner: yhn
tags:
  - wiki
links:
---
```

### 5.2 项目页字段

```yaml
---
type: project
status: closing
project: 医学问诊助手
stage: 收尾
priority: high
repo:
file_location:
owner: yhn
deadline:
next_action:
risk_level: medium
updated: 2026-07-05
---
```

### 5.3 经验页字段

```yaml
---
type: lesson
status: active
trigger:
related_project:
risk_type: delay | forget | overload | unclear | collaboration
rule:
created: 2026-07-05
updated: 2026-07-05
---
```

### 5.4 来源页字段

```yaml
---
type: source
source_type: bilibili | x | github | paper | doc | chat | local_file
url:
local_path:
captured: 2026-07-05
processed: false
confidence: unverified
---
```

## 6. 文件命名规则

建议采用“编号目录 + 中文标题”的方式，兼顾可读性与排序。

规则：

- 顶层目录使用 `00-dashboard` 这种固定编号，避免顺序混乱。
- 页面标题可以中文，但同类页面命名要一致。
- 项目页直接用项目名。
- 日期页使用 `YYYY-MM-DD.md`。
- 模板统一用 `template-xxx.md`。
- 不在文件名里使用过长描述。

不建议：

- `最终版1.md`
- `新建文本文档.md`
- `这个很重要.md`
- `整理一下.md`

建议：

- `2026-07-05.md`
- `医学问诊助手.md`
- `template-project.md`
- `anti-risk-rules.md`

## 7. Ingest-Query-Lint 工作流

完整调研中最稳定的 Wiki 工作流是三段式：Ingest、Query、Lint。

### 7.1 Ingest：资料进入 Wiki

适用对象：

- B站教程
- X 平台经验
- GitHub 项目
- PDF/论文
- 微信聊天记录
- 项目文档
- 本学期经验

流程：

1. 原始资料进入 `raw/` 或 `01-inbox/`。
2. 建立来源页，记录来源、日期、路径。
3. 提取摘要，但不把摘要当最终知识。
4. 生成概念页、方法页或工具页。
5. 更新 `05-wiki/index.md`。
6. 更新相关项目页或经验页。
7. 在 `80-logs/ingest-log.md` 记录处理情况。

最低要求：

- 每条重要知识必须能追溯到来源。
- 原始资料不修改。
- AI 总结必须标记为 `draft` 或 `unverified`，人工确认后才能改为 `verified`。

### 7.2 Query：从 Wiki 中提取答案

当你问“下学期怎么规划”“医学问诊助手还有什么没收尾”“我最近反复失败的模式是什么”时，秘书助手或 AI 应按以下顺序查：

1. `08-memory/current-state.md`
2. `02-projects/project-ledger.md`
3. 相关项目页
4. `07-lessons/failure-patterns.md`
5. `06-calendar/weekly/` 与 `daily/`
6. `05-wiki/` 中相关概念页

生成答案时必须标注：

- 来自哪个页面
- 是否有原始来源
- 哪些是事实
- 哪些是推测
- 哪些需要你确认

### 7.3 Lint：知识库健康检查

每周一次，检查：

- 是否有孤立页面
- 是否有未处理 Inbox
- 是否有缺失来源的结论
- 是否有过期项目状态
- 是否有断链
- 是否有重复概念页
- 是否有未归档结束项目
- 是否有任务台账与项目页不一致

Lint 输出到：

```text
80-logs/lint-log.md
```

## 8. Obsidian 插件建议

v0.1 必装：

- Dataview：用来从 YAML 字段生成项目表、任务表、经验表。
- Calendar 或 Periodic Notes：用来管理日记/周记。
- Tasks：如果你希望在 Obsidian 内直接管理任务。

v0.2 可选：

- Templater：自动插入模板。
- QuickAdd：快速捕获 Inbox。
- Day Planner：做日程块。
- Git：同步到 GitHub。

v1.0 可探索：

- Obsidian MCP/CLI：让 AI 读写 vault。
- Dida Sync：如果后续接入滴答清单。
- Graph View/Canvas：查看知识关联，不作为整理主流程。

## 9. 个人 Wiki 与 DB 组 Wiki 的边界

你的个人 Wiki 与 DB 组 Wiki 必须分开。

| 项目 | 个人 Wiki | DB 组 Wiki |
|---|---|---|
| 目标 | 个人知识、项目、经验、长期记忆 | 组内知识、项目台账、协作规范 |
| 权限 | 仅你本人 | 组内成员 |
| 工具 | Obsidian + GitHub | Loop/钉钉/共享文档 + 可选 GitHub |
| 内容 | 私人复盘、个人不足、项目私有想法 | 可公开给组员的路线、任务、文档 |
| 风险 | 隐私泄漏、知识腐烂 | 权限混乱、成员不更新、文件散落 |

规则：

- 私人反思不进 DB 组 Wiki。
- DB 组任务可以在个人 Wiki 留副本，但以 DB 组台账为协作事实源。
- DB 组文件如果来自钉钉，必须登记来源、负责人、更新时间。
- DB 组长期方向规划可以先在个人 Wiki 起草，再发布到 DB 组 Wiki。

## 10. 抗风险机制

### 10.1 崩坏状态下的最低流程

当你状态很差时，不执行完整整理，只执行三步：

1. 把所有未完成、未整理内容写进 `01-inbox/inbox.md`。
2. 在 `06-calendar/daily/YYYY-MM-DD.md` 写一句今天状态。
3. 从任务台账选一个最小任务推进 15 分钟。

不补旧账。只恢复今天。

### 10.2 任务逾期降级

任务逾期后不允许无限拖延，必须进入降级规则：

| 逾期时间 | 处理规则 |
|---|---|
| 1 天 | 重新确认下一步，压缩为 30 分钟动作 |
| 2 天 | 改成最小可交付版本 |
| 3 天 | 判断是否需要放弃、延期或求助 |
| 7 天 | 必须归档为停滞任务，并写明原因 |

### 10.3 每日固定打卡

最低打卡字段：

```text
今天必须完成：
今天实际完成：
逾期任务：
新增任务：
状态评分：
明天第一件事：
需要写入长期记忆的经验：
```

### 10.4 晚间强制复盘

复盘不是写长文，而是为了更新系统状态。

每晚只回答 5 个问题：

1. 今天有没有新增任务没有入台账？
2. 今天有没有重要文件没有登记？
3. 今天有没有项目状态变化？
4. 今天有没有一个经验要沉淀？
5. 明天第一件事是什么？

### 10.5 文件抗风险

规则：

- 微信文件当天下载并登记，不允许只留在聊天记录里。
- 重要文档至少存在两个位置：本地文件夹 + GitHub/云端备份。
- 项目最终产物必须有文件索引。
- 原始资料进入 `raw/` 后不修改。
- 任何“最终版”都必须写清版本日期。

## 11. 三阶段搭建计划

### 11.1 第一阶段：v0.1 可坚持版本

目标：不用自动化，先让系统跑起来。

任务：

- 建立 vault 顶层目录。
- 建立 `Home.md`。
- 建立 `project-ledger.md`。
- 为 5 个上半年项目建立项目页。
- 建立 `inbox.md`、`wechat-capture.md`、`pending-files.md`。
- 建立 `failure-patterns.md` 和 `anti-risk-rules.md`。
- 建立日复盘模板、项目模板、经验模板。
- 建立 `08-memory/` 下的基础记忆文件。

验收标准：

- 任意一个任务能找到所属项目。
- 任意一个项目能找到文件位置。
- 任意一条经验能找到触发事件。
- 微信里的重要内容不再只存在聊天记录里。
- 今天状态差时仍能执行最低流程。

### 11.2 第二阶段：v0.2 稳定维护版本

目标：让 Wiki 从“文件夹”变成“可查询系统”。

任务：

- 启用 Dataview。
- 用 YAML 字段生成项目总表。
- 用模板统一项目页、经验页、来源页。
- 建立每周 Lint 清单。
- 建立每月归档流程。
- GitHub 备份 Obsidian 文本内容。
- 把秘书助手的任务台账接入 Wiki。

验收标准：

- 首页自动列出 active/closing 项目。
- 首页自动列出逾期任务。
- 每周能输出一份 Wiki 健康报告。
- 任意一条重要知识能追溯来源。

### 11.3 第三阶段：v1.0 AI 增强版本

目标：引入 LLM Wiki 工作流。

可选路线：

- `claude-obsidian`：适合让 Claude/Codex 深度操作 Obsidian。
- `pin-llm-wiki`：适合命令行 ingest、queue、lint。
- `wikiagent`：适合 Python 工具链和自定义后端。
- `memwiki`：适合 Agent 长期记忆。
- `wei-llm-wiki`：适合知识进化、graph、refresh、evolve。

建议路线：

1. 先不用重型工具，手动跑 v0.1。
2. 稳定一周后，再加入 `CLAUDE.md` 或 `AGENTS.md` 规则文件。
3. 只开放 AI 读写 `01-inbox/`、`05-wiki/`、`08-memory/` 的指定文件。
4. 每周人工审查 AI 写入内容。
5. 最后再考虑自动抓取 B站/X/GitHub。

## 12. 必须写出的后续详细文档

你后续还需要写这些文档，每份都可以由秘书助手协助：

- `Wiki首页设计.md`
- `个人文件系统规则.md`
- `项目页模板说明.md`
- `经验库写作规则.md`
- `长期记忆写入规则.md`
- `GitHub备份规则.md`
- `微信资料转存流程.md`
- `每周Wiki-Lint清单.md`
- `DB组Wiki与个人Wiki边界.md`

## 13. 初始执行清单

第一批只做这些：

- [ ] 确认 Obsidian vault 实际路径
- [ ] 在 vault 中创建顶层目录
- [ ] 创建 `00-dashboard/Home.md`
- [ ] 创建 `01-inbox/inbox.md`
- [ ] 创建 `02-projects/project-ledger.md`
- [ ] 创建 5 个项目页
- [ ] 创建 `07-lessons/failure-patterns.md`
- [ ] 创建 `08-memory/user-profile.md`
- [ ] 创建 `08-memory/risk-rules.md`
- [ ] 建立晚间复盘模板
- [ ] 确认 GitHub 备份方式

## 14. 本方案依据的本地材料

- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github\report.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\report.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\00-主表.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N1-LLM-Wiki-模式的核心概念与价值.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N2-主流工具与平台对比.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N3-基于-Obsidian-的实践方法.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N4-数据集成与自动化.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N5-知识库结构与组织策略.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ge-ren-wiki-zhi-shi-ku-da-jian-x-ping-tai-jing-yan-bu-chong-diao-yan\tree\N6-社区生态与未来趋势.md`
- `C:\Users\yhn\Desktop\research-tool\research-output\2026-07-03-rerun-wiki-secretary-targeted\ai-mi-shu-zhu-shou-chang-qi-ji-yi-ri-cheng-ren-wu-guan-li-microsoft-loop-obsidian-wiki-lian-jie\report.md`
- `C:\Users\yhn\Desktop\2026-07-02_上半年收尾与Wiki建设\01-checklists-清单\00-总清单.md`
- `C:\Users\yhn\Desktop\2026-07-02_上半年收尾与Wiki建设\03-personal-wiki-个人Wiki\个人Wiki搭建详细文档计划.md`
