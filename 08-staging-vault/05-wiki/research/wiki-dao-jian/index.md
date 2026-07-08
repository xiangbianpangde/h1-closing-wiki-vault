---
type: source
status: draft
created: 2026-07-07
updated: 2026-07-07
source: research-tool/wiki-dao-jian-shi-pin-x-2026-07-06
confidence: low
owner: yhn
tags: [research, wiki, degenerate]
links: []
---

> 形态: 退化（无 tree/，手动拼装；仅 00-主表 + report，无 N*.md / raw/ / extracted/）

# Wiki 搭建 + 视频（YouTube/Bilibili）+ X 集成 — 调研总索引

> **主题**：怎样搭建一个以**视频（YouTube/Bilibili）**和**X（Twitter）**为核心信源的**个人/团队 Wiki**
> **生成**：2026-07-06 ｜ **信源**：Karpathy LLM Wiki gist + 飞书 ai-wiki + 7+ GitHub 项目实战 + 4 篇 B 站官方教程 + Chrome 扩展商店
> **覆盖**：3 大信源平台 × 4 层架构（采集 / 存储 / LLM 编译器 / 浏览）

---

## 一、知识树（11 节点）

| # | 节点 | 一句话 |
|---|------|-------|
| 1 | Wiki 形态全景 | 4 种范式：传统笔记 / LLM Wiki / AI Wiki 协作 / RAG 向量库 |
| 2 | LLM Wiki 三层架构 | Karpathy 方法论：raw + wiki + AGENTS.md Schema |
| 3 | 4 工具选型 | Obsidian / Logseq / Notion / Heptabase / Roam 对比 |
| 4 | 视频采集（YouTube+Bilibili） | yt-dlp + 字幕接口 + Whisper 兜底；3 大 GitHub 项目 |
| 5 | 视频转写（ASR） | 5 大方案：原字幕 / Groq Whisper / Paraformer-v2 / SiliconFlow / Faster-Whisper |
| 6 | 视频 RAG 索引 | ChromaDB / FAISS / LanceDB；parent-child 切片 + 时间戳引用 |
| 7 | 视频知识卡片生成 | 自动章节 + 重点 + 标签 + 思维导图（BiliSum 范式） |
| 8 | X 数据采集 | 官方 Archive + opencli 浏览器复用 + GraphQL 书签/likes |
| 9 | X → Obsidian 自动化 | x2o / twitter-to-obsidian / tweetxvault 三套 |
| 10 | LLM 编译器：Ingest / Query / Lint | 一次性 compile + 持续维护 + 健康检查 |
| 11 | 同步到飞书 / Notion | ai-wiki CLI + lark-cli 桥接；跨平台知识回流 |

---

## 二、节点关联图

```
[1 形态全景]
   ↓
[2 LLM Wiki 三层]──[3 工具选型]
   ↓                    ↓
   ├─ [4 视频采集] ──[5 ASR] ──[6 视频 RAG 索引] ──[7 知识卡片]
   │                                                       ↓
   └─ [8 X 数据采集] ───────────────────────┐
                                             ↓
                              [9 X → Obsidian 自动化]
                                             ↓
                              [10 LLM 编译器 (Ingest/Query/Lint)]
                                             ↓
                              [11 同步到飞书]
```

---

## 三、关键项目速查表

| 项目 | 平台 | 类型 | 链接 |
|------|------|------|------|
| **luotwo/llm-wiki** | 通用 | LLM Wiki 模板 | github.com/luotwo/llm-wiki |
| **ai-wiki (uilcire)** | 飞书 | AI 协作 Wiki CLI | npm: `@uilcire/ai-wiki` |
| **justinduplain/youtube-transcript-rag** | YouTube | 生产 RAG (FastAPI+LlamaIndex+Chroma) | github.com/.../youtube-transcript-rag |
| **effortless-guy/youtube-rag-scraper** | YouTube | CLI 批量建库 (yt-dlp+FAISS) | github.com/.../youtube-rag-scraper |
| **yangmain/BiliSum** | B站/YT/本地 | Electron+FastAPI+SQLite 全栈 | github.com/.../BiliSum |
| **via007/bilibili-rag** | B站 | Paraformer+Qwen+Chroma | github.com/.../bilibili-rag |
| **UniqueYu8988/ZhiYuFox** | B站 | 字幕优先+Groq Whisper 兜底 | github.com/.../ZhiYuFox |
| **JefferyHcool/BiliNote** | B站/YT/抖音 | AI 笔记 + RAG 问答 | github.com/.../BiliNote |
| **lhl/tweetxvault** | X | LanceDB + FTS + 向量归档 | github.com/.../tweetxvault |
| **kiki123124/x2o** | X→Obsidian | Rust 一键 Vault，19+ AI providers | github.com/.../x2o |
| **MaoYo42/twitter-to-obsidian** | X→Obsidian | OpenCLI 复用 + AI 提炼 | github.com/.../twitter-to-obsidian |
| **chubbyskills** | 多平台 | Skill 集合 + knowledge-base-management | github.com/.../chubbyskills |
| **X Markdown Exporter** | X | Chrome 扩展，最快落到 markdown | chromewebstore.google.com/.../alicknocngkldhijfocddaepnfpgjlee |
| **Twillot** | X | AI 书签管理 SaaS | moge.ai/zh/product/twillot |

---

## 四、阅读路径

- **个人开发者（5 分钟读懂）**：直接看 `report.md` 节点 1、2、4、8、10
- **工程师（30 分钟搭起来）**：1→3→4→5→6→8→9→10
- **架构师/决策者（选型 + 风险）**：1→3 表格 + 节点 11 合规 + 同步策略
