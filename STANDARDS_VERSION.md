# Standards Version

| 欄位 | 值 |
|---|---|
| Template name | Python Engineering Governance Template |
| Version（文件規範） | `1.2.0-template`（文件內版本字串；**不**因日後打 Tag 而改此欄） |
| Positioning | **v1.2 Engineering Standards Template** — 四態驗收／待驗證登記／風險導向隔離／Temp Lifecycle 方案 B／文件與 SHA 追溯 |
| Prior Version | `1.1.0-template`（tag `v1.1.0` → `9bb9cb2a8bb4689533c4b1a3cbf517f2af1fb704`） |
| Baseline（本輪演進起點） | `9bb9cb2a8bb4689533c4b1a3cbf517f2af1fb704` |
| Accepted Product／Governance Candidate | `e66b23b8c623c9783ea14ca0884bdd1078e54fa1`（PR [#3](https://github.com/poyu88/python-engineering-template/pull/3)；Feature CI `46828348144` SUCCESS） |
| Owner Final Acceptance | **2026-12-03 正式接受**（Independent CR PASS WITH NOTES；Governance Scenarios 12／12；§7.3 矩陣 8／8；Notes 維持 ACCEPTED／OPEN） |
| Merge status（1.2） | **MERGED**；Merge Commit `9a2aa8f2a0061558d1c2e63f1aa3790e48e48426`；master CI Run `47050204632` SUCCESS（`headSha`＝Merge） |
| Closeout／Release target（1.2） | `0d854731875fd058874e884b0bc94b7561ef0fcb`（PR [#4](https://github.com/poyu88/python-engineering-template/pull/4) Merge；master CI `47050574954` SUCCESS） |
| Tag／Release（1.2） | annotated Tag **`v1.2.0`**（Tag Object `65439ceea65f7e04d3af849b4836564874465bd2` → peeled `0d854731875fd058874e884b0bc94b7561ef0fcb`）；Release：https://github.com/poyu88/python-engineering-template/releases/tag/v1.2.0 |
| master tip（已驗收；≠ Release Target；≠ 本 Closeout 自身 SHA） | `d890eba38a7ffc32eda87efa737888ac7d9dabf9`（PR #10 Merge；含 #7／#8／#9／#10；**不是**新版 Tag／Release） |
| Post-`v1.2.0` 治理／CI 追溯 | PR #7 Merge `4e54013…`／CI `49236745788`；PR #8 Merge `56ba267…`／CI `49240334586`；PR #9 Closeout Merge `995413c…`／CI `49241540642`；PR #10 CI pin Merge `d890eba…`／PR CI `49274851432`／master CI `49278616258`；細節見 `CHANGELOG.md` |
| Still PENDING | VP-002-D；VP-003（皆暫停追加）；PR #7～#10 永久封存／BACKUP_INDEX／Temp 清理（Owner Archive Agent）；NOTE-ICR-02 Node.js 20 deprecation（另案） |
| Historical | 1.1 合併／CI／CR 證據見 CHANGELOG；原 Phase 3 Independent CR = **FAIL**（保留，不覆寫） |
| Source repository（初始提取） | `https://github.com/poyu88/trading_report` |
| Source commit SHA（初始提取） | `0c0a65d2adc0362ccccf54cf7050750b702d3607` |
| Python baseline | **3.11** |
| Prior release | `1.1.0-template`（tag `v1.1.0`）；更早 `1.0.0-template`（tag `v1.0.0`） |

## 1.2 相容性與 Adoption（摘要）

- **相容增補**：Temp Lifecycle 方案 B、§2.10 隔離矩陣強化、§2.11 文件／SHA 追溯、Closeout Temp Cleanup 檢查項；其後 PR #7 資安政策、PR #8 四角色／證據封存清理分界、PR #9 Closeout 追溯、PR #10 CI Actions SHA pin（文件規範字串仍 `1.2.0-template`）。
- **不削弱**：工程四態、Independent CR 角色分離、Owner Git 授權、DB／高風險邊界、成熟工具門檻、Backup Policy §7.3 八條件。
- **Consuming projects**：須各自授權 Adoption（更新 Adopted SHA／Tag／交叉引用）；**不得**因本母版演進自動宣告已採用。
  - 建議順序（Owner 裁示）：Template → **stock_analysis 優先** → trading_report 於適當任務交界／Closeout 後另授。
- 已 pin `1.1.0-template` 之專案可維持 pin，直至完成 Adoption；Local Amendment／Local Extension 於 Adoption 時對照收斂，避免雙權威。

見 [`CHANGELOG.md`](CHANGELOG.md)、[`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md)、[`docs/ENGINEERING_BACKLOG.md`](docs/ENGINEERING_BACKLOG.md)、[`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md)。
