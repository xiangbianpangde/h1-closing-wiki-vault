# Wiki 索引

## Dataview 动态视图

```dataview
TABLE status, created, confidence AS "可信度", file.size AS "大小"
FROM "05-wiki/research"
SORT created DESC
```

## research 手动索引

<!-- publish-wiki 按 slug 幂等追加/更新。格式：- [[research/<slug>/index|<topic>]] — date, N 节点, status -->

- [[research/ge-ren-wiki/index|个人 wiki 知识库搭建（Obsidian + LLM Wiki）]] — 2026-07-07, 7 节点, status: draft, 形态: 无extracted
- [[research/wiki-dao-jian/index|Wiki 搭建深度调研（视频 + X）]] — 2026-07-07, 退化形态(无tree), status: draft, confidence: low
