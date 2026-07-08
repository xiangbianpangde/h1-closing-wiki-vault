# 个人 Wiki 搭建方案 — research-tool 接入增强

生成日期：2026-07-07
status：draft
owner：yhn

> **v2 修订（2026-07-07）**：修正 3 处事实错误——原方案行数 772→771、测试数 417→411 passed/5 skipped（CLAUDE.md 旧记已过时，以实跑为准）、试跑样本 `wiki-dao-jian.../tree/` 不存在（该目录是退化格式）。新增：staging vault 先行、publisher 4 个硬要求、退化格式处理、Loop 判断修正。

> **关系**：本文是对 `个人Wiki搭建详细方案.md`（2026-07-05，771 行）的**增强**，不替换原方案。原方案覆盖 vault 结构、设计原则、页面模板、抗风险机制（§1–§14）；本文专注填补原方案 §11.3（v1.0 AI 增强）中留空的核心——**Ingest 引擎如何落地**，并给出与项目收尾 / 秘书助手 / DB 组联动的执行计划。

---

## 0. 为什么需要这份增强

原方案 §7.1 描述了 Ingest 流程（资料进 raw → 建来源页 → 提取摘要 → 生成概念页 → 更新 index → 记日志），但 §11.3 对"谁来做"只写了"加入 CLAUDE.md/AGENTS.md 规则文件"和一串工具名（claude-obsidian / pin-llm-wiki / wikiagent / memwiki / wei-llm-wiki），没有落地路径。

**核心判断：research-tool 就是原方案 v1.0 缺失的那台 Ingest 引擎。** 它的 6 阶段管道（Collect → Deepen → Clean → Extract → Organize → Report）已经实现了原方案 §7.1 Ingest 的第 1–5 步，而且产物结构与 vault 几乎同构。只差一个"发布层"把产物写进 vault。

本文解决三个问题：

1. research-tool 产物如何映射进原方案的 vault 目录（§3）
2. 发布层 `publish-wiki` 如何设计，使其产物是 vault 的一等公民而非外来异物（§4）
3. 这套东西怎么和你正在做的项目收尾 / 秘书助手 / DB 组串起来，分阶段落地（§6–§9）

---

## 1. 定位：research-tool 在系统里的角色

```mermaid
flowchart LR
    Src["B站 / X / GitHub / PDF / 微信 / 项目文件"] --> RT["research-tool<br/>6 阶段管道"]
    Pub["publish-wiki<br/>发布层"] --> Staging["Staging Vault<br/>05-wiki/research/"]
    RT -->|"research-output/<slug>/"| Pub
    Staging -->|"draft 待审阅"| Confirm["人工审阅"]
    Confirm -->|"提炼"| Concepts["concepts/<br/>methods/  (verified)"]
    Confirm -->|"经验"| Lessons["07-lessons/"]
    Staging -->|"跑通后并入"| RealVault["真实 vault<br/>(GAP/Bases 体系)"]
    Staging --> Git["GitHub 备份"]
    Sec["秘书助手"] -.->|"每晚触发 ingest<br/>催办 draft 审阅"| RT
```

一句话：**Obsidian 管"长期事实和经验"，research-tool 管"把零散资料编译成结构化知识页"，GitHub 管版本，秘书助手管调度和提醒。**

research-tool 不是替代你手动整理，而是替代原方案 §11.3 里那些"重型 LLM Wiki 工具"。它的优势：

- 本地已有、已跑通（**411 passed / 5 skipped，2026-07-07 实测**；注：`CLAUDE.md` 旧记 417 已过时）、已支持 MiniMax / DeepSeek
- 产物是纯 Markdown 文件，天然进 Obsidian
- 6 阶段可断点续跑，不靠单次 LLM 灵感
- 已经为你产出了多份高质量调研（wiki / 秘书助手 / 代码图谱），**这些是该进 vault 的第一批内容**——别让它们烂在 `research-output/` 里

---

## 2. 与总清单任务的对齐

总清单 §2（个人 Wiki 与文件系统）的任务，本文覆盖情况：

| 总清单任务 | 原方案覆盖 | 本文增强 |
|---|---|---|
| 确认 Obsidian vault 为主知识库 | §1 总定位 | — |
| 建立个人系统总控台 | §4.1 dashboard | §6 阶段一 |
| 建立 Wiki 一级目录 | §4 vault 目录 | §3 映射 research-tool 产物进 05-wiki/ |
| 建立 Inbox 机制 | §4.2 | — |
| 建立（各）模板 | §4.10 §5 | §4.2 research 节点模板 |
| 建立文件命名 / 备份 / 崩坏恢复规则 | §6 §10 | §5 draft→confirmed 流程 |
| 写详细文档计划 | 已有 | 本文即增强版 |

---

## 3. 结构映射：research-tool 产物 → vault 目录

**关键：映射到原方案 §4 的 vault 目录设计**（`05-wiki/`、`raw/`、`80-logs/`、`02-projects/`），不是通用 Karpathy 结构。注意：这是**目标结构**，真实 vault 当前是 GAP/Bases 体系，需先在 staging vault 验证后再决定并入方式（§4.5）。

### 3.1 research-tool 产物的三种实际形态

实盘调研后确认，`research-output/` 下的产物并非全部完整，publisher 必须兼容：

| 形态 | 内容 | 样本 | publisher 处理 |
|---|---|---|---|
| **完整** | `raw/`+`clean/`+`extracted/`+`tree/`+`report.md` | 标准管道全跑 | 全量映射（§3.2） |
| **无 extracted** | `raw/`+`clean/`+`tree/`+`report.md`，无 `extracted/` | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github/`（跳过 extract 阶段） | 跳过 entities stub，其余照常 |
| **退化** | 只有 `00-主表.md`+`report.md`（+ 手拼文件），无 `tree/`/`raw/`/`extracted/` | `wiki-dao-jian-shi-pin-x-2026-07-06/`（手动拼的 PoC） | 只发 `report.md`+`00-主表.md` 作最小 research 节点，跳过 N*.md / entities / raw |

### 3.2 完整形态的映射

| research-tool 产物 | vault 目标 | 转换 | 原方案依据 |
|---|---|---|---|
| `raw/` | `raw/<slug>/` | 直接复制，只读 | §2.3 raw 不可篡改 |
| `tree/00-主表.md` | `05-wiki/research/<slug>/index.md` | 链接→wikilink，加 frontmatter | §4.6 wiki index |
| `tree/N1..N7-*.md` | `05-wiki/research/<slug>/N*.md` | 同上，**S1-S4 保留** | §4.6（新增 research 子目录） |
| `report.md` | `05-wiki/research/<slug>/report.md` | 加 frontmatter | — |
| `extracted/{entities,relations,triples}.json`（可选） | `05-wiki/research/<slug>/entities/*.md` stub | 三元组→单页 stub | §4.6 |
| `raw/sources.json` | 来源索引（已含在 00-主表 来源索引段） | 不单独发 | — |
| （无） | 追加 `05-wiki/index.md` | Dataview 行注册 | §4.6 index.md |
| （无） | 追加 `05-wiki/log.md` + `80-logs/ingest-log.md` | Ingest 条目 | §4.6 §4.11 |
| （无） | `02-projects/<project>.md` 反向链接 | 若 topic 对应某项目，项目页加 `[[research/<slug>/index]]` | §4.3 |

### 3.3 设计决策：为什么放 `05-wiki/research/` 而不是直接进 concepts/methods

原方案 §4.6 的 `concepts/` / `methods/` / `tools/` 是**人工策展的"已确认知识页"**。research-tool 的节点是**"LLM 编译的研究草稿"**，符合原方案 §2.4"AI 只负责整理，最终判断权在人"和 §7.1"AI 总结必须标记 draft，人工确认后才 verified"。

所以分层：

```text
05-wiki/
  research/<slug>/        ← research-tool 产物，status: draft，保留 S1-S4 证据链
    index.md              ← 来自 tree/00-主表.md
    N1-x.md ... N7-x.md   ← 来自 tree/N*.md
    report.md
    entities/             ← 来自 extracted/*.json（可选，完整形态才有）
  concepts/               ← 人工从 research 提炼的确认概念页，status: verified
  methods/                ← 同上
  tools/
  workflows/
  people/
  projects/
```

**流程**：research-tool compile → `research/<slug>/`（draft）→ 你审阅 → 把可靠内容提炼进 `concepts/` / `methods/`（verified）→ 原 research 节点保留作证据链，不删不改。

这同时满足：

- 原方案 §2.3 raw 不可篡改（research 节点也不改，只提炼）
- 原方案 §2.4 AI 产出标记 draft
- 原方案 §7.1 来源可追溯（research 节点带 `来源NN` 引用，可回溯到 `raw/<slug>/`）

### 3.4 research-tool 节点的 S1-S4 与原方案页面 schema 的关系

research-tool 每个节点页有四段：`S1 原始资料依据` / `S2 核心观点提炼` / `S3 与其他节点的关系` / `S4 在主线中的位置`。这比原方案 §4.6 的 concept 页（定义+例子+关联）信息更密，是"研究页"而非"词条页"。

**决策：保留 S1-S4，作为 `type: source` 的研究页 schema。** 人工提炼成 concept/method 时，再按原方案 §5.1 的对应 type 重写。不要让 publish-wiki 自动拆分——那会丢证据链且需要 LLM 重写，违背"纯转换不调 LLM"的低成本原则。

---

## 4. publish-wiki 发布层设计

### 4.1 形态

新增命令：`research publish-wiki <slug> --vault <path> [--confirm] [--dry-run]`

- 独立于 6 阶段管道，只读 `research-output/<slug>/`，写 vault
- 代码位置：`research_tool/infrastructure/export/wiki_publisher.py`
- 纯文件转换，默认不调 LLM（省额度）
- 默认 `status: draft`；加 `--confirm` 才写 `status: verified`（对齐原方案 draft→confirmed）
- `--dry-run`：只打印将写哪些文件、改哪些 index/log 行，不落盘（§4.4 硬要求 1）
- **硬隔离**：只写 `05-wiki/research/<slug>/`、`raw/<slug>/`、追加 `index.md`/`log.md`；**永不写 `concepts/` / `methods/`**，避免覆盖人工确认页（§4.4 硬要求 3）

### 4.2 转换规则

**链接**：research-tool 的 `[N1 标题](N1-xxx.md)` → Obsidian `[[N1-xxx|标题]]`（wikilink + 别名）。主表里的节点索引链接同步转换。

**frontmatter**：严格用原方案 §5.1 的字段，不造新字段：

```yaml
---
type: source            # 原方案 §5.1 type 枚举；research 节点暂用 source，确认后提炼成 concept/method
status: draft           # 原方案 §5.1 status 枚举；--confirm 后变 verified
created: 2026-07-07
updated: 2026-07-07
source: research-tool/<slug>   # 指向 research-output 原始产物路径，可追溯
confidence: medium      # LLM 编译产出，未人工核实前 medium
owner: yhn
tags: [research, <auto-from-topic>]
links: [[<related-project>]]   # 若 topic 对应某项目
---
```

**index.md 追加**：往 vault `05-wiki/index.md` 追加一行 Dataview 可查的条目：

```markdown
- [[research/<slug>/index|<topic>]] — 2026-07-07, 7 节点, status: draft
```

**log 追加**：往 `05-wiki/log.md` 和 `80-logs/ingest-log.md` 各追加：

```markdown
- 2026-07-07 ingest: <slug> | 来源 68 | 节点 7 | status: draft | source: research-tool
```

**raw 复制**：`research-output/<slug>/raw/*` → `vault/raw/<slug>/`（只读，不改动）。

### 4.3 退化格式处理

publisher 启动时先探测 `research-output/<slug>/` 的形态（§3.1），按形态决定写什么：

- **完整 / 无 extracted**：按 §3.2 全量映射（无 extracted 时跳过 entities stub）
- **退化（无 `tree/` 无 `raw/`）**：只写 `05-wiki/research/<slug>/report.md` + `00-主表.md`（作为 index.md），frontmatter 标 `type: source` / `confidence: low`（手动拼装、无原始来源链），log 记 `形态: 退化`。不强行造 N*.md，不校验来源编号。

探测逻辑：`tree/` 存在 → 完整或无 extracted；`tree/` 不存在但有 `report.md` → 退化。

### 4.4 四个硬要求（实现时必须满足）

1. **`--dry-run`**：默认建议先 dry-run。打印将创建/覆盖的文件清单、将追加的 index/log 行，不落盘。退出码 0 才正式跑。
2. **幂等**：同一 `<slug>` 重复 publish 不重复追加 index/log 行。实现：追加前按 `slug` 查 `05-wiki/index.md` 和 `ingest-log.md` 是否已有该 slug 行，有则更新（改 status / updated 时间）而非新增。`research/<slug>/` 目录整体覆盖写（该目录是 publisher 的领地，可重写）。
3. **只写允许目录**：白名单 = `05-wiki/research/<slug>/`、`raw/<slug>/`、`05-wiki/index.md`、`05-wiki/log.md`、`80-logs/ingest-log.md`。写任何白名单外路径直接报错退出。`concepts/` / `methods/` / `02-projects/` 一律不写（项目反向链接由人工补）。
4. **来源编号校验**：完整形态下，扫描每个 `N*.md` 里的 `来源NN` 引用，校验 `NN` 能在 `raw/<slug>/` 找到对应文件（raw 文件名以 `NN-` 开头）。对不上的来源编号：打印警告 + 在 `ingest-log.md` 记 `来源校验: 失败 NN,NN`，但不中断发布（draft 允许瑕疵，人工 Lint 时处理）。

### 4.5 staging vault 先行

**不直接写进真实 vault。** 你的真实 Obsidian vault（`xbpd_obsidian`）是 GAP / Bases / frontmatter 体系，不是天然的 `05-wiki` 体系。直接往里写 `05-wiki/research/` 会和现有结构冲突。

正确顺序：

1. 建一个**独立 staging vault**（如 `C:\Users\yhn\Desktop\wiki-staging\`），按原方案 §4 的 `05-wiki/` + `raw/` + `80-logs/` 结构初始化（最小子集即可，不必建全 14 个顶层目录）
2. 所有 publish-wiki 试跑、`wiki_publisher.py` 测试都指向 staging vault
3. 在 staging 跑通：无断链、frontmatter 正确、index/log 幂等、来源编号校验通过
4. **再决定并入方式**：是把 `05-wiki/research/` 整个目录迁进真实 vault，还是在真实 vault 里建一个 `research/` 顶层目录承载，或保持 staging 作为长期 research 隔离区
5. 并入真实 vault 前，先备份真实 vault

### 4.6 可选 LLM 增强（后续）

默认纯转换。后续可加可选 LLM 调用（非必需）：

- 从 `report.md` 抽 tags
- 从 `extracted/triples.json` 生成 `concepts/` 候选页（仍标 draft，待人工确认）
- 生成 research 节点的人工审阅 checklist（"以下 3 条结论缺第二来源，建议核实"）

---

## 5. 与原方案 Ingest-Query-Lint 的衔接

原方案 §7 三段式，本方案如何嵌入：

### 5.1 Ingest（原方案 §7.1）

原方案描述的 7 步，现在由 research-tool + publish-wiki 自动完成前 6 步：

| 原方案 §7.1 步骤 | 执行者 |
|---|---|
| 1. 原始资料进 raw/ | research-tool Collect + Deepen（或手动放 raw/） |
| 2. 建立来源页 | publish-wiki（从 `raw/sources.json` + tree 来源索引） |
| 3. 提取摘要 | research-tool Clean + Extract（退化形态跳过） |
| 4. 生成概念 / 方法页 | research-tool Organize → publish-wiki 写 `research/<slug>/` |
| 5. 更新 index | publish-wiki 追加 `05-wiki/index.md` |
| 6. 更新项目页 | 人工补反向链接（publisher 不碰 `02-projects/`） |
| 7. 记日志 | publish-wiki 追加 `log.md` + `ingest-log.md` |

**第 7 步原方案要求"AI 总结标记 draft，人工确认后 verified"**——publish-wiki 默认 `status: draft`，`--confirm` 才 `verified`，严格对齐。

### 5.2 Query（原方案 §7.2）

不变。秘书助手 / AI 按 `08-memory` → `project-ledger` → 项目页 → `lessons` → `wiki` 的顺序查。research 节点带 `来源NN`，可回溯 `raw/`，满足原方案"生成答案时标注来自哪个页面、是否有原始来源"。

### 5.3 Lint（原方案 §7.3）

原方案每周 Lint。新增 research 专属检查项：

- `research/<slug>/` 下是否有节点仍 `status: draft` 超过 2 周（催审阅或归档）
- research 节点的 `来源NN` 是否都能在 `raw/<slug>/` 找到对应文件（断链检测，对应 §4.4 硬要求 4）
- 是否有 research 节点未被任何 `concepts/` / `methods/` 引用（孤立研究，提示提炼或归档）
- `80-logs/ingest-log.md` 与 `05-wiki/research/` 实际目录是否一致

---

## 6. 三阶段执行计划（对齐两天清单 + 验收清单）

> 注：两天清单（07-02 ~ 07-03）的 Day1 文件夹已建 `[x]`，内容任务多未开始。本计划从今天（07-07）起重新排期。

### 阶段一：v0.1 手动 + staging 试跑（1–2 天，达成最低验收）

**目标**：原方案 §11.1 v0.1 + 在 staging vault 验证 publish 管道通畅（先不写代码，手验格式）。

- [ ] 建 staging vault（`C:\Users\yhn\Desktop\wiki-staging\`），初始化 `05-wiki/` + `raw/` + `80-logs/` 最小子集
- [ ] 建 `05-wiki/index.md`（空 Dataview 占位）、`05-wiki/log.md`、`80-logs/ingest-log.md`
- [ ] **手动试跑 publish（完整形态样本）**：用 `research-output/ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github/`（有 raw/tree/report，无 extracted），按 §4 规则手动把 `tree/` 写进 `05-wiki/research/ge-ren-wiki/`，Obsidian 打开 staging vault 验证无断链、frontmatter 正确、来源编号能对上
- [ ] **手动试跑 publish（退化形态样本）**：用 `research-output/wiki-dao-jian-shi-pin-x-2026-07-06/`（只有 00-主表+report），按 §4.3 退化处理写进 `05-wiki/research/wiki-dao-jian/`，验证退化逻辑
- [ ] 真实 vault 不动；在真实 vault 建项目收尾卡（`02-projects/closing/*.md`，对齐项目收尾文档计划）——这部分是原方案 v0.1，与 publish 无关
- [ ] 建 `07-lessons/failure-patterns.md`、`08-memory/user-profile.md` + `risk-rules.md`（在真实 vault 或 staging，视你 v0.1 落点决定）
- [ ] 确认 GitHub 备份方式

**验收**（对齐验收清单 Wiki 节 + 最低验收）：staging vault 有首页和目录、两种形态样本都试跑成功、无断链、frontmatter 正确、有崩坏恢复流程（原方案 §10.1）、每个项目知道下一步。

### 阶段二：publish-wiki 自动化 + 项目收尾入库（本周）

**目标**：把"手动按规则写"变成"一条命令"，并把 5 个项目收尾卡 + 已有调研产物入库（仍先在 staging）。

- [ ] 写 `research_tool/infrastructure/export/wiki_publisher.py`（§4，含 4 硬要求）
- [ ] 加 CLI `research publish-wiki <slug> --vault <staging-path> [--confirm] [--dry-run]`
- [ ] 测试：对 `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github`（完整/无 extracted 形态）和 `wiki-dao-jian-shi-pin-x-2026-07-06`（退化形态）都跑通，`--dry-run` 先行，产物进 staging vault，Obsidian 打开无断链
- [ ] 测试幂等：同 slug 跑两次，index/log 不重复
- [ ] 测试来源校验：故意改一个 `来源NN` 指向不存在的文件，验证警告落 log
- [ ] 批量 publish 已有 research-output（wiki 调研、秘书助手调研、代码图谱调研、教育知识图谱调研）到 staging
- [ ] 每个项目收尾时：用 research-tool ingest 项目文件 / 笔记 → publish 进 staging `research/<project>/` → 人工提炼进项目收尾卡
- [ ] 启用 Dataview（原方案 §8 v0.2）
- [ ] **决定并入真实 vault 的方式**（§4.5 第 4 步）

**验收**：一条命令发布 research 产物进 staging vault；两种形态都跑通；4 硬要求全满足；首页 Dataview 列出所有 research slug；`80-logs/ingest-log.md` 有完整发布记录。

### 阶段三：v1.0 自动化 + 联动（本月）

**目标**：原方案 §11.3 v1.0，但引擎是 research-tool 而非外部重型工具。

- [ ] 写 `AGENTS.md`（vault 操作规则：research 节点可读写，concepts/methods 只读除非 `--confirm`）
- [ ] 秘书助手接入：每晚复盘 → 触发 research-tool ingest 当天 inbox → publish draft（§8）
- [ ] cron 每周 Lint（原方案 §7.3 + §5.3 research 专属检查）
- [ ] DB 组 wiki：research-tool 为 DB 组学习路线起草内容 → 人工提炼 → 发布到 DB 组 wiki（§9）
- [ ] GitHub 备份 vault 文本

---

## 7. 与项目收尾的联动

5 个项目（医学问诊助手 / ai-tutor / 字节比赛 / R-ICL / 学习文件集合），每个：

1. 收尾卡放 `02-projects/closing/<name>.md`（用原方案 §5.2 项目页 frontmatter）
2. 若有零散资料 / 笔记：用 research-tool ingest → `05-wiki/research/<project-slug>/`
3. 从 research 节点提炼"可复用经验" → `07-lessons/project-lessons/<name>.md`（用原方案 §5.3 经验页 frontmatter）
4. 项目页 `links: [[research/<project-slug>/index]]` 反向链接（人工补，publisher 不碰项目页）

这样项目收尾不只是填卡，而是把项目过程知识沉淀进 wiki，符合总清单 §1"每个项目补齐可复用经验"和项目收尾文档计划 §1"可复用经验"。

---

## 8. 与秘书助手的联动

原方案 §4.9 `08-memory/` 是秘书助手读取层。research-tool 的结构化产出可反哺：

- research-tool 的 `extracted/entities.json`（人 / 机构 / 概念，完整形态才有）→ 沉淀进 `08-memory/people.md`（人物记忆，对齐秘书助手文档计划 §3.4）
- 每条记忆带 `source: research-tool/<slug>`，符合秘书助手"每条记忆带来源"
- 秘书助手每晚复盘 → 若 inbox 有新材料 → 触发 `research collect + publish-wiki --draft` → 次日提醒你审阅
- research 节点 `status: draft` 超过阈值 → 秘书助手催办（对齐秘书助手 §5 逾期降级：1 天提醒、2 天降级、3 天重判、7 天归档）

**边界**（对齐原方案 §2.4）：research-tool 只产 draft，秘书助手只提醒审阅，确认后才进 `08-memory/` 和 `concepts/`。AI 不直接篡改核心记忆。

---

## 9. 与 DB 组 Wiki 的边界（含 Loop 判断修正）

原方案 §9 已明确个人 Wiki 与 DB 组 Wiki 分开。本方案的边界：

- **个人 wiki 用 research-tool**：DB 组学习路线 / 考核文档 / 发展方向，可以先在个人 wiki 的 `05-wiki/research/db-group-*/` 起草（私有想法），确认后发布到 DB 组 wiki
- **DB 组 wiki 走 Loop / 钉钉 / 共享文档**：不进个人 Obsidian vault
- **research-tool 可为 DB 组起草内容**：用 research-tool 调研"DB 组 Python 学习路线最佳实践" → publish 到个人 wiki 的 `research/` → 人工提炼 → 发布到 DB 组 wiki
- **不混淆**：DB 组任务台账以 DB 组 wiki 为事实源，个人 wiki 只留副本指针（原方案 §9 规则）

### 9.1 Microsoft Loop 判断修正（v2）

之前"Loop 无稳定 API"的判断过于绝对。据 Microsoft 官方文档，实际情况更细：

- **Loop component 可经 Graph 发送**：Graph `chatMessage` 支持发送含 Loop component 的消息到 Teams / chat（[chatMessage POST](https://learn.microsoft.com/en-us/graph/api/chatmessage-post?view=graph-rest-1.0)、[Loop components in Teams](https://learn.microsoft.com/en-us/microsoft-365/loop/loop-components-teams?view=o365-worldwide)）。所以"自动往 Loop 投内容"在 component 层面是可行的。
- **Loop 存储与合规**：Loop 内容落在 SharePoint Embedded 容器，有合规/存储边界的考量（[Loop compliance summary](https://learn.microsoft.com/en-us/microsoft-365/loop/loop-compliance-summary?view=o365-worldwide)）。
- **直接读写 Loop 页面的稳定 API 仍不成熟**：公开资料未显示有成熟的"读写 Loop 页面树"专用 API。
- **任务自动化走 Planner Graph API 更稳**：[Planner REST API](https://learn.microsoft.com/en-us/graph/api/resources/planner-overview?view=graph-rest-1.0) 相对稳定，但**仅支持 basic plans**，有范围限制。Graph 总览见 [Graph overview](https://learn.microsoft.com/en-us/graph/overview)。

**修正后的结论**：DB 组 wiki 的**协作界面**可用 Loop（人在 Loop UI 浏览/评论）；**自动化**以 Planner / Graph 为主（任务、日程），Loop component 投递可作为补充手段。但不把"自动读写 Loop 页面树"当作当前方案核心——与原方案 §9"Loop 更适合展示与协作"一致。

---

## 10. 验收标准（增强版）

在原验收清单 Wiki 节基础上，新增 research-tool 相关：

- [ ] `research publish-wiki` 命令存在且跑通（`--dry-run` 先行）
- [ ] 至少 1 个完整/无-extracted 形态 research-output 已发布进 staging `05-wiki/research/<slug>/`，Obsidian 打开无断链
- [ ] 至少 1 个退化形态 research-output 按 §4.3 处理，发布成功
- [ ] 发布的页面 frontmatter 符合原方案 §5.1（字段齐全、`status: draft`）
- [ ] `05-wiki/index.md` 能用 Dataview 列出所有 research slug
- [ ] `80-logs/ingest-log.md` 有发布记录，且重复 publish 不重复追加（幂等）
- [ ] 来源编号校验：`来源NN` 能在 `raw/<slug>/` 对上（抽样检查）
- [ ] 至少 1 个项目收尾卡有 `[[research/<slug>/index]]` 反向链接（人工补）
- [ ] publisher 写文件不越白名单（§4.4 硬要求 3）

---

## 11. 风险与降级

对齐原方案 §10 抗风险机制，新增 research-tool 专属风险：

| 风险 | 表现 | 降级 |
|---|---|---|
| LLM 截断（report 单次调用） | 长报告被截断 | 用 `config.report.yaml`（8192）或 `config.minimax.yaml`（32000） |
| MiniMax think 标签泄漏 | `<think&gt;...` 漏进正文 | `openai_client.py` 已打补丁 `_strip_think()`；pip 重装会冲掉，需重打 |
| 密钥未导大写 | 工具不读 `.env`，静默失败 | 用 `run_research.sh` 导出 `DEEPSEEK_API_KEY` / `TAVILY_API_KEY` 大写 |
| research 节点 draft 堆积 | 未审阅的 draft 越来越多 | Lint 检查 draft 超 2 周的催办；逾期 7 天归档（对齐原方案 §10.2） |
| 误 publish 覆盖人工页 | publish 覆盖 `concepts/` 已确认页 | publish-wiki 硬隔离（§4.4 硬要求 3），只写 `research/<slug>/`，永不写 `concepts/` / `methods/` |
| 幂等失效 | 重复 publish 追加重复 index/log 行 | §4.4 硬要求 2，按 slug 去重更新 |
| 退化形态误判 | 把退化当完整处理，造不出 N*.md 报错 | §4.3 启动时探测形态，退化只发 report+主表 |
| 直接写进真实 vault | 污染 GAP/Bases 体系 | §4.5 staging vault 先行，并入前备份 |
| 崩坏状态 | 状态差无法跑管道 | 原方案 §10.1 最低流程：只写 `inbox.md` + daily 一句状态，不补旧账 |

---

## 12. 立即行动清单

**第一批（今天–明天）**：

- [ ] 建 staging vault（`C:\Users\yhn\Desktop\wiki-staging\`）+ `05-wiki/`+`raw/`+`80-logs/` 最小子集
- [ ] **手动试跑 publish（完整/无-extracted 形态）**：把 `research-output/ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github/tree/` 按 §4 规则写进 staging `05-wiki/research/ge-ren-wiki/`，Obsidian 打开验证
- [ ] **手动试跑 publish（退化形态）**：把 `research-output/wiki-dao-jian-shi-pin-x-2026-07-06/`（00-主表+report）按 §4.3 写进 staging `05-wiki/research/wiki-dao-jian/`
- [ ] 在真实 vault 建 5 个项目收尾卡（对齐项目收尾文档计划）
- [ ] 写 `failure-patterns.md` + `user-profile.md` + `risk-rules.md`
- [ ] 确认 GitHub 备份方式

**第二批（本周）**：

- [ ] 写 `wiki_publisher.py`（含 4 硬要求）+ CLI 命令
- [ ] 两种形态都跑通 `--dry-run` + 正式发布到 staging
- [ ] 批量 publish 已有 research-output 到 staging
- [ ] 5 个项目 ingest + 收尾
- [ ] 决定 staging 并入真实 vault 的方式

---

## 13. 本方案依据

- 原方案：`个人Wiki搭建详细方案.md`（2026-07-05，771 行）
- 总清单 / 两天清单 / 验收清单：`01-checklists-清单/`
- 项目收尾计划：`02-project-closing-项目收尾/项目收尾文档计划.md`
- 秘书助手计划：`04-secretary-assistant-秘书助手/`
- DB 组 wiki 计划：`05-db-group-wiki-DB组Wiki/DB组Wiki搭建详细文档计划.md`
- research-tool 7 天 PoC + report（**退化形态样本**）：`research-output/wiki-dao-jian-shi-pin-x-2026-07-06/`（仅 `00-主表.md`+`poc-7day-playbook.md`+`report.md`，无 tree/raw/extracted）
- research-tool wiki 主调研（**完整/无-extracted 形态样本**）：`research-output/ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github/`（有 raw/clean/tree/report，无 extracted）
- research-tool 秘书+Loop 调研：`research-output/2026-07-03-wiki-secretary-research-summary.md`、`wiki-secretary-loop-research-20260703.md`
- research-tool 代码：`C:\Users\yhn\Desktop\research-tool\`（`research_tool/infrastructure/stages/organizer.py`、`docs/config.example.yaml`）
- research-tool 测试：`411 passed / 5 skipped`（2026-07-07 实测；`CLAUDE.md` 旧记 417 已过时）
- Microsoft Loop / Graph 文档：[Graph overview](https://learn.microsoft.com/en-us/graph/overview)、[Planner REST API](https://learn.microsoft.com/en-us/graph/api/resources/planner-overview?view=graph-rest-1.0)、[Loop components](https://learn.microsoft.com/en-us/microsoft-365/loop/loop-components-teams?view=o365-worldwide)、[chatMessage POST](https://learn.microsoft.com/en-us/graph/api/chatmessage-post?view=graph-rest-1.0)、[Loop compliance](https://learn.microsoft.com/en-us/microsoft-365/loop/loop-compliance-summary?view=o365-worldwide)
