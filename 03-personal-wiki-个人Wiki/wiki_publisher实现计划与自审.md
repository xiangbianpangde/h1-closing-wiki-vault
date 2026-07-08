# publish-wiki 实现计划与自审

生成日期：2026-07-07
status：draft
关系：本文是 `个人Wiki搭建方案-research-tool接入增强.md` §4 的**实现细化**——把发布层从设计落到代码计划。Phase 1-2 是本计划承诺范围；Phase 3-5 另起。

---

## 0. 目标与范围

**目标**：实现 `research publish-wiki` 命令，把 `research-output/<slug>/` 产物发布到 Obsidian vault 的 `05-wiki/research/<slug>/`，含 4 个硬要求。

**本计划承诺**：
- Phase 1：publisher 核心逻辑 + 单元测试
- Phase 2：CLI 集成 + 集成测试 + 文档更新

**另起（不在本计划）**：
- Phase 3：批量发布到 staging（依赖 Phase 1-2）
- Phase 4：真实 vault 并入（依赖调研 xbpd_obsidian 结构）
- Phase 5：自动化 + 秘书助手联动（依赖秘书助手工作流）

---

## 1. 事实核实（已做，2026-07-07）

| 声明 | 核实方式 | 结果 |
|---|---|---|
| CLI 有 11 命令 | `grep @app.command cli.py` | ✅ collect/ingest-pdf/ocr-engines/clean/extract/organize/report/run/status/ui/config |
| 无 publish/export 冲突 | `grep -i publish\|export\|wiki cli.py` | ✅ 干净，可加新命令 |
| infrastructure/ 无 export/ | `ls infrastructure/` | ✅ 有 ingest/llm/search/stages，新建 export/ |
| 完整形态样本存在 | `ls research-output/*/extracted/` | ✅ `diffusion-models-for-time-series-forecasting/`（extracted/+tree/7文件/+raw/18文件） |
| pyyaml 可用 | `grep pyproject.toml` | ✅ pyyaml>=6.0，pydantic>=2.6 |

**测试样本矩阵**（3 种形态各一）：

| 形态 | 样本 slug | tree/ | extracted/ | raw/ |
|---|---|---|---|---|
| complete | `diffusion-models-for-time-series-forecasting` | 7 文件 | ✓ 4 json | 18 文件 |
| no_extracted | `ge-ren-wiki-zhi-shi-ku-da-jian-obsidian-llm-wiki-b-zhan-x-github` | 8 文件 | ✗ | 114 文件 |
| degenerate | `wiki-dao-jian-shi-pin-x-2026-07-06` | ✗ | ✗ | ✗ |

---

## 2. 交付物

```text
research_tool/infrastructure/export/
├ __init__.py
└ wiki_publisher.py          ← 主逻辑
research_tool/presentation/cli.py  ← 加 publish-wiki 命令
research_tool/tests/test_wiki_publisher.py  ← 单元 + 集成测试
README.md / CLAUDE.md              ← 文档更新（新增命令）
```

---

## 3. 技术设计

### 3.1 模块结构（`wiki_publisher.py`）

```python
class Form(Enum): complete / no_extracted / degenerate

def probe_form(slug_dir: Path) -> Form
def convert_links(text: str) -> str          # [N1 x](N1-x.md) → [[N1-x|x]]
def make_frontmatter(slug, form, confirm) -> str
def validate_source_numbers(node_files, raw_dir) -> ValidationResult
def load_manifest(vault) -> dict             # 读 _publish-manifest.json
def update_manifest(vault, slug, entry)      # 幂等更新
def publish(slug, vault, confirm=False, dry_run=False, research_output=None) -> PublishReport
```

### 3.2 发布流程

```text
1. probe_form(research-output/<slug>/)
2. plan_writes → [(src, dst, transform), ...]
3. validate → 来源编号校验 + 白名单校验
4. if dry_run: 打印 plan + validation, return
5. write → research/<slug>/ 文件 + raw/<slug>/ 复制
6. manifest → 更新 _publish-manifest.json（幂等）
7. append → index.md / log.md / ingest-log.md（从 manifest 派生，幂等）
8. report → 摘要 + warnings
```

### 3.3 形态处理

| 形态 | 探测 | 写入 | confidence |
|---|---|---|---|
| complete | `tree/` + `extracted/` | index + N*.md + report + entities stub + raw | medium |
| no_extracted | `tree/`，无 `extracted/` | index + N*.md + report + raw | medium |
| degenerate | 无 `tree/`，有 `report.md` | index(来自00-主表) + report | low |

### 3.4 CLI

```bash
research publish-wiki <slug> --vault <path> [--confirm] [--yes] [--dry-run] [--research-output <path>]
```

- 默认 `--research-output ./research-output/`
- 默认 `status: draft`；`--confirm` 改 `verified`（默认交互确认，`--yes` 跳过）
- `--dry-run` 打印不写

### 3.5 四个硬要求

1. **`--dry-run`**：打印 (src,dst,transform) 清单 + validation 结果，不落盘
2. **幂等**：`_publish-manifest.json` 记录已发布 slug → {slug: {date, status, files, source_count}}；重复 publish 更新该条目；`research/<slug>/` 目录整体覆盖（publisher 领地）；index/log 从 manifest 派生重写（不解析旧 markdown）
3. **白名单**：dst 路径必须匹配 `05-wiki/research/<slug>/**`、`raw/<slug>/**`、`05-wiki/index.md`、`05-wiki/log.md`、`80-logs/ingest-log.md`、`_publish-manifest.json`；越界报错退出
4. **来源编号校验**：扫描 `N*.md` 的 `来源NN`，校验 `raw/<slug>/NN-*.md` 存在；缺失记 warning 落 `ingest-log.md`，不中断

### 3.6 frontmatter（严格用原方案 §5.1 字段）

```yaml
---
type: source
status: draft           # --confirm 后 verified
created: 2026-07-07
updated: 2026-07-07
source: research-tool/<slug>
confidence: medium      # degenerate 用 low
owner: yhn
tags: [research, <auto>]
links: []
---
```

### 3.7 链接转换

- 正则：`\[(N\d [^\]]*)\]\((N\d-[^\)]*)\.md\)` → `[[\2|\1]]`
- 只转 `tree/00-主表.md` 的节点索引；`N*.md` 内 S3 跨节点引用是纯文本，不转
- mermaid 里的 `N1["..."]` 不匹配（无 `[text](url)` 模式），不误伤
- 外部链接 `[x](https://...)` 不匹配（target 非 `N\d-` 开头），不误伤

---

## 4. 测试策略

### 4.1 单元测试

| 函数 | 用例 |
|---|---|
| `probe_form` | 3 种形态各一 + 边缘（空目录、tree/ 存在但无 00-主表、无 report.md） |
| `convert_links` | 标准链接 / 外部链接不转 / mermaid 内不转 / code block 内不转 / 已是 wikilink 不转 |
| `make_frontmatter` | 字段齐全 / confirm 改 status / degenerate 用 low |
| `validate_source_numbers` | 全通过 / 部分缺失 / degenerate 不校验 |
| `load/update_manifest` | 首次创建 / 重复更新 / 手动删除后重建 |

### 4.2 集成测试（真实 research-output 样本）

| 测试 | 样本 | 验证 |
|---|---|---|
| complete 形态 | diffusion-models | 全量发布 + entities stub + 来源校验 |
| no_extracted 形态 | ge-ren-wiki | 跳过 entities，其余照常 |
| degenerate 形态 | wiki-dao-jian | 只发 report + 主表，confidence: low |
| 幂等 | 同 slug 跑两次 | manifest 更新，index/log 不重复 |
| dry-run | 任一样本 | 不落盘，打印正确 |
| 来源缺失 | 改一个 来源NN | warning 落 log，不中断 |
| 白名单越界 | 构造恶意 slug | 报错退出 |

### 4.3 验收（对齐方案 §10）

- [ ] 3 种形态都跑通
- [ ] `--dry-run` 打印清单不落盘
- [ ] 幂等：同 slug 重复 publish，manifest 更新，index/log 不重复
- [ ] 来源校验：缺失记 warning 落 `ingest-log.md`
- [ ] 白名单：越界路径报错退出
- [ ] `pytest -q` 全绿（不破坏现有 411 passed / 5 skipped）

---

## 5. 实施阶段

### Phase 1：Publisher 核心（无 CLI）

- [ ] `infrastructure/export/__init__.py` + `wiki_publisher.py`
- [ ] 实现 3.1 全部函数
- [ ] `tests/test_wiki_publisher.py` 单元测试
- [ ] 用 3 个真实样本手动调用 `publish()` 验证

### Phase 2：CLI 集成

- [ ] `cli.py` 加 `publish-wiki` 命令（参考现有 `report`/`organize` 命令模式）
- [ ] 集成测试（CLI 端到端）
- [ ] 更新 `README.md`（命令列表 + 用法）
- [ ] 更新 `CLAUDE.md`（命令数 11→12，测试数待跑后更新）
- [ ] `pytest -q` 全绿

### Phase 3-5（另起，不承诺）

- Phase 3：批量发布到 staging + 补发 ge-ren-wiki N2-N7
- Phase 4：调研真实 vault `xbpd_obsidian` 结构 → 决定并入方式 → 备份 → 迁移
- Phase 5：AGENTS.md + 秘书助手触发 + cron Lint + DB 组起草

---

## 6. 风险与缓解

| 风险 | 缓解 |
|---|---|
| 真实 vault GAP/Bases 结构未知 | Phase 4 先调研，不急着并入 |
| 来源编号映射不通用（只验了 ge-ren-wiki） | Phase 1 测 diffusion-models，确认 raw 命名一致 |
| 链接转换误伤 mermaid/code block | regex 限定 `N\d` 前缀，不匹配 mermaid 的 `N1["..."]` |
| 幂等解析 index.md 脆弱 | 用 `_publish-manifest.json`（结构化），不解析 markdown |
| `--confirm` 被误用 | 默认交互确认，`--yes` 给脚本/cron |
| 重新发布覆盖旧版丢证据 | v1 接受覆盖（简单）；若需追溯，后续加 `--keep-version`（记为已知限制） |

---

## 7. 自审

### 7.1 事实性声明（已核实 ✅）

见 §1。本次核实避免了上次的"417 测试"错误——11 命令、infrastructure 结构、pyyaml 依赖都 grep/ls 确认过。

### 7.2 未言明假设（需 Phase 1-2 验证）

| 假设 | 风险 | 验证方式 |
|---|---|---|
| raw 文件名恒为 `NN-*.md` | 只验了 ge-ren-wiki，他处可能不同 | Phase 1 测 diffusion-models |
| `tree/00-主表.md` 恒有 `[N\d x](N\d-x.md)` 索引 | wiki-dao-jian 用表格（退化，已处理）；diffusion-models 未知 | Phase 1 测 diffusion-models |
| frontmatter §5.1 字段适配真实 vault | 真实 vault 是 GAP/Bases，字段可能不同 | Phase 4 调研 xbpd_obsidian |
| `convert_links` regex 在 Python re 里 `[^]]` 合法 | 边缘：节点标题含 `]` 会断（罕见） | 单元测试覆盖 |

### 7.3 范围风险

- **5 个 Phase 太大** → 本计划只承诺 Phase 1-2，Phase 3-5 另起。✅ 已在 §0 划定。
- **Phase 5 依赖秘书助手**（独立工作流）→ 解耦：publisher 独立交付，秘书助手接入是 Phase 5 的事。✅ 已解耦。

### 7.4 测试缺口

| 缺口 | 补法 |
|---|---|
| 超大 slug（raw 100+） | ge-ren-wiki(114 raw) 集成测试覆盖 |
| slug 含特殊字符 | ge-ren-wiki 中文节点名已覆盖 |
| `tree/` 存在但 00-主表缺失 | 加单元测试（报错退出） |
| `report.md` 缺失 | 加单元测试（报错退出） |
| entities stub 具体格式 | §3 没给模板 → Phase 1 设计时补一个 `entities/<name>.md` 模板 |

### 7.5 可能错误（自纠）

1. **幂等机制**：初版想用 markdown 标记段 `<!-- managed -->`，但 Obsidian 插件（Dataview）可能重排内容致失效。**改为 `_publish-manifest.json`**（结构化，不依赖 markdown 解析）。✅ 已在 §3.5 修订。
2. **`--confirm` 交互**：初版只有 `--confirm`，在 cron/脚本里会卡住。**改为 `--confirm` 默认交互 + `--yes` 跳过**。✅ 已在 §3.4 修订。
3. **链接 regex**：`[^]]*` 在 Python `re` 里合法（匹配非 `]`），但若节点标题含 `]`（如 `N1 方法[注]`）会提前断。**缓解**：regex 用非贪婪 + 限定 `\.md\)` 结尾，降低误伤；单元测试加 `[注]` 用例。

### 7.6 计划缺失项

| 缺失 | 处理 |
|---|---|
| 版本化（重新发布覆盖旧版） | v1 不做，记为已知限制；后续 `--keep-version` |
| 与 `report` 命令的关系（独立 vs `report --export wiki`） | 选独立（不碰 6 阶段）；记为决策点，用户可改 |
| entities stub 模板 | Phase 1 补 |
| staging vault 的 `.obsidian/` 配置 | 不用管，用户首次打开 Obsidian 自动建 |

---

## 8. 自审后修订清单

1. ✅ 幂等：标记段 → `_publish-manifest.json`（§3.5）
2. ✅ `--confirm`：加交互确认 + `--yes` 跳过（§3.4）
3. ✅ 范围：只承诺 Phase 1-2（§0）
4. ⬜ entities stub 模板：Phase 1 补（§7.4）
5. ⬜ 边缘测试：tree/ 存在但 00-主表缺失 / report.md 缺失（§7.4）
6. ⬜ 链接 regex：加 `[注]` 含 `]` 的单元测试（§7.5.3）

---

## 9. 待用户确认

1. **范围**：本计划只做 Phase 1-2（publisher + CLI + 测试），同意？
2. **幂等机制**：用 `_publish-manifest.json`（结构化文件，放 vault 根），还是接受标记段方案？
3. **`--confirm` 交互**：默认弹确认 + `--yes` 跳过，OK？
4. **与 report 命令关系**：`publish-wiki` 独立，还是挂成 `report --export wiki`？
5. **entities stub**：complete 形态要不要把 `extracted/*.json` 转成 `entities/*.md` 单页？还是只发原始 json？
