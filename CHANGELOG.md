# Changelog

## 1.2.0-template — 2026-12-02／03（已 Merge；Tag `v1.2.0`）

### Tag／Release（2026-12-03）

- annotated Tag **`v1.2.0`**：Tag Object `65439ceea65f7e04d3af849b4836564874465bd2` → peeled Commit `0d854731875fd058874e884b0bc94b7561ef0fcb`。  
- Closeout master CI Run [`47050574954`](https://github.com/poyu88/python-engineering-template/actions/runs/47050574954) **SUCCESS**（`headSha`＝peeled Commit）。  
- GitHub Release：https://github.com/poyu88/python-engineering-template/releases/tag/v1.2.0  
- Upstream Template Evolution Phase 1：**CLOSED**；stock_analysis／trading_report Adoption：**尚未授權**；EB-TR-001 維持 **DEFERRED**。

### Merge 與 master CI（2026-12-03）

- PR [#3](https://github.com/poyu88/python-engineering-template/pull/3) **MERGED**（merge commit；非 squash／rebase／auto-merge）。  
- Merge Commit：`9a2aa8f2a0061558d1c2e63f1aa3790e48e48426`。  
- master push CI Run [`47050204632`](https://github.com/poyu88/python-engineering-template/actions/runs/47050204632) **SUCCESS**（`headSha`＝Merge Commit；ruff／mypy／pytest 皆 SUCCESS）。  
- Accepted Candidate：`e66b23b8c623c9783ea14ca0884bdd1078e54fa1`；Feature CI `46828348144` SUCCESS；Final Acceptance tip：`67581306ff425348aa1bcac9bc5ddad11f0fa36e`（CI `47049865129` SUCCESS）。  
- Closeout 紀錄 PR [#4](https://github.com/poyu88/python-engineering-template/pull/4) Merge＝Tag peeled target `0d85473…`。

### Owner Final Acceptance（2026-12-03）

- Owner 正式接受 Governance Gap Review、Development CR／Owner Review PASS WITH NOTES、Candidate Freeze／PR／CI、Independent CR PASS WITH NOTES、Governance Acceptance Scenarios **12／12**、§7.3 等價矩陣 **8／8**、Independent Quality Gate **26 passed／100% cover**。  
- Notes（DEV-GOV-N1～N3、OR-GOV-N1～N3、ICR-GOV-N1～N3）維持 **ACCEPTED／OPEN／非阻擋**（≠ RESOLVED）。

### 治理內容（ENG-GOV-ISO-LIFECYCLE Phase 1）

- **Temp Lifecycle 方案 B**：`BACKUP_AND_ARTIFACT_POLICY` 新增 §7（例行 Temp 預授權、§7.3 安全條件、清理紀錄、歷史清單授權）；§1–6 交叉引用對齊，消除「一律逐次刪除授權」與例行預授權之衝突。  
- **授權分層／容量誠實／Closeout Cleanup**：吸收 consuming 專案已成熟之共通原則（例行暫存 vs 歷史私人；邏輯大小 ≠ Free Space Delta；Evidence 封存後不無理由保留整套可重建環境）。  
- **Risk-based Isolation**：`DEVELOPMENT_WORKFLOW` §2.10 強化（Final Independent CR＝shallow Clean Clone＋獨立 `.venv`＋可共用 uv Cache；不得為省空間降低 CR／UAT 獨立性）。  
- **文件與 SHA 追溯**：新增 §2.11（Implementation／Reviewed／Candidate／CI／Merge／Closeout SHA；禁自指循環；文件-only tip 可追溯）。  
- **AGENTS.md／檢查表**：指針至 §7／§2.10／§2.11；Closeout 增加 Temp Cleanup 完成／N/A。  
- **不**新增階段性清理、自動清理引擎、固定 Closeout 頻率條文；**不**放寬 Git／Owner 授權或歷史 Temp 權限。  
- **版本**：文件規範 → `1.2.0-template`；正式 annotated Tag **`v1.2.0`**（peeled `0d85473…`）。  
- **Adoption**：consuming projects 各自授權採用；建議 stock_analysis 優先、trading_report 延後；EB-TR-001／ENG-GOV 共用上游成果但各自保留 Adoption 驗收義務。  
- Baseline：`9bb9cb2a8bb4689533c4b1a3cbf517f2af1fb704`（`v1.1.0`）。

## 1.1.0-template — 2026-11-27／28（已 Merge；Tag `v1.1.0`）

### 合併與 CI 結案（Stage C.6）

- PR [#1](https://github.com/poyu88/python-engineering-template/pull/1) 已 MERGED；Merge Commit `a86ba5d369b00fcb800a824e0975572864ee7e65`。
- 治理 Commit（PR head）`d71f302d17b2fae344084e8e859eb7422f4d5690`：PR CI run `46028699714` SUCCESS。
- master push CI run `46030784881` SUCCESS（驗證 Merge Commit `a86ba5d…`；**不得**套用至尚未建立的新 Commit）。
- VP-001 Remote CI → **PASS**；VP-002-D／VP-003 仍 **PENDING**。
- 文件規範版本維持 `1.1.0-template`；預定未來 Git Tag 為 **`v1.1.0`**（待 Owner 授權；指向結案合併後且該 SHA CI 通過之 Commit）。**尚未**打 Tag／正式發布。

### 治理內容（原候選說明，保留）

- 工程驗收狀態統一為四態：`PASS`｜`FAIL`｜`PENDING`｜`N/A`（見 `docs/AGENT_INTEGRITY.md`）。
- 新增 `docs/VERIFICATION_PENDING.md`：持久化待驗證事項與重驗條件。
- `DEVELOPMENT_WORKFLOW`：風險導向 Isolated Verification；權威表納入待驗證文件。
- Evidence Manifest：`checks[].status` 改四態說明；`overall` **DEPRECATED**（欄位保留；外部相容 VP-002-D 仍 PENDING）。
- 區分工具採用 `NOT_ADOPTED` 與驗收 `N/A`；禁止新建 Overall PASS 聚合器。
- 對齊 `AGENTS.md`、README、`.cursor/rules/dev-workflow-rule.mdc`、UAT 範本、KNOWN_LIMITATIONS 對照說明。
- **不**變更 CI／Lockfile／hooks 程式／品質門檻；Tag 仍待 Owner 授權。

## 1.0.0-template — 2026-11-27（Backup Consolidation）

- 新增 [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md)；`AGENTS.md`／Workflow 精簡引用。
- 統一永久備份根與暫存根（本機路徑僅私人 INDEX）；禁止自建其他永久備份根。

## 1.0.0-template — 2026-11-27（Release Hygiene）

- Phase 3.1 Independent Re-review：**PASS WITH NOTES**（原 Phase 3 **FAIL** 未覆寫）。
- 發布衛生：移除正式母版私人絕對路徑與歷史執行 Log；證據改 Evidence ID／私人稽核歸檔。
- ENG-006 Future Acceptance 文案收斂；Hooks 維持 L3（Cursor runtime NOT_RUN）。
- README 新增「新專案初始化」：不得繼承母版 PASS 作自身驗收。

## 1.0.0-template — 2026-11-27（Scope Reduction）

- Phase 3 Independent CR：**FAIL**（報告保留，不改寫）。
- Owner Scope Reduction：移出自訂 Quality Gate／gate_models／專用測試至 private backup。
- 正式驗收改為成熟工具逐項執行；新增 `ENGINEERING_BACKLOG.md`、`KNOWN_LIMITATIONS.md`。
- F-06：澄清說明性 fixed-True 測試 ≠ mutation framework。
- F-09：hooks.json 使用 `uv run --locked`（CLI 契約證據歸私人稽核）。
- 不放寬 Ruff／Mypy／pytest／cov／權限／Commit 規則。

## 1.0.0-template — 2026-11-27（Phase 2 初建，歷史）

- 自 trading_report（SHA `0c0a65d2adc0362ccccf54cf7050750b702d3607`）提取工程治理制度。
- 曾引入自訂 quality_gate（後經 CR FAIL 移出發布範圍）。
