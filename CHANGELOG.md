# Changelog

## 治理文件演進（1.2.0-template 正式 Tag 之後；**非**新版 Release）

> 文件規範字串仍為 `1.2.0-template`；正式 annotated Tag **`v1.2.0`**（peeled `0d85473…`）維持發布基準。下列為 master 後續治理文件合併追溯，**不得**冒充已打新 Tag／Release。

### PR #19 — Workspace Governance WS-01～WS-08（2026-12-15；**已** Merge）

- PR [#19](https://github.com/poyu88/python-engineering-template/pull/19) **MERGED**（`mergedAt` 2026-12-15T11:08:38Z）。
- Base：`df648aebe7f1390b3059a3f9ad45fcb55bb2d9ea`；Reviewed Candidate：`64b882b06d32df88923d734d18b1581389425dcc`。
- 內容：Backup Policy **§1.1**（工作區辨識／用途分界／存取確認）；Workflow **§2.9.2**；Integrity §2.5 存取分層補強；AGENTS／README／dev-workflow-rule 指針。
- PR CI Run [`49511805141`](https://github.com/poyu88/python-engineering-template/actions/runs/49511805141) SUCCESS（`headSha`＝Reviewed）。
- Independent CR：**PASS WITH NOTES**；Owner Final Acceptance：**ACCEPTED**；F-ICR-19-01～03：**ACCEPTED**（非阻擋）；WS-01～WS-08：**PASS**；阻擋項：無。
- Merge Commit：`c72db8bb8482a27b96002459dae2ad349b4bb47e`（parents：`df648ae…`＋`64b882b…`）。
- master CI Run [`49526097731`](https://github.com/poyu88/python-engineering-template/actions/runs/49526097731) SUCCESS（`headSha`＝Merge）。
- VP-006：**PASS**（Owner 正式裁定；接受歷史缺件限制；**≠** Full Restore；不放寬 §7.3／未來證據要求）。
- PR #19 永久封存／BACKUP_INDEX：**PENDING**（待 billh）；正式 Tag／Release：仍 **`v1.2.0`**。

### PR #17 — Governance Refinement P0／P1（2026-12-15；**已** Merge）

- PR [#17](https://github.com/poyu88/python-engineering-template/pull/17) **MERGED**（`mergedAt` 2026-12-15T08:11:36Z）。
- Base：`8d69dfaaa9cb22542f019293714e2997134ddea8`（PR #16 Merge）。
- Governance Candidate：`84ef3ca2c41cc21c0da247ed544cc0c75502efb4`；Candidate／PR CI Run [`49493502452`](https://github.com/poyu88/python-engineering-template/actions/runs/49493502452) SUCCESS（`headSha`＝Candidate）。
- Reviewed Head：`8b0780a49ebcf087c08534dabd048a81d43cd83f`；Reviewed CI Run [`49493841695`](https://github.com/poyu88/python-engineering-template/actions/runs/49493841695) SUCCESS。
- Independent CR：**PASS WITH NOTES**；Owner Final Acceptance：**ACCEPTED**；CR-01：**ACCEPTED**（非阻擋 NOTE）；P0／P1：**PASS**；阻擋項：無。
- Merge Commit：`92e71539a5deb22cb5ad0ef31e3c03dca8fe2291`（parents：`8d69dfa…`＋`8b0780a…`）。
- master CI Run [`49494951032`](https://github.com/poyu88/python-engineering-template/actions/runs/49494951032) SUCCESS（`headSha`＝Merge）。
- VP：既有 **VP-004＝PASS** 未覆寫；**VP-005＝PASS**（維持）；**VP-006＝PENDING**（Owner Archive：來源證據 Access Denied；Session 紀錄≠移交完成；未改 ACL）。
- 部分封存／BACKUP_INDEX：Archive Session 已追加（≠完整永久封存）；Implementation 原始證據包／ICR 全文封存 **PENDING**；Restore **未**執行；Temp 清理 **未**執行（§7.3 未全滿）。
- 正式 Tag／Release：仍為 **`v1.2.0`**（peeled `0d85473…`）；下游 Adoption／新 Tag：**未**執行。

### PR #16 — Post PR#15 工程整合（2026-12-14）

- PR [#16](https://github.com/poyu88/python-engineering-template/pull/16) **MERGED**（merge commit `8d69dfaaa9cb22542f019293714e2997134ddea8`）。
- 內容：整合 PR#12～#15 與 VP-003 Runtime 進度之文件追溯（詳見該 PR）。

### PR #15 — NOTE-ICR-02 文件 CLOSED（2026-12-14）

- PR [#15](https://github.com/poyu88/python-engineering-template/pull/15) **MERGED**（merge commit）。
- Accepted Candidate：`00e881bedc8840948375eadde2c53cdbab3a843d`（僅 `README.md`、`docs/KNOWN_LIMITATIONS.md`）。
- PR CI Run [`49326992072`](https://github.com/poyu88/python-engineering-template/actions/runs/49326992072) SUCCESS。
- Merge Commit：`85fcb9e42f7d824a2639ab80bc99530dd7cf7dd1`（parents：`db31470…`＋`00e881b…`）。
- master CI Run [`49327677813`](https://github.com/poyu88/python-engineering-template/actions/runs/49327677813) SUCCESS（`headSha`＝Merge）。
- NOTE-ICR-02：**CLOSED**（文件同步；Runtime 證據見 PR #14）。

### PR #14 — Actions Runtime／checkout v5.1.0（2026-12-14）

- PR [#14](https://github.com/poyu88/python-engineering-template/pull/14) **MERGED**（merge commit）。
- 原始 Candidate：`ade139c65789a364a9b8b45d6746a206afaba66a`（保留）；Integration Head：`e845085665769ae12445f8ae84bdb2d885a2a8b0`（merge master into runtime）。
- 變更：`.github/workflows/pytest.yml` 三處 `actions/checkout` → `@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`（v5.1.0／Node.js 24）；+3／−3。
- Independent CR：**PASS WITH NOTES**；Owner Final Acceptance：**APPROVED**。
- Merge Commit：`db314709588d72caaaba574d8d12f4c6ee6ca44e`（parents：`8df9866…`＋`e845085…`）。
- master CI Run [`49325439269`](https://github.com/poyu88/python-engineering-template/actions/runs/49325439269) SUCCESS；annotations 0；Node.js 20 deprecation **未再出現**。

### PR #13 — 開發帳號與 Owner 核發憑證分工（2026-12-14）

- PR [#13](https://github.com/poyu88/python-engineering-template/pull/13) **MERGED**（merge commit）。
- 文件釐清：dev 帳號日常 Git（含 workflow）；Owner 管理封存／INDEX／restore／Temp／高 NTFS；Owner 核發憑證 ≠ 擅自個人 PAT 擴大。
- Merge Commit：`8df9866db89a68da08b4077fe8102225d519d414`。
- master CI Run [`49314441736`](https://github.com/poyu88/python-engineering-template/actions/runs/49314441736) SUCCESS。

### PR #12 — Temp 任務目錄／產物命名（Backup Policy §3）（2026-12-14）

- PR [#12](https://github.com/poyu88/python-engineering-template/pull/12) **MERGED**（merge commit）。
- 內容：擴充 [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md) **§3**；Workflow／AGENTS／README 必要引用；Owner README 維護原則。
- **生效條件**：自正式合併後生效；適用合併後新增產物；歷史目錄不強制遷移。
- Merge Commit：`0bb512b1199e77a114def5e9bd6b7f62406becc2`。
- master CI Run [`49302144408`](https://github.com/poyu88/python-engineering-template/actions/runs/49302144408) SUCCESS。

### Owner Final Closeout — 永久封存／INDEX／抽樣復原／Temp 清理（2026-12-14）

- 依據：Owner 最終驗收報告（Implementation **未**存取私人 Backup、**未**重跑封存驗收）。
- 基準（當時）：已驗收 master `2c2175396930ca07bf8a38fbd3da7a706fb64979`；master CI Run [`49282126799`](https://github.com/poyu88/python-engineering-template/actions/runs/49282126799) SUCCESS。
- B01～B03：**CLOSED**；B04／B05：母版本身 **N/A**（產品 P8a 要求不變）；B06～B09：**PASS**。
- 永久封存：**338** 檔（225 新增、113 去重）；私人 `BACKUP_INDEX`：**已更新**。
- 實際抽樣復原：**13／13 PASS**（抽樣；**非**全量復原）。
- B10：**PARTIAL PASS**（6／8 目錄完整清理；兩處 `.pytest_cache` **PENDING**）。
- B11：**PASS WITH NOTES／CLOSED**；B12：待另行授權。
- 額外建立之 Owner 專用 venv：**已移除**。
- 後續更新：NOTE-ICR-02 經 PR #14／#15 **CLOSED**；VP-002-D／VP-003、既有 Findings、DEFERRED：維持原裁決（VP-003 見後續 Runtime 追加）。

### PR #11 — PR #10 Closeout 文件追溯（2026-12-14）

- PR [#11](https://github.com/poyu88/python-engineering-template/pull/11) **MERGED**（merge commit）。
- Closeout 文件 Commit：`3224fa8…`（README／CHANGELOG／STANDARDS_VERSION 等同步 PR #10 追溯）。
- Merge Commit：`2c2175396930ca07bf8a38fbd3da7a706fb64979`。
- master CI Run [`49282126799`](https://github.com/poyu88/python-engineering-template/actions/runs/49282126799) SUCCESS（`headSha`＝Merge）。
- 正式 Tag／Release：仍為 **`v1.2.0`**（peeled `0d85473…`）；本項**不是**新版 Release。
- 永久封存／清理結果見上一節 Owner Final Closeout（Merge 當下若仍標 PENDING，以 Owner 後續 Acceptance 為準，不覆寫歷史敘事）。

### PR #10 — CI Actions 完整 Commit SHA pin（2026-12-14）

- PR [#10](https://github.com/poyu88/python-engineering-template/pull/10) **MERGED**（merge commit；非 squash／rebase）。
- Accepted Candidate：`52e335f649373d127ca6737df1ea9c1cb01c5bbe`（parent＝`995413c…`）；變更範圍僅 `.github/workflows/pytest.yml`（`actions/checkout@v4` → `@11d5960a326750d5838078e36cf38b85af677262` # v4.4.0；+3／−3）。
- Trusted Ref Creation：Owner 以 GitHub API 建立遠端 `refs/heads/ci/pin-action-sha` 指向既有 Candidate SHA（B02-R3；非重造 commit）。
- PR CI Run [`49274851432`](https://github.com/poyu88/python-engineering-template/actions/runs/49274851432) SUCCESS（`headSha`＝Candidate）。
- Independent CR：**PASS WITH NOTES**；NOTE-ICR-01 **ACCEPTED**；NOTE-ICR-02 **ACCEPTED／OPEN**（Node.js 20 deprecation annotation；不阻擋 Merge；另案）。
- Owner Final Acceptance：**APPROVED**；產品 UAT **N/A**。
- Merge Commit：`d890eba38a7ffc32eda87efa737888ac7d9dabf9`（parents：`995413c…`＋`52e335f…`）。
- master CI Run [`49278616258`](https://github.com/poyu88/python-engineering-template/actions/runs/49278616258) SUCCESS（`headSha`＝Merge）。
- 永久封存／BACKUP_INDEX／Temp 清理：**PENDING**（Owner Archive Agent；非 Merge 阻擋）。
- 正式 Tag／Release：仍為 **`v1.2.0`**（peeled `0d85473…`）；本項**不是**新版 Release。

### PR #9 — PR #7／#8 Closeout 文件追溯（2026-12-14；歷史接續補登）

- PR [#9](https://github.com/poyu88/python-engineering-template/pull/9) **MERGED**（merge commit）。
- Closeout Candidate／Head：`38852d38b2d33496e51991445867c3afda6c1bb9`（文件同步 README／CHANGELOG／STANDARDS_VERSION；F-ICR-RS-01 **CLOSED（文件同步）**）。
- Merge Commit：`995413c5043f7bbe35d0c305511d857be5744023`（parents：`56ba267…`＋`38852d…`）。
- master CI Run [`49241540642`](https://github.com/poyu88/python-engineering-template/actions/runs/49241540642) SUCCESS（`headSha`＝Merge）。
- 歷史接續說明：PR #8 Merge 後 tip＝`56ba267…`；**PR #9 Merge 後 tip＝`995413c…`**。先前文件若仍寫「最新 master tip＝`56ba267…`」屬 Closeout 接續遺漏，以本節與 README §11.4 為準。
- 永久封存／BACKUP_INDEX／Temp 清理：維持 **PENDING**（與 #7／#8 一併移交 Archive）。

### PR #8 — 角色分工與工程證據封存清理（2026-12-14）

- PR [#8](https://github.com/poyu88/python-engineering-template/pull/8) **MERGED**（merge commit；非 squash／rebase）。
- Accepted Candidate：`7d8a28189ac8a20a48e1eb67c4deee0d6de87ac3`；PR CI Run [`49237805415`](https://github.com/poyu88/python-engineering-template/actions/runs/49237805415) SUCCESS。
- Independent CR：**PASS WITH NOTES**；F-ICR-RS-01 經 Owner 裁 **ACCEPTED／OPEN**，於 Closeout 文件同步處理（原始 Finding 歷史保留）。
- Owner Final Acceptance：正式接受上述 Candidate。
- Merge Commit：`56ba26793486a3f7df9a14da334c4eadd210b1fa`（parents：`4e54013…`＋`7d8a281…`）。
- master CI Run [`49240334586`](https://github.com/poyu88/python-engineering-template/actions/runs/49240334586) SUCCESS（`headSha`＝Merge）。
- 內容：Workflow／Backup Policy／AGENTS／README — 四角色、證據移交、Merge／Closeout／封存／清理分界；§7.3 八條件不放寬；清理執行者＝Owner／Owner Archive Agent。
- 永久封存／BACKUP_INDEX／Temp 清理：**PENDING**（Owner Archive Agent；非 Merge 阻擋）。

### PR #7 — 共通資安治理政策（2026-12-14）

- PR [#7](https://github.com/poyu88/python-engineering-template/pull/7) **MERGED**（merge commit）。
- Accepted Candidate：`7f4a332d29e49d31a5838ffefa7e409eee36a9b7`；PR CI Run [`49227167824`](https://github.com/poyu88/python-engineering-template/actions/runs/49227167824) SUCCESS。
- Independent CR：**PASS WITH NOTES**；F-ICR-01～03 **ACCEPTED／OPEN**（維持）。
- Merge Commit：`4e54013c2b5893f3f529f6749bf6079950f3a149`。
- master CI Run [`49236745788`](https://github.com/poyu88/python-engineering-template/actions/runs/49236745788) SUCCESS（`headSha`＝Merge）。
- 內容：新增 `docs/SECURITY_POLICY.md` 及交叉引用；KNOWN_LIMITATIONS Remote CI 與 VP-001 對照（不抹史）。
- 永久封存／Temp 清理：**PENDING**（Owner Archive Agent）。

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
