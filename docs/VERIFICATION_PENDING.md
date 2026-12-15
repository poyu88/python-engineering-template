# Verification Pending（待驗證事項 — 通用範式）

本文件是本專案 **持久化待驗證事項** 的唯一正式登記處（母版通用範式）。
工程驗收四態定義見 [`AGENT_INTEGRITY.md`](AGENT_INTEGRITY.md)；流程與隔離見 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md)。

## 用途

- 缺少驗證規則、預期結果、可信資料、環境或權限時，工程驗收層一律列 **`PENDING`**，並在此登記。
- 規則明確、已執行驗證且取得不符合證據時，必須列 **`FAIL`**（不得以 PENDING 掩蓋）。
- 優先完成已具備驗證條件的工作；**不**因個別 PENDING 停止其他可完成項。
- **禁止**虛構規則、資料、預期結果或 PASS 以清除 PENDING。
- **禁止**改寫歷史 FAIL 或工具原生執行證據；僅追加更新。
- 產品專案若已有專屬待驗文件（例如資料驗證清單），應優先沿用並評估擴充，避免重複維護；本檔為母版通用範式。

## 必填欄位

| 欄位 | 說明 |
|---|---|
| ID | 穩定識別（建議 `VP-NNN`） |
| Requirement | 待驗證需求摘要 |
| Acceptance Criteria | 可檢查的通過條件（若尚不明，寫明「待補」並留在 PENDING） |
| Status | 工程四態；本表列管項預設 `PENDING`（完成後可改 `PASS`／`FAIL`／`N/A`） |
| Reason | 為何尚未完成可信驗證，或 FAIL 依據 |
| Evidence | 現有證據路徑／指令／輸出限度（無則寫 `none`） |
| Next Action | 後續增補、重驗條件、所需授權或環境 |

## 增補與重驗

1. 補齊 Acceptance Criteria 與必要資料／環境／權限後，依原規則重新執行驗證。
2. 重驗結果**追加**寫入 Evidence；更新 Status；**不得**刪除歷史 FAIL／Reason。
3. 不得刪除已關閉列的歷史 Reason／Evidence；僅追加更新。
4. 確定不適用 → `N/A`＋依據；仍待評估的工具採用 → 保持 `PENDING` 或另註 `NOT_ADOPTED`（採用資訊，見 Integrity）。

### 驗證分層（Manifest／相容性等）

| 層 | 意義 | 可否推論其他層 |
|---|---|---|
| A. JSON 語法 | 可 parse | **不得**推論 B／C／D |
| B. 文件設計 | 符合四態制度與 DEPRECATED 政策 | **不得**推論 D |
| C. 舊欄位／型別保留 | 如 `overall` 仍存在且型別語意未擅自破壞 | **不得**推論 D |
| D. 外部消費者相容 | 有可信契約／Schema／測資並通過 | 唯一可宣稱外部相容 PASS 的層 |

---

## 現行待驗證事項（母版）

| ID | Requirement | Acceptance Criteria | Status | Reason | Evidence | Next Action |
|---|---|---|---|---|---|---|
| VP-001 | 遠端 GitHub Actions CI 實跑結果 | YAML 必要 Job（ruff／mypy／pytest）皆有真實遠端執行證據且 SUCCESS | **PASS** | PR CI 與合併後 master CI 均 success；歷史用語 NOT_RUN 已由實跑取代（見下方 Stage C.6 證據）。**不**因此將 VP-002-D／VP-003 改為 PASS | 見「Stage C.6 — Remote CI 結案證據」 | 無（Remote CI 結案）；Tag／正式發布另授權 |
| VP-002 | Evidence Manifest 相容性（完整範圍） | 見下方「VP-002 範圍」；**D 層**須有外部／私人消費者契約或 Schema／測資後才可 PASS | PENDING（**僅 D＝VP-002-D**） | 缺可信外部消費者契約／Schema／驗證資料；不得以 A／B／C 或 CI 綠燈推論 D；候選 PR 方案 A **≠** 正式發布／D PASS | `docs/test/evidence_manifest.template.json`；repo 內無 Python／CI 讀取 | 取得消費者清單或契約後重驗；通過前不得刪 `overall`；另授權才改 Manifest |
| VP-003 | Cursor IDE runtime 下敏感 Hooks 行為 | 在真實 Cursor runtime 重驗 hooks 契約與 fail-open 行為 | PENDING | **部分進度**：CLI 契約 PASS；Runtime `beforeSubmitPrompt` allow／deny（Owner 2026-12-14）與 Runtime `beforeReadFile` 合成測資 allow／deny（2026-12-15 Read 工具）已有觸發證據。**仍缺**：Runtime fail-open 重現（方案 C 需另授權，或 Owner 風險接受）。**CI 通過不得**改本項為 PASS；非正式 Independent CR | KNOWN_LIMITATIONS／ENG-008；Temp `20261214_vp003_hooks_runtime/`；`20261215_POST-PR15_…/20261215_01_VP003_…` | Owner：裁決 Runtime fail-open（方案 C／風險接受）或 Independent CR；不改 hooks 程式字串 |
| VP-004 | 治理 1.1 文件 Independent CR 閉環 | 非實作 Agent 之 Independent CR（含 B.2 局部複審）完成且結論可接受 | **PASS** | **僅**表示 Independent CR 閉環完成（B／B.2：PASS WITH NOTES；F-CR-01～06 複審 PASS）。**不**表示 VP-002-D／VP-003 或 Tag／正式發布已完成 | 見下方「Stage B.2 Independent CR 閉環紀錄」；原始報告不得覆寫 | 無（閉環完成）；Tag／正式發布另授權 |

### VP-002 範圍（至少）

1. `overall` 欄位保留、移除決策及資料型別／歷史合法值語意
2. 新增 `overall_deprecation` 對嚴格 Schema／消費者之影響
3. `checks[].status` 狀態枚舉變更（舊五態用語 → 工程四態）
4. `manifest_version`（如 1.0→1.1）變更
5. 嚴格 JSON Schema 相容性
6. 外部及私人消費者使用契約

**禁止**：以 JSON 可載入（A）或文件設計通過（B）或舊欄位仍在（C）推論外部相容（D）通過；禁止假性消費者／假性相容測試換 PASS。
**本輪**：完善風險登錄與重驗條件；**不**任意修改 Manifest 契約。若發布前必須改結構／版本，另提建議並另授權。

---

## Owner 狀態校正紀錄（追加；不覆寫 Stage B 原文）

> **來源**：Owner 於 Stage B.1 授權之四態適用原則校正（2026-11-27）。
> **原則**：規則明確＋已執行＋不符合證據 → `FAIL`；缺必要條件無法有效驗證 → `PENDING`。
> **禁止**：覆寫原始 Independent CR 報告；僅追加本節。

| ID | 原 Stage B Matrix 狀態 | Owner 校正後 | 校正理由 | 重驗條件 |
|---|---|---|---|---|
| V-04b | PENDING（Stage B 報告） | **FAIL**（歷史保留） | 規則已要求區分 Migration／真實資料 UAT 等情境；審查已執行並證實 §2.10 未明示 → 屬不符合，非缺條件 | 見下方 B.2 重驗追加 |
| V-INT | PENDING（Stage B 報告） | **FAIL**（歷史保留） | Integrity 對 SUT-oracle／合成分界之要求在審查時已可檢驗且證實不足 → 不符合 | 見下方 B.2 重驗追加 |
| VP-002-REG（Manifest 風險登錄完整性） | 未單獨列／範圍過窄 | **FAIL**（歷史保留） | VP-002 原 Acceptance 過窄，未覆蓋 deprecation／checks status／version／schema 等已可見風險 → 登錄不符合 | 見下方 B.2 重驗追加；**VP-002-D 仍 PENDING** |
| VP-002-D（Manifest 外部相容性） | PENDING | **PENDING**（維持） | 仍缺外部消費者契約／Schema／測資；A／B／C 不得推論 D；Owner 候選風險接受 ≠ PASS | 取得契約後重驗 |

### Stage B.2 重驗追加（不抹除上方歷史 FAIL）

| ID | 歷史 | B.2 現況重驗 | Evidence 限度 |
|---|---|---|---|
| V-04b | FAIL | **PASS**（B.2 獨立複審：§2.10 已區分六類情境） | Stage B.2 Independent CR（對話／Owner 存檔；repo 無完整原文快照） |
| V-INT | FAIL | **PASS**（B.2：Integrity 獨立預期／合成邊界已補） | 同上 |
| VP-002-REG | FAIL | **PASS**（B.2：VP-002 範圍登錄已完整） | 同上；**不等於** VP-002-D PASS |
| F-CR-01～06 | Stage B Findings | 各項獨立複審 **PASS** | 同上 |

---

## Stage B.1 Remediation 自檢備註（非 Independent CR；歷史保留）

| 項 | 實作自檢（非正式獨立驗收） | 說明 |
|---|---|---|
| F-CR-01～06 文件修正 | 已於 B.1 套用；其後 B.2 獨立複審 PASS | 見各權威檔；自檢≠Independent CR |
| VP-002 A／B／C | 設計層可讀；**不**宣稱 D PASS | D＝PENDING |
| VP-004（B.1 當時） | 一輪 CR 已執行；閉環當時仍 PENDING | 閉環於 B.2 後改 PASS（見上表） |

---

## Stage B.2 Independent CR 閉環紀錄（追加；不覆寫原文）

| 欄位 | 內容 |
|---|---|
| 日期 | 2026-11-27（Owner 接受 B.2 結論之日；精確 UTC 以 Owner 存檔為準） |
| 結論 | **PASS WITH NOTES** |
| Findings | F-CR-01～F-CR-06：**獨立複審 PASS**（不再重開修正循環） |
| 報告位置 | Independent CR 全文主要存在於 **Cursor 對話／Agent transcript／Owner 本機存檔**；**非**本 repo 內永久附件。Stage A／B.1 期間變更**尚未 Commit**，故**缺少**可 git 還原之精確階段快照 SHA |
| 可取得範圍 | 本檔追加紀錄；工作樹治理文件現況；Owner 若另存報告請以 Evidence ID／路徑補登（目前無 repo 內報告檔） |
| VP-004 | **PASS**＝CR 閉環完成 only |
| 仍 PENDING（B.2 當時） | VP-001（遠端 CI）、VP-002-D（Manifest 外部相容）、VP-003（Hooks runtime） — **其後** VP-001 於 Stage C.6 改 PASS（見下）；VP-002-D／VP-003 仍 PENDING |
| Owner 候選 PR 風險接受（方案 A） | 允許保留現況 Manifest 契約提交**候選** PR；已知未驗證：`manifest_version`、`checks[].status` 枚舉、`overall_deprecation`、嚴格 Schema、外部／私人消費者契約。**僅**適用候選交付；**≠**正式發布授權；**≠**向後相容已驗證；**≠** VP-002-D PASS |
| 禁止 | 覆寫／刪除原始 CR 報告；將對話證據宣稱為永久 repo 證據而不註明限度；假性消費者換 PASS |

---

## Stage C.6 — Remote CI 結案證據（追加；不抹史）

> **來源**：Owner 手動 Merge PR #1 後之 Stage C.6 結案（2026-11-28）。
> **範圍**：僅 Remote CI（VP-001）與合併狀態登錄；**不**重開 Findings；**不**將 CI 視為 Manifest／Hooks runtime PASS。

| 欄位 | 內容 |
|---|---|
| PR | [#1](https://github.com/poyu88/python-engineering-template/pull/1) **MERGED**（`mergedAt` 2026-11-27T16:06:41Z） |
| PR head（治理 Commit） | `d71f302d17b2fae344084e8e859eb7422f4d5690` |
| Merge Commit（master） | `a86ba5d369b00fcb800a824e0975572864ee7e65` |
| PR CI | run [`46028699714`](https://github.com/poyu88/python-engineering-template/actions/runs/46028699714)；event=`pull_request`；conclusion=`success`；`headSha`=`d71f302d…` |
| PR CI Jobs | `ruff`／`mypy`／`pytest` 皆 SUCCESS（各含 lint／format 或 coverage 步驟，以該 run 為準） |
| master CI | run [`46030784881`](https://github.com/poyu88/python-engineering-template/actions/runs/46030784881)；event=`push`；conclusion=`success`；`headSha`=`a86ba5d…`（= merge commit） |
| master CI Jobs | `ruff`（lint＋format）／`mypy`／`pytest`（含 branch coverage）皆 SUCCESS |
| VP-001 | **PASS**（PR CI＋master CI 雙證據；不得套用至未建立之新 Commit） |
| 仍 PENDING | **VP-002-D**、**VP-003** |
| Tag／Release | **尚未**建立（Merge ≠ Tag ≠ 正式發布）。預定 Tag 名 **`v1.1.0`**；文件規範版本維持 `1.1.0-template`。Tag 須指向結案合併後且**該 SHA** master CI 通過之 Commit；既有 CI 證據不得挪用於未建立之新 Commit |
| 限制 | 未虛構 pytest 筆數或 coverage 百分比；僅記錄 Job／步驟 SUCCESS 結論 |

---

## Stage D — Template 1.2 Merge／Closeout（2026-12-03）

> **來源**：Owner Final Acceptance 後 Merge PR #3／Closeout（ENG-GOV-ISO-LIFECYCLE Phase 1）。  
> **範圍**：僅登錄 1.2 Merge／master CI；**不**改 VP-002-D／VP-003；**不**因上游發布宣告 consuming Adoption PASS。

| 欄位 | 內容 |
|---|---|
| PR | [#3](https://github.com/poyu88/python-engineering-template/pull/3) **MERGED**（`mergedAt` 2026-12-03T06:27:45Z） |
| Accepted Candidate | `e66b23b8c623c9783ea14ca0884bdd1078e54fa1`；Feature CI [`46828348144`](https://github.com/poyu88/python-engineering-template/actions/runs/46828348144) SUCCESS |
| Final Acceptance tip | `67581306ff425348aa1bcac9bc5ddad11f0fa36e`；PR tip CI [`47049865129`](https://github.com/poyu88/python-engineering-template/actions/runs/47049865129) SUCCESS |
| Merge Commit（master） | `9a2aa8f2a0061558d1c2e63f1aa3790e48e48426` |
| master CI（Merge） | run [`47050204632`](https://github.com/poyu88/python-engineering-template/actions/runs/47050204632)；event=`push`；conclusion=`success`；`headSha`=`9a2aa8f…` |
| 仍 PENDING | **VP-002-D**、**VP-003**（不變） |
| Tag／Release | annotated Tag **`v1.2.0`**（Object `65439cee…` → peeled `0d85473…`）；Release https://github.com/poyu88/python-engineering-template/releases/tag/v1.2.0；Closeout CI `47050574954` SUCCESS |
| Adoption | stock_analysis／trading_report：**尚未授權**；EB-TR-001 維持 DEFERRED |

---

## Stage E — Post PR#15／VP-003 Runtime 追加（2026-12-15；不抹史）

> **來源**：Owner 授權 Post PR#15 Consolidation；Implementation Agent（dev_agent）嘗試。
> **範圍**：追加 Runtime 證據；**不**改 hooks 程式／Allowlist／ACL；**不**將本節視為 Independent CR PASS。

| 欄位 | 內容 |
|---|---|
| 已驗收 master（嘗試基準） | `85fcb9e42f7d824a2639ab80bc99530dd7cf7dd1`；master CI `49327677813` SUCCESS |
| beforeSubmitPrompt（Runtime） | 既有 Owner 2026-12-14 觀察 × Hooks Log MATCH（clean allow／合成密碼 deny）— 見 `20261214_vp003_hooks_runtime` |
| beforeReadFile（Runtime；合成測資） | 2026-12-15：Read `…/20261214_vp003_hooks_runtime/clean_readme.txt` → 內容 `TEST-ALLOW-READ`（allow）；Read 同目錄 `.env` → 工具阻擋「無法讀取敏感路徑…」（deny）；Hooks Log 有對應 `beforeReadFile` |
| Shell 覆蓋缺口 | 維持已知：`Get-Content` 可不經 `beforeReadFile`（控制覆蓋限制 ≠ hook fail-open） |
| Runtime fail-open | **未執行**（拋棄式方案 C 需另授權；正式 hooks 注入錯誤 **禁止**） |
| VP-003 | **PENDING**（維持；Runtime allow／deny 證據已補強；fail-open／Independent CR 未完成） |
| VP-002-D | **PENDING**（維持；暫停追加） |
| NOTE-ICR-02 | **CLOSED**（PR #14／#15；見 CHANGELOG／README） |

---

## Stage F — Governance Refinement P0／P1（2026-12-15；不抹史）

> **來源**：Owner TASK Governance Refinement；Implementation 於開發身分執行。  
> **範圍**：母版治理文件增量；**不**改業務程式／CI／Hooks／ACL／憑證；**不**代 Independent CR／Final Acceptance。  
> **編號核對**：既有主表 **VP-004＝PASS**（治理 1.1 Independent CR 閉環）**維持不變、不得覆寫**。本輪新增使用未占用之 **VP-005**（本輪遠端 CI）、**VP-006**（本輪授權 Temp 證據移交）。Base 無 VP-005／VP-006。

| ID | Requirement | Acceptance Criteria | Status | Reason | Evidence | Next Action |
|---|---|---|---|---|---|---|
| VP-005 | 本輪（Governance Refinement）遠端 CI | GitHub Actions 必要 Job Success 且 `headSha`＝本輪 Candidate／PR Head | **PASS** | PR [#17](https://github.com/poyu88/python-engineering-template/pull/17) CI Run [`49493502452`](https://github.com/poyu88/python-engineering-template/actions/runs/49493502452) SUCCESS；jobs ruff／mypy／pytest 皆 success；`headSha`＝`84ef3ca2c41cc21c0da247ed544cc0c75502efb4`＝Candidate／PR Head。**僅**本輪遠端 CI；**≠** Independent CR／Final Acceptance；**≠** 覆寫歷史 VP-001 | Run 49493502452；PR #17 | 無（本輪 CI）；後續 tip 若變更須重核 |
| VP-006 | 本輪工程證據移交至 Owner 指定授權 Temp／封存路徑 | Gap Matrix／品質檢查摘要已置於授權 Temp（或 Owner 指定可寫入移交位置）且可追溯 | **PASS**（Owner 2026-12-15 正式裁定；見 Stage H） | **歷史路徑保留**：曾因 Access Denied 記 PENDING（Stage F／G）。**最新**：Owner 裁定原始 Acceptance Criteria 已滿足；接受補充歷史證據缺件（不重新生成歷史原始證據）；Integrity 5／5、Sample Restore 8／8、Canonical SHA256SUMS 24／24；指定 Workspace 暫存／Restore Probe 已依 §7.3 清理；**≠** Full Restore；**≠** 放寬未來證據保存或 §7.3 | Owner Archive Acceptance（交接事實）；Stage H；私人 Backup 路徑不入公開 repo | 無（VP-006 結案）；PR #19 永久封存仍待 billh；未來證據要求不放寬 |
| — | 既有 VP-004 | 治理 1.1 Independent CR 閉環 | **PASS**（歷史維持） | **未改動**；本輪不得覆寫 | 見主表／Stage B.2 | 無 |
| — | VP-002-D／VP-003 | （既有） | PENDING | 維持原裁決；本輪不處理 | 見 Stage E | 另案 |

---


## Stage G — PR #17 Merge／Owner Archive Closeout（2026-12-15；不抹史）

> **來源**：Owner 授權 Consolidated Owner Archive & Document Closeout。  
> **範圍**：登錄 Merge／master CI／Archive Session／VP-006 維持；**不**重開 P0／P1／ICR／Final Acceptance；**不**新 Tag／Adoption／DEFERRED。

| 欄位 | 內容 |
|---|---|
| PR | [#17](https://github.com/poyu88/python-engineering-template/pull/17) **MERGED**（`mergedAt` 2026-12-15T08:11:36Z） |
| Governance Candidate | `84ef3ca2c41cc21c0da247ed544cc0c75502efb4`；CI [`49493502452`](https://github.com/poyu88/python-engineering-template/actions/runs/49493502452) SUCCESS |
| Reviewed Head | `8b0780a49ebcf087c08534dabd048a81d43cd83f`；CI [`49493841695`](https://github.com/poyu88/python-engineering-template/actions/runs/49493841695) SUCCESS |
| Independent CR | **PASS WITH NOTES**（Owner 授權結案宣稱；原始報告封存 **PENDING**） |
| Owner Final Acceptance | **ACCEPTED**；CR-01 **ACCEPTED**（非阻擋） |
| Merge Commit／origin/master | `92e71539a5deb22cb5ad0ef31e3c03dca8fe2291` |
| master CI | Run [`49494951032`](https://github.com/poyu88/python-engineering-template/actions/runs/49494951032) SUCCESS（`headSha`＝Merge） |
| VP-004 | **PASS**（歷史維持；未覆寫） |
| VP-005 | **PASS**（維持） |
| VP-006 | **PENDING**（**當時**維持；來源 Access Denied；Session≠移交完成）— **其後** Owner 正式裁定 **PASS**（見 Stage H；本表不覆寫當時敘事） |
| 永久封存 | INDEX 已追加 Session；Implementation 原始證據／ICR／差異矩陣 **PENDING**（歷史；後續見 Stage H） |
| 實際復原驗證 | **未執行**（與完整性核對分開；本輪均未完成來源 Integrity） |
| Temp 清理 | **未執行**（§7.3 未全滿；禁止整棵 AgentStores） |
| Tag／Release | 仍 **`v1.2.0`**（peeled `0d85473…`）；無新 Tag |

---

## Stage H — PR #19 Workspace Governance／VP-006 Owner PASS／Closeout（2026-12-15；不抹史）

> **來源**：Owner Final Acceptance — PR #19；Independent CR PASS WITH NOTES。  
> **範圍**：登錄 WS-01～WS-08 驗收、PR #19 Merge／master CI、VP-006 最新 PASS 與歷史缺件限制；**不**新 Tag／Adoption／DEFERRED；**不**代行私人 Backup／BACKUP_INDEX／Temp 清理。

| 欄位 | 內容 |
|---|---|
| PR | [#19](https://github.com/poyu88/python-engineering-template/pull/19) **MERGED**（`mergedAt` 2026-12-15T11:08:38Z） |
| Base | `df648aebe7f1390b3059a3f9ad45fcb55bb2d9ea` |
| Reviewed Candidate／PR Head | `64b882b06d32df88923d734d18b1581389425dcc` |
| PR CI | Run [`49511805141`](https://github.com/poyu88/python-engineering-template/actions/runs/49511805141) SUCCESS（`headSha`＝Reviewed） |
| Independent CR | **PASS WITH NOTES**；報告 SHA-256 `90eb954e9ca601cc9c45abbd7c61e8dbd60851297aa0b31fbae8fe065a0fa734` |
| Owner Final Acceptance | **ACCEPTED** |
| Findings | F-ICR-19-01～03：**全部 ACCEPTED**（非阻擋） |
| WS-01～WS-08 | 全部 **PASS**（Backup §1.1／Workflow §2.9.2 等） |
| Merge Commit／origin/master | `c72db8bb8482a27b96002459dae2ad349b4bb47e` |
| master CI | Run [`49526097731`](https://github.com/poyu88/python-engineering-template/actions/runs/49526097731) SUCCESS（`headSha`＝Merge；ruff／format／mypy／pytest） |
| VP-004／VP-005 | **PASS**（歷史維持；未覆寫） |
| VP-006 | **PASS**（Owner 正式裁定；原始 AC 已滿足；接受歷史缺件限制；Inventory 歷史雜湊差異已記錄未假稱一致；**≠** Full Restore；**≠** 放寬未來保存／§7.3） |
| PR #19 永久封存 | **PENDING**（待 billh；不得提前宣稱完成） |
| Tag／Release | 仍 **`v1.2.0`**／`1.2.0-template`；無新 Tag |
| 工程主線 | PR #19 **ENGINEERING CLOSED**（Merge＋master CI SUCCESS）；文件同步 Candidate／Owner Archive **PENDING** 另授 |

## 登記示例（範本列，非本輪主張已驗證）

| ID | Requirement | Acceptance Criteria | Status | Reason | Evidence | Next Action |
|---|---|---|---|---|---|---|
| VP-EX-01 | （示例）某選用靜態檢查是否採納 | 書面決定採用或 `NOT_ADOPTED`；若採用則有門檻與 CI／本機指令 | PENDING | 工具採用狀態待 Owner 評估；不得將 NOT_ADOPTED 等同 N/A | none | Owner 決策後更新採用資訊與驗收項 |
