# Standards Version

| 欄位 | 值 |
|---|---|
| Template name | Python Engineering Governance Template |
| Version（文件規範） | `1.2.0-template`（文件內版本字串；**不**因日後打 Tag 而改此欄） |
| Positioning | **v1.2 Engineering Standards Template** — 四態驗收／待驗證登記／風險導向隔離／Temp Lifecycle 方案 B／文件與 SHA 追溯／Temp 任務目錄與產物命名（§3）／工作區辨識與存取確認（Backup §1.1；Workflow §2.9.2；自 PR #19 合併後生效） |
| Prior Version | `1.1.0-template`（tag `v1.1.0` → `9bb9cb2a8bb4689533c4b1a3cbf517f2af1fb704`） |
| Baseline（本輪演進起點） | `9bb9cb2a8bb4689533c4b1a3cbf517f2af1fb704` |
| Accepted Product／Governance Candidate | `e66b23b8c623c9783ea14ca0884bdd1078e54fa1`（PR [#3](https://github.com/poyu88/python-engineering-template/pull/3)；Feature CI `46828348144` SUCCESS） |
| Owner Final Acceptance | **2026-12-03 正式接受**（Independent CR PASS WITH NOTES；Governance Scenarios 12／12；§7.3 矩陣 8／8；Notes 維持 ACCEPTED／OPEN） |
| Merge status（1.2） | **MERGED**；Merge Commit `9a2aa8f2a0061558d1c2e63f1aa3790e48e48426`；master CI Run `47050204632` SUCCESS（`headSha`＝Merge） |
| Closeout／Release target（1.2） | `0d854731875fd058874e884b0bc94b7561ef0fcb`（PR [#4](https://github.com/poyu88/python-engineering-template/pull/4) Merge；master CI `47050574954` SUCCESS） |
| Tag／Release（1.2） | annotated Tag **`v1.2.0`**（Tag Object `65439ceea65f7e04d3af849b4836564874465bd2` → peeled `0d854731875fd058874e884b0bc94b7561ef0fcb`）；Release：https://github.com/poyu88/python-engineering-template/releases/tag/v1.2.0 |
| 已驗收治理基準（PR #19 Merge；≠ Release Target） | `c72db8bb8482a27b96002459dae2ad349b4bb47e`（含 #7～#19；**不是**新版 Tag／Release） |
| 已驗收基準之 master CI | Run [`49526097731`](https://github.com/poyu88/python-engineering-template/actions/runs/49526097731) SUCCESS |
| 後續純文件維護 | 本檔／README 之治理基準**固定指向**上列 PR #19 Merge SHA；**不**因後續 Closeout／文件同步 Commit 或 Merge 強制回寫自身 SHA；即時 HEAD／本文件 Commit 另由 GitHub 追溯 |
| Post-`v1.2.0` 治理／CI 追溯 | PR #7～#18 見 `CHANGELOG.md`；PR #19 Workspace Governance Merge `c72db8b…`／Candidate `64b882b…`／PR CI `49511805141`／master CI `49526097731` |
| Owner Final Closeout（封存／清理；依 Acceptance 報告） | 歷史 B01～B12 見既有；VP-006 Owner Archive：**PASS**（歷史缺件已接受）；PR #19 永久封存／BACKUP_INDEX **PENDING**（待 billh）；不放寬 §7.3 |
| Still PENDING | VP-002-D（暫停追加）；VP-003（Runtime allow／deny 已有證據；Runtime fail-open 仍缺／可選方案 C）；PR #19 永久封存（billh）；B10 殘留 `.pytest_cache`；B12（待另授） |
| CLOSED（本輪） | NOTE-ICR-02（PR #14／#15）；PR #17 工程任務 CLOSED；**VP-006＝PASS**（Owner 裁定）；PR #19 工程主線 CLOSED（Merge＋master CI；≠ 新 Tag；≠ PR #19 永久封存完成） |
| Historical | 1.1 合併／CI／CR 證據見 CHANGELOG；原 Phase 3 Independent CR = **FAIL**（保留，不覆寫） |
| Source repository（初始提取） | `https://github.com/poyu88/trading_report` |
| Source commit SHA（初始提取） | `0c0a65d2adc0362ccccf54cf7050750b702d3607` |
| Python baseline | **3.11** |
| Prior release | `1.1.0-template`（tag `v1.1.0`）；更早 `1.0.0-template`（tag `v1.0.0`） |

## 1.2 相容性與 Adoption（摘要）

- **相容增補**：Temp Lifecycle 方案 B、§2.10 隔離矩陣強化、§2.11 文件／SHA 追溯、Closeout Temp Cleanup 檢查項；其後 PR #7～#18 見 CHANGELOG；PR #17 執行身分／風險導向治理精煉；PR #19 工作區辨識／存取確認（Backup §1.1）（文件規範字串仍 `1.2.0-template`；**不是**新版 Tag／Release）。
- **不削弱**：工程四態、Independent CR 角色分離、Owner Git 授權、DB／高風險邊界、成熟工具門檻、Backup Policy §7.3 八條件、Evidence ID／TMP ID／INDEX 責任、P8／P8a。
- **Consuming projects**：須各自授權 Adoption（更新 Adopted SHA／Tag／交叉引用）；**不得**因本母版演進自動宣告已採用。
  - 建議順序（Owner 裁示）：Template → **stock_analysis 優先** → trading_report 於適當任務交界／Closeout 後另授。
- 已 pin `1.1.0-template` 之專案可維持 pin，直至完成 Adoption；Local Amendment／Local Extension 於 Adoption 時對照收斂，避免雙權威。

見 [`CHANGELOG.md`](CHANGELOG.md)、[`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md)、[`docs/ENGINEERING_BACKLOG.md`](docs/ENGINEERING_BACKLOG.md)、[`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md)。
