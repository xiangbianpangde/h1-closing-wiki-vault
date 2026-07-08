# Ingest 流水日志

<!-- publish-wiki 按 slug 幂等追加/更新。记录每次发布详情 + 来源校验结果。 -->

## 2026-07-07 手动试跑

### ge-ren-wiki
- slug: ge-ren-wiki
- 形态: 无extracted（raw/clean/tree/report，无 extracted/）
- 来源数: 115（raw/ 文件数）
- 节点: 7（N1-N7）
- status: draft
- raw 复制: 暂缓（publisher 阶段复制全量 115 文件）
- 已发布文件: index.md（链接转 wikilink）+ N1-个人知识管理（PKM）基础理念与经典方法.md
- 未发布: N2-N7（同 N1 模式，待 publisher 批量）
- 来源校验: N1 抽样——来源07/110/111/112/91/92/96 等，需校验 raw/ 有对应 07-/110-/111-/112- 文件（见下方校验结果）

### wiki-dao-jian
- slug: wiki-dao-jian
- 形态: 退化（仅 00-主表.md + report.md + poc-7day-playbook.md，无 tree/raw/extracted）
- 来源数: 18（report.md 参考文献数）
- 节点: 0（退化，无 N*.md）
- status: draft
- confidence: low（手动拼装，无原始来源链）
- raw 复制: N/A（无 raw/）
- 已发布文件: index.md（来自 00-主表.md）+ report.md
- 来源校验: N/A（退化形态不校验）
