# Wiki Staging Vault

本 vault 是 research-tool → Obsidian Wiki 接入的**试跑 staging 区**。不直接写进真实 vault（`xbpd_obsidian`，GAP/Bases 体系）；跑通后再决定并入方式。

## 用途

- 验证 `publish-wiki` 发布层：frontmatter、wikilink 转换、index/log 追加、幂等、来源编号校验
- 承载 research-tool 产物的 draft 版本（`status: draft`，待人工审阅提炼）

## 结构

```text
08-staging-vault/
├ 05-wiki/
│  ├ index.md                 ← Dataview 动态索引 + 手动 research 索引
│  ├ log.md                   ← 知识变更日志（幂等追加）
│  └ research/<slug>/         ← research-tool 产物（draft）
│     ├ index.md              ← 来自 tree/00-主表.md
│     ├ N1-x.md ... N7-x.md   ← 来自 tree/N*.md（S1-S4 保留）
│     └ report.md
├ raw/<slug>/                 ← 原始资料只读复制（publisher 阶段复制全量；手动试跑暂缓）
├ 80-logs/ingest-log.md       ← 发布流水（幂等）
├ 09-templates/research-node.md
└ AGENTS.md                   ← Schema 规则 + AI 读写边界
```

## 关系

- 源产物在 `C:\Users\yhn\Desktop\research-tool\research-output\<slug>\`（**不移动**，research-tool 依赖原路径）
- 发布规则见 `../03-personal-wiki-个人Wiki/个人Wiki搭建方案-research-tool接入增强.md`
- 资料索引见 `../03-personal-wiki-个人Wiki/资料索引.md`

## 当前内容（2026-07-07 手动试跑）

| slug | 形态 | 已发布 | 来源 |
|---|---|---|---|
| `ge-ren-wiki` | 无-extracted | index.md（链接已转 wikilink）+ N1 | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github` |
| `wiki-dao-jian` | 退化 | index.md + report.md | `wiki-dao-jian-shi-pin-x-2026-07-06` |

**待办**：ge-ren-wiki 的 N2-N7 同 N1 模式，待 `wiki_publisher.py` 批量发布；raw/ 全量复制待 publisher 阶段。
