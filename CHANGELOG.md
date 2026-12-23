# 变更记录

遵循语义化版本：修 bug → patch，新增能力 → minor，改变契约 → major。

## v1.0.17 — 2026-12-23

影响面：memo-qahelper(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 对齐 MC4 合并后的系列同步与更新检查：识别并入 MC4 的 TXT、停用独立 TXT 入口。
- 更新清单/维护路由；不改变产品答疑业务契约。

## v1.0.15-beta — 2026-12-23

影响面：memo-qahelper(scripts/check_updates.py, scripts/test_check_updates.py, SKILL.md, README.md, scripts/import_guide.py)

### 变更

- 系列同步和新技能发现均跳过已并入 MC4 的 Memo-TXT，旧清单也不会重新推荐安装。
- 对齐 MC4 的网页粘贴稿教程。用法咨询与成卡交付分开，实际制卡、改稿和导入统一交 MC4。

## v1.0.14-beta — 2026-12-23

影响面：memo-qahelper(README.md, SKILL.md, references/satellites.md, references/sources.md)

### 变更

- 将 TXT 容器与导入支持指向 MC4 内置模块，并从 Memo 系列安装清单移除 Memo-TXT 支线。

## v1.0.13 — 2026-12-09

影响面：memo-qahelper(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 对齐系列同步框架：统一 S0 入口、更新检查与维护收尾路由。
- 不改变产品答疑业务契约。

## v1.0.12 — 2026-12-06

影响面：memo-qahelper(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 统一 S0 系列同步入口到 `references/series-sync.md`。
- 新增只读更新检查 `scripts/check_updates.py` 与测试，候选不自动安装。
- 维护收尾接入 `maimemo-publisher` 的本地 Beta 升版与三端同步路由。

## v1.0.11 — 2026-11-04

影响面：memo-qahelper(技能名称、调用示例与系列引用) / memo-ankigo / memo-txt

- 将 Anki 迁移技能标识统一为 `memo-ankigo`，TXT 技能标识统一为 `memo-txt`，更新安装路径与系列引用。
- 本次仅调整命名与文档；Anki 历史迁移包格式保持兼容。

## v1.0.10 — 2026-11-03

影响面：memo-qahelper(SKILL.md, README.md, CHANGELOG.md, references/sources.md, references/satellites.md)

### 变更

- MEMO-QAHELPER: 表格支链统一指向墨兰迪 Memo-Canvas。

## v1.0.9 — 2026-11-03

影响面：memo-qahelper(SKILL.md, CHANGELOG.md, scripts/import_guide.py)

### 修正

- TXT 导入固定教程更新为平台新上限：专业版单卡 5000、非专业版 2000 字符；建议控制在 4500 / 1800 内。
- 保留整份牌组 TXT 导入没有总量限制的说明。

## v1.0.8 — 2026-10-30

影响面：memo-qahelper(README.md, references/satellites.md)

### 变更

- Memo 系列清单加入「卡跳跳 Memo-CardLink」，同步 README 系列表与 satellites。

## v1.0.7 — 2026-10-30

影响面：memo-qahelper(README.md)

### 变更

- README 顶部增加「墨卡大师 · 专业制卡工作流」在线介绍页链接。

## v1.0.6 — 2026-10-26

影响面：memo-qahelper(SKILL.md, scripts/import_guide.py)

### 修复

- TXT 导入教程改为脚本把 GIF 复制到当前工作区并输出相对路径，修复 DSH / WorkBuddy 无法预览技能目录绝对路径的问题。

## v1.0.5 — 2026-10-26

影响面：memo-qahelper(README.md) / skill-publisher(scripts/memo_publish.py, scripts/test_memo_release.py)

### 修复

- README 标题版本改为随 release 自动更新，修复 GitHub 页面标题停留在 v1.0.0 的问题。

## v1.0.4 — 2026-10-26

影响面：memo-qahelper(SKILL.md, references/sources.md)

### 变更

- 允许来源增加本机同级的 Memo 系列技能说明，与论坛同级（非官方）；只读文件，不调用技能、不触发 S0/写入/API。

## v1.0.3 — 2026-10-26

影响面：memo-qahelper(SKILL.md, references/assets/import-flow-36b59d.gif)

### 变更

- 新增「TXT 导入」固定答案：用户问 TXT 导入步骤时直接发内置教程（四步 + GIF），不检索；白名单规则不适用于该固定答案。

## v1.0.2 — 2026-10-24

### 变更

- 新增 MIT `LICENSE`，README 补 License 说明。

## v1.0.1 — 2026-10-23

- README 的「Memo 系列」表与 `references/satellites.md` 改由 `memo-series.json` 生成（`sync-series`）。

## v1.0.0 — 2026-10-22

- 首个版本：墨墨记忆卡使用答疑，三档检索（墨墨百科官方 → 墨记论坛用户反馈 → 邮件兜底），白名单硬红线，不凭记忆作答。
