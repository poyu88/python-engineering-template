# Backup and Artifact Policy

本檔為**備份與產物分類**及 **Temp 生命週期（方案 B）** 的權威來源（精簡）。
本機實際絕對路徑僅記載於 Owner 本機設定與私人 `BACKUP_INDEX.md`；**不得**將私人絕對路徑硬編碼進本母版其他通用文件。

流程／權限仍以 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) 為準；誠信以 [`AGENT_INTEGRITY.md`](AGENT_INTEGRITY.md) 為準。

---

## 1. 唯一根目錄

1. Owner 指定**唯一永久備份根**（Backup Root）。
2. Owner 指定**唯一暫存根**（Temp Root）。
3. 各 Repository 使用**專案名稱**作為下一層子目錄。
4. **禁止** Agent 擅自建立其他永久備份根目錄。
5. Owner 可於唯一 Temp Root 內配置**長期授權**之開發／審查暫存工作區；各 Repository 使用專案子目錄，再依任務建立工作目錄。
6. 長期工作區適用：Clean Clone、Worktree、Independent CR、Regression、UAT、獨立 venv、工程報告、證據移交及其他可重建暫存產物。
7. 不得將長期工作區綁定為僅允許單次 ICR、特定日期或固定任務名稱；在已授權工作區內建立符合任務範圍之子目錄，無須每次重新申請作業系統目錄權限。
8. 技術寫入能力 **≠** 任務操作授權；不得因此擴大至歷史 Temp、其他專案、私人 Backup 或正式營運資料。
9. 不強制每次開發或驗收重建完整環境；維持風險導向隔離及安全環境重用。實際路徑僅記載於 Owner 本機設定與私人 `BACKUP_INDEX.md`；**母版不得硬編碼私人絕對路徑**。

### 1.1 工作區辨識、用途分界與存取確認

本小節為**工程產物位置／Temp Root／長期授權工作區**之操作辨識權威（精簡）。執行階段適用時機見 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) §2.9.2；存取證據分層見 [`AGENT_INTEGRITY.md`](AGENT_INTEGRITY.md) §2.5。**不得**另建第二套 Workspace Policy。

#### 1.1.1 辨識與權威來源

Agent 於任務相關寫入、複製、隔離驗證、封存移交或清理前，應核對：實際執行身分、目前 Repository、工作區位置，以及各資料夾用途。工作區位置以既有本機配置、Owner 當次／既有指示，以及本檔與 Workflow 為準。**不得**僅依目錄名稱、慣例、目前所在路徑或推測決定操作位置。

#### 1.1.2 目錄用途分界（不得互相替代）

應明確區分下列位置；用途與權限邊界不同，**不得**互相替代：

| 類型 | 用途（摘要） |
|---|---|
| Repository／開發工作區 | 版本控管之程式與正式文件 |
| Owner 指定之 Temp Root | 暫存根；**不等於** Agent 可寫入工作區 |
| 長期授權之工程 Workspace | Temp Root 下 Owner 已授權之開發／審查暫存工作區（§1 第 5–7 點） |
| 專案專用暫存或驗收工作區 | 專案子目錄內依任務建立之工作目錄 |
| Canonical／私人永久 Backup Root | 永久封存之 Canonical Evidence 根；Implementation／Independent CR **不得**擅自寫入 |
| 正式營運資料區 | 正式／敏感資料；未授權不得接觸 |
| IDE／Agent 工具自身暫存 | 工具 Cache、工作階段產物等；**不是** Owner 指定之正式證據移交位置或永久備份 |

強制：

- **Temp Root ≠** Agent 可寫入工作區。可通行某個父目錄，**不代表**可以列出、建立或修改其中內容。
- **父目錄拒絕列舉／寫入，不等同**其下已授權專案子目錄不可存取。
- 技術寫入能力仍 **≠** 任務操作授權（§1 第 8 點）。

#### 1.1.3 操作前路徑與必要權限確認

在建立目錄、寫入工程產物、執行隔離驗證、複製證據、封存或清理前，應**先確認**既有 Owner 授權之專案 Workspace，再依當次操作風險確認：實際目標位置、是否屬於授權範圍、所需讀取／通行／寫入／列舉能力，以及實際存取條件是否足以完成任務。

- **ACL 配置**與**實際運行存取**分開判定（對齊 Integrity §2.5）；二者皆**不等於**整體隔離驗收或封存完整性。
- **不得**僅因 ACL 顯示允許，即宣稱所有實際操作均可完成。
- 實際讀取、寫入及列舉能力之驗證，應**依任務需要**為之；**不得**進行無關探測，亦**不得**接觸正式資料來證明隔離有效。

#### 1.1.4 優先使用既有授權 Workspace

工程產物、驗收證據、隔離環境及**跨角色交接**資料，應**優先**使用 Owner 指定、且交接相關角色可存取之既有授權 Workspace。**不得**無必要另建 Temp Root、第二套工作區、平行備份制度，或自行擴張原有授權範圍；**不得**依賴 IDE 私有暫存作為唯一交付位置。若工作區存在且符合安全及驗收要求，應合理重用（對齊 Workflow §2.9.1）。

#### 1.1.5 Access Denied 處置

發生存取拒絕時，應優先核對：路徑是否正確；目標是否為正確目錄層級；是否已存在授權專案子目錄；實際執行身分是否正確；所需操作是否超出授權；ACL 或工具環境是否有額外限制。

- **不得**立即將所有存取拒絕判定為整體安全隔離通過或失敗。
- **不得**自行修改 ACL、取得所有權、提升權限、觸發系統提權對話、繞過存取控制，或另建永久儲存根。
- 若仍無法完成相關工作：依工程四態標 `PENDING` 或 `FAIL`（依具體證據）；**不得**阻斷其他具備合法條件的工作。

#### 1.1.6 非指定暫存位置的使用邊界

IDE／Agent 工具自身的暫存區**不得**自動視為 Owner 指定之正式工程證據移交位置或永久備份。若工具限制使必要證據暫時留在非指定暫存位置：

1. 必須如實記錄實際位置。
2. **不得**宣稱已完成授權 Workspace 移交。
3. 應於條件允許時，將必要證據移交至既有 Owner 授權、交接角色可存取之工作區。
4. 未完成移交與適用封存核對前，**不得**將該證據視為已完成永久封存。
5. **不得**擅自刪除唯一來源。

#### 1.1.7 避免形式化檢查與管理成本

路徑及存取確認應依實際工作需要進行，**不是**每個操作都強制重複完整檢查。原有資訊仍有效時可以重用。當執行身分、Workspace、目標路徑、權限需求或隔離條件發生實質改變，或出現非預期存取失敗時，才依實際風險重新確認。優先重用合格環境；**避免**不必要的帳號切換、重複驗證、重複文件及多餘資料夾。**不得**為滿足形式規範，建立多餘的路徑掃描、目錄或自訂檢查工具。

#### 1.1.8 技術中立

上述原則適用於不同專案、作業系統及開發工具。母版通用正文**不得**硬編碼個別 OS 使用者名稱、私人絕對路徑、特定 IDE／Agent 暫存實際路徑，或特定產品的 Workspace 配置。本機實際路徑僅記載於 Owner 本機設定與私人 `BACKUP_INDEX.md`。

## 2. 永久 vs 可重建

| 永久保存 | 不作為永久備份 |
|---|---|
| Independent CR／RCA／UAT 報告、Final Acceptance 與 Owner 裁決、Findings 與歷史驗收、品質工具原始執行紀錄、治理情境與必要測試證據、受驗 SHA／PR／CI／版本追溯、Runner／Oracle／Manifest／環境資訊、Evidence ID／Backup ID／SHA-256、Merge／Closeout 紀錄、清理紀錄、被移出之實驗程式 | Clean Clone、可重建 Worktree、mutation 工作副本、`.venv`、cache、可重生 runners 工作目錄 |

原則：

- **一個專案只有一個永久備份根。**
- **已有相同 SHA-256 的資料，不重複備份。**
- **歷史證據永久保留；可重新生成的環境不永久保存。**
- **Backup／正式 Repository／共用 Cache／他專案之搬移與刪除**，必須有路徑對照及 **Owner 明示授權**（不在例行 Temp 預授權範圍）。
- **可重建 Temp** 之例行清理依本檔 §7（方案 B）；執行者僅 **Owner** 或 **Owner Archive Agent**；不得以「任務 CLOSED」或目錄名稱單獨推定可刪。
- 來源與目的地 SHA-256 一致僅代表封存內容完整性，**不得**直接宣稱已完成實際復原驗證。

## 3. 命名與索引

本節為**專案 Temp 工作區**之通用任務目錄／工程產物命名與導覽權威（精簡）。
流程／角色／隔離仍以 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) 為準；清理仍以本檔 **§7** 為準。
**不得**另建第二套永久索引、自動分類服務或自訂管理工具。
**不得**於通用規範硬編碼個別產品、Windows 帳號、私人絕對路徑、特定 IDE 或產品任務編號。

執行身分與隔離程度依資料接觸範圍、執行物可信程度、權限需求及副作用決定（見 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) §1.1）。對不涉及正式資料、不執行未受信任程式且風險可控的文件維護、工程紀錄、證據核對與 Closeout，得由 Owner 授權於其指定之**可信管理環境**完成；**不**要求僅為形式化角色分離而切換 OS 帳號。永久封存、`BACKUP_INDEX`、復原驗證與 §7 Temp 清理之執行者與條件**不因**本段而放寬。

### 3.1 任務目錄

專案 Temp 工作區下，**後續新增**工程任務目錄統一採用：

```text
YYYYMMDD_任務識別_任務名稱
```

1. **日期**：任務實際開始日期（`YYYYMMDD`）。
2. **任務識別**：沿用各專案既有制度；**不**新增強制編號制度。
3. **集中原則**：同一任務之需求、實作、TDD、Regression、Independent CR、UAT、Acceptance、Closeout 及封存移交資料，原則上集中於同一任務目錄。
4. **跨日／多階段**：維持原任務識別與目錄；**不得**因日期或工程階段改變而另建平行任務目錄。
5. **獨立性不削弱**：本命名規範**不得**降低既有 Independent CR 獨立性、環境隔離及角色權限要求。

歷史建議型式 `YYYYMMDD_phase_action` 僅適用既有目錄辨識；**新開任務**改採本節 `YYYYMMDD_任務識別_任務名稱`。

### 3.2 檔案命名與扁平化

任務目錄內原則上採**單層**結構。一般工程產物命名：

```text
YYYYMMDD_序號或階段_文件用途.副檔名
```

1. **日期**：該檔**實際產出日期**（跨日任務仍留在原任務目錄時，新增檔案日期取產出日，**不是**任務開始日）。
2. **序號或階段**：可用流水號；多階段任務可使用 `S01`、`S02` 等識別，必要時附 PR、Candidate SHA、Reviewed SHA 或版本資訊。
3. **固定檔名例外**：`README.md`、Manifest、Evidence Index、SHA-256 清單，以及工具契約要求之固定檔名，可維持原始名稱。
4. **版本保留**：同名或不同版本證據須保留歷史，**禁止覆寫**。
5. **扁平化界限**：單層檔名便於導覽與移交；**不得**因此合併 Independent CR 工作區、削弱隔離，或改變角色權限。
6. **示例（非強制模板）**：下列僅說明扁平命名；**不**強制檔案數量、固定序號或全部階段皆齊。

```text
YYYYMMDD_TASK_工程任務/
├── README.md
├── YYYYMMDD_01_Requirements.md
├── YYYYMMDD_02_Owner_Decision.md
├── YYYYMMDD_03_Implementation.md
├── YYYYMMDD_04_TDD_RED.txt
├── YYYYMMDD_05_TDD_GREEN.txt
├── YYYYMMDD_06_Regression.txt
├── YYYYMMDD_07_Independent_CR.md
├── YYYYMMDD_08_UAT.md
├── YYYYMMDD_09_Final_Acceptance.md
├── YYYYMMDD_10_Merge_CI.json
├── YYYYMMDD_11_Closeout.md
├── YYYYMMDD_12_Archive_Handoff.md
├── EVIDENCE_INDEX.md
└── SHA256SUMS.txt
```

### 3.3 子資料夾使用原則

1. 能以檔名辨識用途者，**不**增加目錄層級。
2. **不得**為各工程階段強制建立子資料夾。
3. 僅於實際需要時建立，例如：Git Worktree／Clean Clone、獨立 venv 或隔離執行環境、大量測試產物、必須保留原始結構的證據包，或其他有實際結構需求的工程產物。
4. **可重用執行環境**與一般工程文件應明確區分。
5. **不**建立無用途空目錄。
6. 本規範**不得**迫使 Agent 重建既有安全且適用的環境。

### 3.4 Temp 根目錄 README 導覽

1. 專案 Temp 工作區根目錄以 `README.md` 提供任務導覽。
2. 個別任務必要時可建立 `README.md`，記錄任務及階段、重要文件、PR／SHA、工程狀態、封存狀態及後續接續位置。
3. README **僅為導覽**，不取代私人 `BACKUP_INDEX`、Evidence Index 或正式驗收證據。
4. **不**建立第二套永久索引。

### 3.5 歷史相容性

1. 本節於正式合併後，適用於**後續新增**工程產物。
2. 既有歷史目錄**不強制**改名、搬移或重新分類（避免路徑失效）。
3. 若未來需要整理，須另依 Owner 授權，核對原始路徑、引用、`BACKUP_INDEX`、SHA-256 Manifest、Canonical Evidence、Git Worktree、venv 路徑依賴及重用需求。
4. **不得**拆散既有完整性證據包。
5. 既有永久封存、去重、§7.3 清理八項條件及角色權限**維持不變**。

### 3.6 索引（BACKUP_INDEX）

- 既有歷史目錄以私人 `BACKUP_INDEX.md` 記錄別名與對照。
- 每專案維護唯一 `BACKUP_INDEX.md`（Backup ID、Evidence ID、原路徑、Canonical 路徑、SHA、Retention、清理候選／TMP ID）。
- Evidence ID 沿用既有制度；不平行發明第二套。
- Temp 環境宜在 INDEX 登錄（TMP-*）：用途、對應任務、對應 Backup 證據、Retention=`temp`。
- 私人 `BACKUP_INDEX` 之追加／更新：由 **Owner** 或 Owner 指定之 **Owner Archive Agent** 執行。Implementation／Independent CR Agent **不得**擅自更新私人 INDEX；應在授權 Temp 提供足以登錄之交接資料（Evidence ID 建議、SHA 清單、路徑說明）。

## 4. 複製與完整性

1. 先複製，再逐檔（或逐樹）SHA-256 核對。
2. 內容完全一致 → INDEX 記錄對應，**不**重複複製。
3. 內容不同 → **保留各版本**，禁止覆寫。
4. **禁止**修改已歸檔之原始 CR／證據內容。
5. **Backup 來源路徑**之刪除須 **Owner 明示授權**；預設只複製、不刪。
6. **可重建 Temp** 之刪除見 §7；清理紀錄寫入 **Backup**（不得只寫在即將刪除的 Temp 內）。

## 5. Git 與可移植性

- 私人備份與本機 Temp **不得**納入 Git Repository。
- 正式母版以 Evidence ID／通用說明引用歷史；新專案不繼承母版驗收 Log。
- **禁止**為備份制度開發未經授權的自訂工具或自動化框架（含自動清理服務／背景引擎）。

## 6. Agent 禁令（摘要）

1. 不得自建第二永久 Backup Root。
2. 不得未驗證即刪來源；不得刪 Backup／Project Root／共用 uv Cache／他專案。
3. 不得以整理為由改寫歷史報告結論。
4. Commit／Push／Merge／Backup 刪除權限仍分別授權。結案後可重建 Temp 之例行清理：僅 **Owner** 或 **Owner Archive Agent**，且 §7.3 **全部**滿足（方案 B）。Implementation／Independent CR Agent **禁止**自行結案清理，應移交清理清單。
5. 不得因 hardlink／邏輯檔案大小加總而宣稱「已釋放等量磁碟」；空間觀察僅作紀錄。
6. Owner Archive Agent **不得**直接執行低權限開發身分可任意修改之未受信任程式、Hooks 或 venv，作為正式封存或清理之依據。

---

## 7. Temp 生命週期與例行清理預授權（方案 B）

本節為 **Temp／可重建執行環境** 之主要政策（單一權威正文）。
隔離方式選擇見 [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) §2.10。
角色分界見同檔 §1.1。
其他文件僅得**引用**本節，不得平行重寫第二套清理規範。

### 7.1 生命週期與授權分層

```text
建立（最小必要隔離）→ 使用 → 證據封存至 Backup（報告／Runner／Oracle／Logs／Manifest／環境資訊）
  → INDEX／Manifest 核對 → 標記 cleanup-eligible →（條件滿足）例行清理 → 清理紀錄存 Backup
```

可重建 Temp（Clean Clone、ISO 副本、獨立 `.venv`、tool cache、可重生 runners 工作目錄等）**不是**永久備份。
正式驗收保存的是**證據與重現能力**（受驗 SHA、`uv.lock`、命令、報告），不是永久保存每次完整執行環境。
Evidence 正式封存後，**不得**無理由永久保留整套可重建環境。

| 授權類型 | 適用範圍 | 預設 |
|---|---|---|
| **例行暫存清理（方案 B 預授權）** | 位於已核准專案 Temp Root／專案子目錄、INDEX 標為可重建 Temp，且 §7.3 **全部**滿足 | 由 **Owner** 或 Owner 明確指定之 **Owner Archive Agent**，於任務 Closeout（或 Owner 明示終止用途）且條件滿足時執行；**不必**逐次另請刪除授權。Implementation／Independent CR Agent **不在**此執行者範圍 |
| **歷史／私人／用途不明清理** | 歷史累積 Temp、Owner 歷史備份、用途不明資料、他專案、Incident 相關 | **禁止**擴張例行預授權；須 **Owner 另行明確授權**（見 §7.5） |
| **永久工程備份** | Backup Root Canonical Evidence、`BACKUP_INDEX`、歷史 FAIL | **禁止**刪除；僅可依授權更新 INDEX 狀態欄 |

例行預授權**不得**解讀為通用刪除權，亦不得覆蓋 §2／§4／§6 對 Backup／正式資料／共用 Cache／他專案之限制。

### 7.2 例行清理預授權範圍

Owner 預授權：對位於**已核准專案 Temp Root／專案子目錄**、且 INDEX 標為可重建 Temp 之目錄，在 §7.3 **全部**條件確認後，由 **Owner** 或 Owner 指定之 **Owner Archive Agent** 執行例行清理。

Implementation Agent 與 Independent CR Agent：提供待清理清單（精確路徑、對應任務與受驗 SHA、用途、是否可重建、封存需求、尚未完成事項）；**不得**自行清理應移交 Owner 之結案暫存環境。

**不在預授權內（仍須明示授權或禁止）：**

- 正式 Git Repository／工作區
- 私人 Backup Root 及其中任何內容
- 共用 uv Cache（或其他共用套件 Cache）
- 其他專案路徑、用途不明資料、未入 INDEX 且無法確認用途者
- Junction／Symbolic Link／Reparse Point 指向上述禁區之目標

優先重用既有安全且適用的工作目錄／venv／隔離環境；避免無必要的重複 Clean Clone 或大型完整備份。
不新增階段性中途清理制度；可重建 Temp 以**正式 Closeout 後集中清理**為預設節奏（仍須滿足 §7.3；執行者為 Owner／Owner Archive Agent）。

### 7.3 清理條件（缺一不可 → 不得刪；標 PENDING）

以下八項**全部維持，不得放寬**。僅 **Owner** 或 **Owner Archive Agent** 得在條件全滿足後執行例行清理。

1. 對應任務已 **CLOSED**，或 Owner **明確同意終止**該環境用途。
2. 無進行中程序、待修復依賴、或後續工作仍指向該路徑。
3. 必要證據、Runner、Oracle、Logs、環境資訊及唯一資料已完整封存至 Backup。
4. Manifest、`BACKUP_INDEX` 與封存內容已核對一致。
5. 受驗 Git SHA、依賴版本（如 `uv.lock`）、執行命令及環境可追溯；受驗版本可自遠端／本機再取得，或已有獨立可重建封存。
6. 無未提交之唯一變更或未封存資料殘留於該 Temp。
7. 清理對象路徑經解析後仍位於專案 Temp Root 之下；用途與範圍明確。
8. **安全防護**：逐項使用**精確完整路徑**；禁止對 Temp 根或不明路徑使用危險萬用字元／遞迴刪除；刪除前檢查並拒絕跟隨會越界的 Junction／Symlink／Reparse Point；不得刪「名稱相似」之他目錄。

任一條件不足 → **不得清理**；若既有規範要求標記 `PENDING`，應依規定記錄。

### 7.4 清理紀錄與容量誠實

每次例行清理須由執行之 Owner／Owner Archive Agent 在 **Backup** 寫入清理紀錄（建議 `CLEANUP_LOG` 或 INDEX 追加）：時間、授權依據（本節方案 B）、精確路徑清單、對應 TMP／Backup ID、條件核對摘要、空間觀察。
**保留**歷史 INDEX 與驗收證據；清理不得覆寫或刪除已封存證據。

空間觀察必須區分，且**不得**混用冒充：

- **邏輯檔案大小**（目錄內檔案 Length 加總）
- **目錄容量差**（清理前後該路徑存在與否／觀測）
- **OS 實際剩餘容量變化**（Free Space Delta）

NTFS hardlink／junction／symlink 可能使「刪除邏輯 MB」遠大於「實際釋放」；**禁止**將邏輯減少冒充 OS 釋放量。
父子目錄容量**不得**重複加總後宣稱可釋放空間。

### 7.5 歷史累積 Temp（首次／清單清理）

本政策生效前已存在之歷史 Temp，或未納入例行預授權範圍者，須另列**候選清單**並經 Owner 對該清單授權後才得刪除（即使任務已 CLOSED）。清單授權後，符合 §7.3 者可由 Owner／Owner Archive Agent 依本節執行。

**授權邊界**：核准本檔 §7／方案 B **不等同**授權清除任何既有歷史 Temp；例行清理預授權（執行者＝Owner／Owner Archive Agent）與歷史 Temp 之**個別清單授權**，必須分開。

### 7.6 跨身分證據移交

1. Implementation／Independent CR Agent 將必要證據置於授權 Temp，並提供交接清單。
2. Owner／Owner Archive Agent 核對後封存至唯一 Backup Root，並更新私人 `BACKUP_INDEX`。
3. **封存與 INDEX 核對完成前，不得清理對應 Temp。**
4. Owner 可集中處理多個已完成任務之封存與清理，以減少反覆切換執行環境。當既有正式驗收、Merge、Closeout、永久封存或 INDEX 核對已完成，**不應**僅因角色分工或文件同步需求重新開啟已完成的工程驗收；必要更新依實際差異做適當程度核對（對齊 Workflow §2.12）。
5. 永久封存**不是**每個 PR Merge 的強制前置條件；允許 Merge 後集中封存。
