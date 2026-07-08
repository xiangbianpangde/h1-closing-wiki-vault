# AGENTS.md — Staging Vault 操作规则

## AI 读写边界

### 允许读写（publish-wiki 领地）

- `05-wiki/research/<slug>/*` — research 节点，`status: draft`
- `raw/<slug>/*` — 原始资料只读复制
- `05-wiki/index.md` — 追加（幂等：同 slug 去重更新）
- `05-wiki/log.md` — 追加（幂等）
- `80-logs/ingest-log.md` — 追加（幂等）

### 禁止 AI 写

- `05-wiki/concepts/`、`05-wiki/methods/` — 人工策展，`verified`
- `02-projects/` — 人工维护
- 白名单外任何路径

## 发布规则（publish-wiki）

### frontmatter（严格用原方案 §5.1 字段，不造新字段）

```yaml
---
type: source            # research 节点暂用 source；确认后提炼成 concept/method
status: draft           # --confirm 后变 verified
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: research-tool/<slug>
confidence: medium      # 退化格式用 low
owner: yhn
tags: [research]
links: []
---
```

### 链接转换

- `[N1 标题](N1-xxx.md)` → `[[N1-xxx|N1 标题]]`（wikilink + 别名）
- 仅 `tree/00-主表.md` 的节点索引需转；`N*.md` 内 S3 跨节点引用是纯文本，不转

### 形态处理

| 形态 | 探测条件 | 处理 |
|---|---|---|
| 完整 | `tree/` + `extracted/` 存在 | 全量映射 + entities stub |
| 无-extracted | `tree/` 存在，无 `extracted/` | 跳过 entities，其余照常 |
| 退化 | 无 `tree/`，有 `report.md` | 只发 report + 00-主表（作 index.md），`confidence: low`，不造 N*.md，不校验来源 |

### 四个硬要求

1. **`--dry-run`** 先行，打印清单不落盘
2. **幂等**：同 slug 重复 publish 按 slug 去重更新 index/log；`research/<slug>/` 目录可整体覆盖
3. **只写白名单目录**：写白名单外路径直接报错退出
4. **来源编号校验**：`N*.md` 里的 `来源NN` 要能在 `raw/<slug>/` 找到对应文件（文件名 `NN-` 开头）；对不上记 warning 落 log，不中断发布
