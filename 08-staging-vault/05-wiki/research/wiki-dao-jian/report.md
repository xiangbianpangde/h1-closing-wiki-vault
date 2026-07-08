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

# Wiki 搭建深度调研：聚焦视频（YouTube/Bilibili）+ X

> **生成**：2026-07-06 ｜ **信源**：14 条 GitHub 项目实战 + Karpathy LLM Wiki + Chrome 扩展商店 + 飞书 ai-wiki
> **核心命题**：让视频与 X 推文这种"被锁住的内容"进入可检索、可复利的个人/团队 Wiki

---

## 1. Wiki 形态全景 — 4 种范式

| 范式 | 模型 | 代表 | 适合 |
|------|------|------|------|
| **传统笔记** | 人写、人维护 | Obsidian+Manual、Notion | 个人随笔 |
| **LLM Wiki**（Karpathy） | **LLM 持续编译**，人喂料 | luotwo/llm-wiki | 个人 + 技术积累 |
| **AI Wiki 协作** | LLM 写、LLM 找、LLM 维护 | @uilcire/ai-wiki（飞书） | **团队 Wiki** |
| **RAG 向量库** | 每次查询重新检索 | BiliSum / YouTube RAG | 高频问答 |

`★ Insight ─────────────────────────────────────`
**核心切换**：从"存文件"到"编译知识网络"——LLM Wiki **预先**把资料**结构化**为 Wiki，需要时直接读 Wiki（不重检索），是"前编译 (AOT)" vs "即时编译 (JIT)"。
`─────────────────────────────────────────────────`

---

## 2. LLM Wiki 三层架构（Karpathy 范式）

来源：luotwo/llm-wiki [1] + karpathy gist

```
my-wiki/
├── .obsidian/                 # vault 配置
├── AGENTS.md                  ← Schema（最关键，跨工具通用）
├── README.md
├── raw/                       ← 原始资料层（只读）
│   ├── articles/2026/06/
│   ├── images/
│   └── attachments/
└── wiki/                      ← 知识库层（LLM 全权维护）
    ├── index.md               ← Dataview 动态索引
    ├── log.md                 ← 操作日志（仅追加）
    ├── sources/               ← 来源摘要
    ├── entities/              ← 实体页（人/公司/产品/工具）
    ├── concepts/              ← 概念页
    └── comparisons/           ← 对比页
```

**三大操作**：Ingest → Query（可能回写 Wiki）→ Lint（健康检查）

**搭建极简流程**：
1. Obsidian 建空 vault
2. Karpathy gist 丢给 Claude Code，命令 "按它定义初始化整个 wiki"
3. LLM 自动建目录、AGENTS.md、index.md、log.md
4. 装 Dataview 插件渲染动态表格
5. 装 Web Clipper 浏览器扩展用于剪藏网页

---

## 3. 4 工具对比

来源：jzhix 实测文 [2]

| 工具 | 数据主权 | 双向链接 | 插件生态 | 同步 | 价格 | 推荐 |
|------|---------|----------|---------|------|------|------|
| **Obsidian** | ⭐⭐⭐⭐⭐ 本地 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ 800+ | 自配 | 免费 | ⭐⭐⭐⭐⭐ |
| Logseq | ⭐⭐⭐⭐⭐ 本地 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 自配 | 免费 | ⭐⭐⭐⭐ |
| Notion | ⭐⭐ 云端 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 免费/$8 | ⭐⭐⭐⭐ |
| Heptabase | ⭐⭐ 云端 | ⭐⭐⭐⭐ | ⭐⭐ | 自动 | $12 | ⭐⭐⭐ |
| Roam | ⭐⭐ 云端 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | 自动 | $15 | ⭐⭐⭐⭐ |

**结论**：个人 LLM Wiki → **Obsidian**；团队 Wiki → **飞书 ai-wiki**。

---

## 4. 视频采集（YouTube + Bilibili）

### YouTube

| 项目 | 链路 | 特点 |
|------|------|------|
| **justinduplain/youtube-transcript-rag** [3] | FastAPI+LlamaIndex+Chroma | 生产级：parent-child 切片 + 时间戳引用 + React UI |
| **effortless-guy/youtube-rag-scraper** [4] | CLI（yt-dlp+FAISS） | 一键建库，500 视频 ~23 分钟 |
| **spinov001-art/youtube-rag-knowledge-base** [5] | Innertube API（无 key） | 免费、纯本地、Q&A + 时间戳回链 |

**工程点**：
- YouTube 阻云厂商 IP；EC2 部署必须配 Webshare **rotating residential proxy**
- metadata 不进 embedding；纯转写文本进向量空间

### Bilibili

| 项目 | ASR 链路 | 特点 |
|------|---------|------|
| **yangmain/BiliSum** [6] | 优先字幕 + 兜底 Whisper | Electron+FastAPI+SQLite 全栈，含思维导图 |
| **via007/bilibili-rag** [7] | 阿里云 Paraformer-v2 | **40 秒转写 45 分钟视频**（比本地 Whisper 快 20 倍） |
| **UniqueYu8988/ZhiYuFox** [8] | 优先 B 站字幕 + Groq Whisper | Windows 桌面，手动 SESSDATA 应对风控 |
| **JefferyHcool/BiliNote** [9] | 字幕 + Whisper + Function Calling RAG | 多 P、抖音、快手都支持 |

### chubbyskills 跨平台 skill [10]

```
bilibili/youtube/douyin/tiktok/weibo/zhihu-transcribe
+ knowledge-base-management  ← 跨平台统一入库
+ learning-notes-automation  ← 转录 → 知识卡片 → 图谱
```

---

## 5. 视频转写（ASR）5 大方案对比

| 方案 | 速度 | 成本 | 中文准确率 | 反爬风险 |
|------|------|------|-----------|----------|
| **B 站/YT 原字幕** | ⚡ 即时 | 免费 | ⭐⭐⭐⭐⭐ | 0 |
| **Groq Whisper** | ⚡⚡ | 免费额度大 | ⭐⭐⭐⭐ | 0 |
| **阿里云 Paraformer-v2** | ⚡⚡⚡ | ¥0.02/分 | ⭐⭐⭐⭐⭐ 专名强 | 0 |
| **SiliconFlow ASR** | ⚡⚡ | 国产便宜 | ⭐⭐⭐⭐ | 0 |
| **本地 Faster-Whisper** | 🐢 | 免费但要 GPU | ⭐⭐⭐ | 0 |

**最佳实践**：双轨制——优先取字幕（0 成本），字幕失败兜底 Groq Whisper 或 Paraformer。

---

## 6. 视频 RAG 索引

### 索引结构最佳实践 [3]

```
视频 → 字幕 → parent-child 切片
              ├─ parent: 1024 tokens（喂 LLM 的上下文）
              └─ child:  256 tokens（参与 embedding 检索）
```

### 向量库选择

| 库 | 场景 |
|----|------|
| **ChromaDB** | 单机/原型，最常用 |
| **FAISS** | 纯本地、CPU/GPU 都能跑 |
| **LanceDB** | 嵌入式 + 内置 FTS（适合 X 时序数据） |
| **Pinecone** | 分布式生产 |
| **Milvus** | 大规模企业 |

### 检索基线

```
BM25（关键词）+ Vector（语义）→ Reciprocal Rank Fusion → top-K → LLM 生成 + 时间戳引用
```

---

## 7. 视频 → 知识卡片（BiliSum 范式）[6]

```
B 站/YT/本地视频 → 探测 → 字幕或 ASR → 结构化摘要（核心论点 + 案例 + 结论）
                → 拆章节 + 提要点 + 关键句高亮
                → 知识卡片（核心概览 + 关键要点 + 章节时间轴，三栏布局）
                → 跨视频 AI 检索、标签可视化
                → 导出 Markdown / Obsidian
```

**核心价值**：把"看完视频"变成"看完文字稿快 3 倍，再看视频片段"。

---

## 8. X 数据采集 — 4 条路径

| 路径 | 工具 | 适合 |
|------|------|------|
| **官方 Archive 导出** | Settings → Account → Download | 一次性、最全（含 deleted tweets） |
| **opencli 复用浏览器** | opencli bookmarks / likes / tweets | 日常、复用登录态、自动刷 Cookie |
| **Twitter GraphQL API** | tweethoarder / tweetxvault / 自写 | 实时大规模抓取 |
| **chrome 扩展** | X Markdown Exporter [17] | 单条/线程导出（最快上手） |

**工程点**：
- X 前端 JS bundle 频繁变 → `tweetxvault` 自动 scrape 找最新 query ID
- Rate limit 严：exponential backoff + 自动 5min 冷却
- Cookie 来源：opencli 自动读 Chrome / Firefox cookie DB

---

## 9. X → Obsidian 自动化（3 个主流项目）

| 项目 | 路径 | 关键差异 |
|------|------|----------|
| **kiki123124/x2o** [11] | Browser Cookie → CLI/Rust → Obsidian | 19+ AI providers（含 Ollama / host 模式让 Claude Code 代分类） |
| **MaoYo42/twitter-to-obsidian** [12] | OpenCLI 拉书签 → Jina 抓全文 → AI 提炼 → 自动删书签 | **全自动闭环** + GraphQL 静默清理 |
| **lhl/tweetxvault** [13] | 全量归档到 LanceDB | "全历史"而非"只收藏夹"，cron + 断点续传 |

**选择**：
- 一键 Vault / 不配 API → x2o (`--provider host`)
- 全自动闭环、每天自动整理 → twitter-to-obsidian
- X 完整时序档案 → tweetxvault

---

## 10. LLM 编译器 — Ingest / Query / Lint

### Ingest（摄取）

用户动作：「请导入 raw/文章.md 到知识库」

LLM 自动行为（一篇 2-3k 字文章触动 5-8 文件）：
1. 与你讨论关键要点
2. 创建 `wiki/source-xxx.md` 摘要页
3. 创建/更新 1-3 个实体页 + 概念页
4. 添加 `[[双向链接]]`
5. 更新 `wiki/index.md`
6. 追加 `wiki/log.md`
7. **标注与已有内容的矛盾或补充**

### Query（查询）

```
1. 读 wiki/index.md → 定位相关页
2. 沿 [[链接]] 跳转 → 必要时回 raw 原始文件
3. 综合回答 + 标注来源页
4. 关键：新产生的"洞察"回写为新 Wiki 页
5. 追加 log.md
```

### Lint（健康检查）

- 死链检测（wikilinks 断了）
- 标签未对齐
- 引用过期（created/up-to-date 时间戳）
- 跨页面矛盾标注

---

## 11. 同步到飞书 / Notion（团队 Wiki 场景）

### 飞书 ai-wiki [14]

```
npm install -g @uilcire/ai-wiki
ai-wiki setup              # 自动安装 lark-cli + 登录飞书

ai-wiki find "RAG"         # 模糊搜
ai-wiki list                # 列页面
ai-wiki fetch "标题"        # 读全文
ai-wiki search "关键词"     # 飞书 API 搜索
ai-wiki create --category 主题 --title "标题"  # 创建页面（重名自动拒绝）
ai-wiki update "标题"       # 更新（原始资料不可变）
```

**亮点**：
- **自动互斥锁**：多人 Agent 同时编辑自动排队
- **`原始资料/*` 不可变**：事实层归 LLM 写
- **前端在飞书，后端由 Agent**：人在飞书 UI 浏览评论，Agent 后台读写

### 跨平台知识回流

| 起点 | 终点 | 工具 |
|------|------|------|
| 视频 / X / 网页 | Obsidian 本地 | x2o / BiliSum / Web Clipper |
| Obsidian 本地 | 飞书团队 Wiki | ai-wiki sync |
| 飞书 Wiki | 多个 LLM Agent | ai-wiki CLI / lark-cli |

---

## 12. 关键决策清单

| 如果你…… | 推荐 |
|---------|------|
| 个人技术积累 | Obsidian + llm-wiki + AGENTS.md + Claude Code |
| 个人常看 B 站 / YouTube | Obsidian + BiliSum（导出 Obsidian 格式）+ Dataview |
| 个人 X 控 | x2o + Ollama（host 模式零 API） |
| 团队 Wiki（全员协作） | 飞书 + ai-wiki CLI |
| 团队 + 强视频内容 | 飞书 Aily + 自定义 Connector + ai-wiki |
| 个人独立开发、不想引依赖 | `yt-dlp + faster-whisper + FAISS` 三件套 |

---

## 参考文献

- [1] luotwo/llm-wiki：https://github.com/luotwo/llm-wiki
- [2] 个人知识库系统搭建（jzhix，2026-03）：https://www.jzhix.com/article/2026-03-12-personal-knowledge-base-system.md
- [3] justinduplain/youtube-transcript-rag：https://github.com/justinduplain/youtube-transcript-rag
- [4] effortless-guy/youtube-rag-scraper：https://github.com/effortless-guy/youtube-rag-scraper
- [5] spinov001-art/youtube-rag-knowledge-base：https://github.com/spinov001-art/youtube-rag-knowledge-base
- [6] yangmain/BiliSum：https://github.com/yangmain/BiliSum
- [7] via007/bilibili-rag + 阿里云 DashScope：https://developer.aliyun.com/article/1711487
- [8] UniqueYu8988/ZhiYuFox：https://github.com/UniqueYu8988/ZhiYuFox
- [9] JefferyHcool/BiliNote：https://github.com/JefferyHcool/BiliNote
- [10] aprcapricornus-ops/chubbyskills：https://github.com/aprcapricornus-ops/chubbyskills
- [11] kiki123124/x2o：https://github.com/kiki123124/x2o
- [12] MaoYo42/twitter-to-obsidian：https://github.com/MaoYo42/twitter-to-obsidian
- [13] lhl/tweetxvault：https://github.com/lhl/tweetxvault/
- [14] @uilcire/ai-wiki：https://registry.npmjs.org/@uilcire/ai-wiki
- [15] karpathy LLM Wiki gist：https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- [16] B 站 AI 视频教程合集：https://www.bilibili.com/video/BV1evDjBcE1Z/
- [17] X Markdown Exporter Chrome 扩展：https://chromewebstore.google.com/detail/x-markdown-exporter/alicknocngkldhijfocddaepnfpgjlee
- [18] Twillot（AI 书签管理 SaaS）：https://moge.ai/zh/product/twillot
