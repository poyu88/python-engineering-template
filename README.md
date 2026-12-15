# Python Engineering Template

可重用的 **Python 工程治理母版**：把成熟規範、成熟工具與誠實的驗收狀態，整理成可複製到新專案的起點。
本母版**不是**交易系統；產品邏輯請在各消費專案自行撰寫需求與契約。

| 項目 | 值 |
|---|---|
| 文件規範版本 | `1.2.0-template`（見 [`STANDARDS_VERSION.md`](STANDARDS_VERSION.md)） |
| 正式 Tag／Release | [`v1.2.0`](https://github.com/poyu88/python-engineering-template/releases/tag/v1.2.0) |
| 遠端 Repository | <https://github.com/poyu88/python-engineering-template> |
| 初始來源 | `trading_report` @ `0c0a65d2adc0362ccccf54cf7050750b702d3607` |
| Python 基準 | **3.11**（已驗證；不得宣稱其他版本已通過相容驗證） |
| 套件管理 | **uv**（`pyproject.toml`／`uv.lock` 為唯一權威） |

> **README 定位**：兼具使用手冊、架構導覽與工程交接。細節以權威文件為準；與權威來源的**文字不一致**先列待確認，**不得**擅自改寫正式驗收狀態或覆寫歷史結果。

---

## 目錄

1. [母版用途與適用範圍](#1-母版用途與適用範圍)
2. [技術棧與安裝](#2-技術棧與安裝)
3. [系統目錄與文件分責](#3-系統目錄與文件分責)
4. [主要工程工具](#4-主要工程工具)
5. [完整開發流程](#5-完整開發流程)
6. [測試與驗收狀態（自然中文）](#6-測試與驗收狀態自然中文)
7. [Git 操作與 Commit Message](#7-git-操作與-commit-message)
8. [中文品質與 README 維護](#8-中文品質與-readme-維護)
9. [備份、隔離與暫存清理（摘要）](#9-備份隔離與暫存清理摘要)
10. [版本管理、新專案導入與升級](#10-版本管理新專案導入與升級)
11. [母版現況：已完成／待辦／接續位置](#11-母版現況已完成待辦接續位置)
12. [權威文件索引](#12-權威文件索引)

---

## 1. 母版用途與適用範圍

### 用途

- 提供 **Agent 與開發者共用的工程入口**（[`AGENTS.md`](AGENTS.md)）。
- 固定 **本機／CI 共用的成熟工具檢查**（Ruff、format、Mypy、pytest＋branch coverage）。
- 定義 **工程驗證結果的四種狀態**、待驗證登記、獨立 Code Review、使用者驗收（UAT）與 Git 授權邊界。
- 提供備份／暫存產物分類，以及可重建暫存（Temp）的**管理與清理方案 B**。

### 適用

- 以 Python 3.11 + uv 起新專案，希望沿用同一套治理與品質門檻。
- 既有專案要 **Adoption（採用）** 母版某一 Tag／SHA 的規範與工具設定。

### 不適用／不自動繼承

- 不把母版的 `PASS`／Independent CR 結論當成消費專案已驗收。
- 不把 DEFERRED／EXPERIMENTAL Backlog 當成已完成能力。
- 不自動替 `stock_analysis`、`trading_report` 等消費專案宣告已升級（須各專案 Owner 另行授權）。

---

## 2. 技術棧與安裝

| 層面 | 選擇 |
|---|---|
| 語言 | Python **3.11**（`.python-version`、`requires-python`、CI 對齊） |
| 依賴 | `uv sync --locked --dev`；禁止另維護 `requirements.txt`／手動 venv 當權威 |
| 應用碼 | `src/`（示範應用在 `src/app/`） |
| 測試 | `tests/`；支援碼 `tests/support/` 同受 Mypy Strict |
| Hooks | `hooks/`（Cursor 敏感路徑輔助；**L3**，非正式唯一安全邊界） |
| CI | [`.github/workflows/pytest.yml`](.github/workflows/pytest.yml) |

### 安裝（本機）

```powershell
# 於專案根目錄
uv sync --locked --dev
```

### 正式品質檢查（逐項執行；不聚合）

```powershell
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy
uv run --locked pytest
```

每一項須獨立記錄：命令、exit code、輸出摘要，以及工程驗收狀態（`PASS`｜`FAIL`｜`PENDING`｜`N/A`）。
**本版不提供**自訂 Quality Gate／Overall PASS 聚合器。

缺規則、資料、環境或權限時標 `PENDING`，並登記 [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md)。

---

## 3. 系統目錄與文件分責

```text
python-engineering-template/
├── AGENTS.md                 # Agent 共同入口（禁令＋必讀索引）
├── README.md                 # 本檔：手冊／導覽／交接
├── STANDARDS_VERSION.md      # 母版規範版本與發布證據摘要
├── CHANGELOG.md              # 版本演進紀錄
├── pyproject.toml / uv.lock  # 依賴與工具設定權威
├── src/app/                  # 示範應用（非產品業務）
├── tests/                    # 測試
├── hooks/                    # Cursor 敏感 Hooks（L3 輔助）
├── .cursor/rules/            # Cursor Rules（精簡指針，非第二套規範）
├── .github/workflows/        # CI YAML（遠端行為以此為準）
└── docs/
    ├── DEVELOPMENT_WORKFLOW.md
    ├── CODING_STANDARDS.md
    ├── AGENT_INTEGRITY.md
    ├── VERIFICATION_PENDING.md
    ├── ENGINEERING_BACKLOG.md
    ├── KNOWN_LIMITATIONS.md
    ├── BACKUP_AND_ARTIFACT_POLICY.md
    ├── prd/PRD.md / spec/SPEC.md
    ├── test/TDD.md
    └── audit/                # 移植矩陣與驗收紀錄
```

| 文件 | 職責（一句話） |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Agent 入口、核心禁令、中文／README 長期要求 |
| [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) | 流程、角色、授權、CR／UAT／Merge、隔離與文件追溯 |
| [`docs/CODING_STANDARDS.md`](docs/CODING_STANDARDS.md) | 風格、Docstring、Ruff、Mypy、Coverage |
| [`docs/AGENT_INTEGRITY.md`](docs/AGENT_INTEGRITY.md) | 測試與驗收結果的如實記錄原則；工程驗證結果的四種狀態；禁止 Anti-gaming |
| [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md) | 持久化待驗證事項 |
| [`docs/ENGINEERING_BACKLOG.md`](docs/ENGINEERING_BACKLOG.md) | 延後／實驗性技術債（不得擅自啟動） |
| [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) | 已知限制（不得假裝已完成） |
| [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md) | 備份／產物分類；工作區辨識／用途分界／存取確認（§1.1）；Temp 任務目錄／產物命名（§3）；暫存環境的管理與清理方案 B（§7） |
| [`docs/test/TDD.md`](docs/test/TDD.md) | RED → GREEN → REFACTOR → REGRESSION |
| [`docs/prd/PRD.md`](docs/prd/PRD.md)／[`docs/spec/SPEC.md`](docs/spec/SPEC.md) | 產品需求／技術契約（新專案須重寫） |

---

## 4. 主要工程工具

| 工具 | 用途 | 層級 |
|---|---|---|
| **uv** | 環境與依賴鎖定 | 強制 |
| **Ruff** | Lint 與 format | L1 ENFORCED |
| **Mypy** | 靜態型別（`src/`、`hooks/`、`tests/support/`） | L1 ENFORCED |
| **pytest** | 單元／回歸；`src/app` branch coverage ≥ 80% | L1 ENFORCED |
| **GitHub Actions** | 遠端必要 Job（以 YAML 為準） | L1（遠端實跑） |
| **Cursor Hooks** | 敏感路徑輔助警示 | L3 ADVISORY |

成熟度分級摘要見 [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md)。

---

## 5. 完整開發流程

### 5.1 流程總覽

```mermaid
flowchart LR
  PRD[PRD / SPEC] --> TDD[TDD]
  TDD --> Local[本機成熟工具]
  Local --> Commit[Commit]
  Commit --> Push[Push]
  Push --> PR[Pull Request]
  PR --> CI[GitHub CI]
  CI --> CR[Independent Code Review]
  CR --> UAT[UAT／治理情境]
  UAT --> FA[Owner Final Acceptance]
  FA --> Merge[Merge]
  Merge --> MCI[master CI]
  MCI --> Close[Closeout]
  Close --> Arch[永久封存／INDEX]
  Arch --> TempClean[Temp 清理]
```

**三種「通過」不可互相取代：**

| 通過類型 | 代表什麼 | 不代表什麼 |
|---|---|---|
| 本機成熟工具通過 | 各工具 exit 0，各項可標 `PASS` | 不代表 CI、UAT、可自動 Merge |
| GitHub CI Success | YAML 必要 Job 皆過 | 不代表 UAT、不代表可自動 Merge |
| 人工 UAT | 使用者驗收並留證據 | 不因工具全綠自動成立 |

另：**Merge ≠ Closeout ≠ 永久封存 ≠ Temp 清理**。封存非每個 PR Merge 強制前置；未完成封存與 §7.3 核對前不得清理相關 Temp。

### 5.2 角色與責任（摘要）

| 角色 | 責任 |
|---|---|
| **Owner** | Final Acceptance、風險裁決、Commit／Push／PR／Merge／Tag **授權**、核發開發憑證、啟動 DEFERRED、指定備份／暫存根與可信管理／執行環境；高權限操作（封存／INDEX／復原／Temp 清理／高系統權限）於可信環境 |
| **Implementation Agent** | 依 TDD 實作；誠實標示四態；於**開發身分**授權下 Git（含 Workflow 變更之 Push／PR）；Closeout；證據至授權 Temp；提出清理清單 |
| **Independent CR Agent** | 非實作者審查；隔離驗證；報告與 Evidence Index／SHA-256；證據移交 Temp；未授權不得改碼或 Merge；獨立性不以 OS 帳號不同為唯一標準 |
| **Owner Archive Agent** | 永久封存、SHA-256／INDEX、§7 結案 Temp 清理與清理紀錄（**執行角色，非決策**） |
| **UAT 執行者** | 依範本做使用者場景驗收；產出進隔離路徑；不得寫正式資料路徑 |

細節見 [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §1.1／§2.12。Implementation／Independent CR **不得**自行結案 Temp 清理或寫私人 Backup。**不得**僅因改 CI YAML 就改切較高權限管理身分；亦**不得**為形式化角色分離增加不必要帳號切換。開發身分隔離目的為技術權限防護正式資料，**非**依工作名稱強制分配 OS 帳號。

### 5.3 各階段授權（強制）

| 動作 | Agent 預設 | 需要／邊界 |
|---|---|---|
| 修改任務範圍內程式／測試／文件 | 可 | 不得放寬門檻或契約 |
| Commit | **禁止** | Owner 明確授權 |
| Push／開 PR／Merge／Tag | **禁止** | Owner 明確授權 |
| Force Push／改寫遠端歷史 | **禁止** | **無例外** |
| 啟動 DEFERRED Backlog | **禁止** | Owner 明確授權 |
| 永久工程備份、正式驗收證據、歷史紀錄（含 Backup Root 歸檔證據、`BACKUP_INDEX`、歷史 FAIL） | **禁止刪除** | 強制保留；僅可依 Backup Policy 由 Owner／Owner Archive Agent 授權更新 INDEX 狀態欄。**不得**將 Owner 一般授權解讀為可解除此禁令 |
| 正式 Repository／工作區、共用 Cache（如 uv Cache）、其他專案路徑 | **禁止**搬移／刪除 | 不在方案 B 預授權範圍；受 Backup Policy §2／§6／§7.2 保護。**不得**以一般授權放寬既有強制禁令 |
| 例行清理可重建 Temp | **禁止**（Implementation／Independent CR） | 僅 **Owner** 或 **Owner Archive Agent**，且對象位於已核准 Temp Root、INDEX 標為可重建，Backup Policy §7.3 **全部**條件滿足。歷史／用途不明 Temp 須另列清單授權（§7.5）。方案 B **不得**覆蓋對 Backup／正式資料／共用 Cache／他專案之限制 |

### 5.4 驗收方式（本機）

1. 依 TDD：RED → GREEN → REFACTOR → REGRESSION（見 [`docs/test/TDD.md`](docs/test/TDD.md)）。
2. 逐項跑成熟工具，各記 exit code 與工程四態。
3. 遠端 CI 未跑或結果不明 → 該層標 `PENDING`（不得標 `PASS`）。
4. Independent CR 與 UAT 另走流程；本機綠燈 ≠ 正式產品驗收完成。

---

## 6. 測試與驗收狀態（自然中文）

權威定義見 [`docs/AGENT_INTEGRITY.md`](docs/AGENT_INTEGRITY.md)。此處只做導覽。

### 6.1 工程驗證結果的四種狀態

| 狀態 | 怎麼說 | 白話 |
|---|---|---|
| `PASS` | 通過 | 規則清楚、真的跑過、證據支持通過 |
| `FAIL` | 未通過 | 規則清楚、真的跑過、證據顯示不符合；**不得**改寫成通過或尚待驗證 |
| `PENDING` | 尚待驗證 | 缺規則／資料／環境／權限，或規範衝突致**當前**無法完成可信驗證 |
| `N/A` | 不適用 | 確定這項驗收不適用，且有書面依據 |

另有工具採用資訊 `NOT_ADOPTED`（尚未採用某工具）——**不是**上述四種狀態之一，也**不能**直接當成 `N/A`。

**`PENDING` 適用區分（強制）：**

- 規範衝突導致**當前**驗證無法完成 → 可依既有規範列 `PENDING`。
- 已完成的**歷史**驗收結果 → **不得**擅自覆寫。
- README 文字不一致 → 先列**待確認事項**，不得擅自改變正式驗收狀態。
- 已證實的 `FAIL` → **不得**以 `PENDING` 掩蓋。

### 6.2 其他狀態空間（勿混用）

| 空間 | 合法結論（摘要） |
|---|---|
| Code Review | `PASS`／`PASS WITH NOTES`／`FAIL` |
| Backlog | `PROPOSED`／`EXPERIMENTAL`／`DEFERRED`／… |
| Hooks `detection_status` | 程式契約字串（不得拿來當工程驗證結果的四種狀態） |

### 6.3 禁止以不正當方式讓測試或驗收通過（Anti-gaming）

例如：虛構綠燈、弱化斷言、用合成測資冒充正式 UAT、把 `PENDING` 悄悄改成 `PASS`、或自製 Overall PASS 聚合器掩蓋缺檢。完整清單見 Integrity §3。

### 6.4 待驗證事項

條件不足時登記 [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md)，優先完成已具備條件的工作；**不**因單一 `PENDING` 停掉其餘可做事項。

---

## 7. Git 操作與 Commit Message

### 7.1 操作原則

- 僅在 Owner **明確授權**時 Commit；Push／PR／Merge／Tag 另行授權。
- **禁止** Force Push 或改寫遠端歷史。
- 合併後應核對 SHA、PR、預設分支與 CI 證據（見 Workflow §2.9／§2.11）。

### 7.2 Commit Message 規範（強制）

格式：**英文類別＋全形冒號＋繁體中文描述**。

| 類別 | 用途 |
|---|---|
| `add` | 新增功能或能力 |
| `fix` | 修正缺陷 |
| `restruct` | 重構（行為不變的結構調整） |
| `test` | 測試相關 |
| `doc` | 文件相關 |

範例：

```text
add：支援 Markdown 條列解析為卡片
fix：分頁超出範圍時回傳空清單並提示
restruct：將分頁邏輯抽成 paginator 模組
test：補齊混中英與空文件案例
doc：建立品質開發流程主文件
```

類別僅限上表五種；描述宜精簡具體（約 10～30 字）。權威指針：`.cursor/rules/commit-rule.mdc` 與 Workflow。

---

## 8. 中文品質與 README 維護

長期要求已納入 [`AGENTS.md`](AGENTS.md)；摘要如下：

1. 使用自然、流暢、符合台灣用語的繁體中文；避免英文逐字直譯。
2. 必要時寫「自然中文（English Term）」；區分通用術語與母版制度名稱。
3. 適用於 GUI、CLI、確認訊息、README、手冊、架構說明、工程報告、待辦與 UAT 指南。
4. 於適當時機更新本 README，使功能、進度、待辦、版本基準與接續位置與實際一致；階段性結案、永久封存及 Temp 清理時避免明顯過時狀態。以閱讀便利、正確性與維護成本為原則；不強制固定頻率／格式／檢查清單；不另建 README 專用流程，亦不為個別狀態變更反覆開 Closeout PR。
5. README **不**取代權威文件；文字不一致先列待確認，**不得**擅自變更正式驗收狀態或覆寫歷史結果。

---

## 9. 備份、隔離與暫存清理（摘要）

權威全文：[`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md)。隔離矩陣：Workflow §2.10。

| 主題 | 要點 |
|---|---|
| 唯一根 | Owner 指定**唯一**永久備份根與暫存根；Agent 不得擅自另建永久備份根 |
| 長期授權 Temp 工作區 | Temp Root 下可設長期工作區；各專案專案子目錄再依任務建子目錄；免每次重申請目錄權限 |
| 工作區辨識／存取確認（§1.1） | 辨識身分／Repo／授權範圍；Temp Root ≠ 可寫入工作區；優先重用授權 Workspace；工具暫存 ≠ 正式移交；Access Denied 分層處置（權威全文見 Backup Policy **§1.1**；執行階段見 Workflow §2.9.2） |
| 任務目錄／產物命名（§3） | 新任務目錄：`YYYYMMDD_任務識別_任務名稱`；檔案原則扁平：`YYYYMMDD_序號或階段_用途.ext`；僅必要時建子目錄；Temp 根／任務 README 僅導覽；歷史目錄不強制改名。權威全文見 Backup Policy **§3** |
| 永久 vs 可重建 | Backup／正式 repo／共用 Cache／他專案 ≠ 可重建 Temp |
| 證據移交 | Implementation／Independent CR → 授權 Temp；Owner／Owner Archive Agent → Backup＋`BACKUP_INDEX` |
| 暫存環境的管理與清理方案 B | 僅當 §7.3 **全部**條件滿足時，由 **Owner** 或 **Owner Archive Agent** 對已登錄可重建 Temp 例行清理；Impl／ICR 只交清理清單 |
| 集中封存 | 封存非每個 PR Merge 強制前置；可 Merge 後集中；未封存與 INDEX 核對前不得清相關 Temp |
| 歷史 Temp | 須另列清單並經 Owner 授權；核准方案 B ≠ 核准清歷史 |
| 隔離 | 依風險選擇；Worktree／Clone ≠ OS 沙箱；禁未授權碰正式 DB／正式資料路徑 |
| 清理紀錄 | 寫入 Backup（不得只留在即將刪除的 Temp） |

---

## 10. 版本管理、新專案導入與升級

### 10.1 母版版本

| 識別 | 說明 |
|---|---|
| 文件字串 `1.2.0-template` | 規範內容版本（見 `STANDARDS_VERSION.md`；不因日後另打 Tag 而改此欄） |
| Git Tag `v1.2.0` | 正式發布錨點 |
| Adoption | 消費專案各自授權採用的 Tag／SHA，並更新交叉引用 |

相容增補與 Adoption 建議順序見 [`STANDARDS_VERSION.md`](STANDARDS_VERSION.md)（Template → 建議先 stock_analysis → trading_report 另授）。**本輪不修改**消費專案、不自行發布新版。

### 10.2 從本母版建立新專案

1. 保留母版來源與版本資訊（上表／`STANDARDS_VERSION.md`）。
2. **重新**撰寫本專案的 `docs/prd/PRD.md` 與 `docs/spec/SPEC.md`。
3. **重新**建立本專案的 TDD 狀態、Independent CR／UAT 與驗收證據；**不得**繼承母版 PASS。
4. `uv sync --locked --dev` 後再跑成熟工具檢查。
5. Backlog 的 DEFERRED／EXPERIMENTAL 須另獲 Owner 授權才可啟動。
6. 不需要 Cursor Hooks 時，可由 Owner 停用 `.cursor/hooks.json`；使用前須先 `uv sync`。
7. 沿用或擴充 `VERIFICATION_PENDING.md` 範式；產品專屬清單優先既有文件。

### 10.3 既有專案升級（Adoption）

1. Owner 選定要採用的母版 Tag／SHA。
2. 對照 Workflow／Integrity／Coding Standards／Backup Policy 差異，收斂 Local Amendment，避免雙權威。
3. 更新消費專案的 Adopted 版本紀錄與交叉引用。
4. 重跑該專案自身驗收；母版綠燈 ≠ 消費專案已驗收。
5. 未完成 Adoption 前，已 pin 舊版（如 `1.1.0-template`）者可維持 pin。

---

## 11. 母版現況：已完成／待辦／接續位置

> 以下為交接導覽；正式證據以 `STANDARDS_VERSION.md`、`CHANGELOG.md`、`VERIFICATION_PENDING.md`、`ENGINEERING_BACKLOG.md` 及 Owner Acceptance 報告為準。
> **Temp 任務目錄／產物命名（Backup Policy §3）**：**自該文件變更正式合併進入預設分支後生效**，適用於合併後**新增**之工程產物；合併前不得提前適用為正式契約。歷史目錄不強制遷移。

### 11.1 已完成（母版 1.2 治理主線）

- 工程驗證結果的四種狀態、待驗證登記、風險導向隔離、文件／SHA 追溯、暫存環境的管理與清理方案 B。
- Independent CR／Owner Final Acceptance（2026-12-03）；Merge 與 master CI 證據已登錄。
- 正式 Tag／Release **`v1.2.0`**（peeled `0d854731875fd058874e884b0bc94b7561ef0fcb`；**≠** 後續治理／CI pin master tip）。
- 遠端 CI 實跑結案（VP-001 **PASS**）；Independent CR 閉環（VP-004 **PASS**）。
- 共通資安治理（PR #7）：Owner Final Acceptance 後已 **MERGED**；master CI SUCCESS（見 §11.4）。
- 角色分工與證據封存清理規範（PR #8）：Owner Final Acceptance 後已 **MERGED**；master CI SUCCESS（見 §11.4）。
- PR #7／#8 Closeout 文件追溯（PR #9）：已 **MERGED**（見 §11.4）。
- CI Actions 完整 Commit SHA pin（PR #10）及 Closeout 追溯（PR #11）：已 **MERGED**；歷史 tip `2c21753…`／CI `49282126799` SUCCESS（見 §11.4）。
- Temp 任務目錄／產物命名（PR #12）與帳號／憑證分工（PR #13）：已 **MERGED**（見 §11.4）。
- Actions Runtime（PR #14）與 NOTE-ICR-02 文件同步（PR #15）：`actions/checkout` v5.1.0（Node.js 24）；NOTE-ICR-02 **CLOSED**（見 §11.4）。
- Governance Refinement P0／P1（PR #17）：Independent CR **PASS WITH NOTES**；Owner Final Acceptance **ACCEPTED**；CR-01 **ACCEPTED**；已 **MERGED**；master CI `49494951032` SUCCESS（見 §11.4）。
- Workspace Governance WS-01～WS-08（PR #19）：Independent CR **PASS WITH NOTES**；Owner Final Acceptance **ACCEPTED**；F-ICR-19-01～03 **ACCEPTED**；已 **MERGED**；master tip `c72db8b…`；master CI `49526097731` SUCCESS（見 §11.4）。
- VP-006：**PASS**（Owner 正式裁定；歷史缺件已接受；見 `VERIFICATION_PENDING` Stage H）。
- Owner 本機永久封存／BACKUP_INDEX：歷史批次見既有；PR #19 永久封存仍 **PENDING**（待 billh；不得提前宣稱完成）。

### 11.2 仍待驗證／已知限制（摘要）

| ID／項目 | 狀態 | 說明 |
|---|---|---|
| VP-002-D | `PENDING` | Evidence Manifest 外部消費者相容（不得以 A／B／C 或 CI 綠燈推論）；**暫停追加** |
| VP-003 | `PENDING` | Runtime allow／deny 已有證據（prompt＋合成 beforeReadFile）；**Runtime fail-open 仍缺**（方案 C 另授或風險接受）；非正式 Independent CR |
| VP-006 | **PASS** | Owner 正式裁定（Stage H）；接受歷史缺件限制；**≠** Full Restore；不放寬未來證據保存／§7.3 |
| PR #19 永久封存 | `PENDING` | 待 billh；工程主線已 CLOSED ≠ 永久封存完成 |
| ENG-001～004 等 | DEFERRED | 自訂 Quality Gate／聚合器等；不得擅自重啟 |
| ENG-007／Hooks | EXPERIMENTAL／L3 | 非正式完整安全邊界 |
| Python | 僅 3.11 | 未驗證其他版本 |
| Node.js 20 deprecation（Actions） | **CLOSED（NOTE-ICR-02）** | 歷史：PR #10 之 `checkout@11d5960a…`（v4.4.0／Node 20）曾出現 deprecation annotation（當時 OPEN／不阻擋 #10）。已於 PR #14 升級 `checkout@fbc6f399…`（v5.1.0／Node 24）；Merge `db31470…`；master CI `49325439269` SUCCESS；annotations 0、logs 未再出現 Node 20 deprecation |
| B10 殘留 `.pytest_cache` | `PENDING` | Owner 清理 **PARTIAL PASS**（6／8 目錄完整清理）；兩處 pytest_cache 待後續處理 |
| B12 | 待另行授權 | Owner 最終驗收報告列為待另授；本輪不啟動 |

### 11.3 下一次接續位置（建議）

1. Temp 任務目錄／產物命名（Backup Policy §3）**自正式合併後生效**，適用合併後新增工程產物；歷史目錄不強制遷移；下游 Adoption 另授權。
2. B10 殘留兩處 `.pytest_cache`：依 Owner 後續裁示處理（`PENDING`）。
3. B12：待 Owner 另行授權（本輪不啟動）。
4. NOTE-ICR-02／Node.js 20 deprecation：**CLOSED**（PR #14／#15；見 §11.4）；後續若 Actions Runtime 再變動另案處理。
5. VP-003：Owner 裁決 Runtime fail-open（方案 C／風險接受）或 Independent CR；VP-002-D 維持 **PENDING**（暫停追加）；既有 Findings／DEFERRED 不啟動。
6. VP-006：**PASS**（已結案）；後續勿因歷史缺件接受而放寬證據保存；Temp 清理僅在 §7.3 全滿時由 Owner／Archive Agent 執行。
7. PR #19 永久封存／BACKUP_INDEX：待 billh 另授執行。
8. 正式新版 Tag／Release／下游 Adoption 另授權；本母版 Agent 不逕改他庫。

### 11.4 Closeout 與工程進度（實際）

| 項目 | 狀態 |
|---|---|
| 正式 Release Tag `v1.2.0`（peeled） | `0d854731875fd058874e884b0bc94b7561ef0fcb`（Tag Object `65439cee…`）— **發布基準**；≠ 後續 master tip |
| 已驗收治理基準（PR #19 Merge） | `c72db8bb8482a27b96002459dae2ad349b4bb47e`（含 #7～#19；**不是**新版 Tag／Release；**≠** 後續純文件維護 Commit／即時 HEAD） |
| 已驗收基準之 master CI | Run [`49526097731`](https://github.com/poyu88/python-engineering-template/actions/runs/49526097731) SUCCESS |
| 後續純文件維護 | 治理基準固定指向上列 Merge SHA；**不**因本文件同步／Closeout PR 再開 PR 回寫自身 SHA |
| 歷史已驗收 tip（PR #17） | `92e71539a5deb22cb5ad0ef31e3c03dca8fe2291`；master CI [`49494951032`](https://github.com/poyu88/python-engineering-template/actions/runs/49494951032) SUCCESS（追溯保留） |
| 歷史已驗收 tip（PR #15） | `85fcb9e42f7d824a2639ab80bc99530dd7cf7dd1`；master CI [`49327677813`](https://github.com/poyu88/python-engineering-template/actions/runs/49327677813) SUCCESS（追溯保留） |
| 歷史已驗收 tip（PR #14） | `db314709588d72caaaba574d8d12f4c6ee6ca44e`；master CI [`49325439269`](https://github.com/poyu88/python-engineering-template/actions/runs/49325439269) SUCCESS（追溯保留） |
| 歷史已驗收 tip（PR #11） | `2c2175396930ca07bf8a38fbd3da7a706fb64979`；當時 master CI [`49282126799`](https://github.com/poyu88/python-engineering-template/actions/runs/49282126799) SUCCESS（追溯保留） |
| PR #6 文件變更 | 已合併於 master |
| PR #7 資安政策 Accepted Candidate | `7f4a332d29e49d31a5838ffefa7e409eee36a9b7`；Independent CR PASS WITH NOTES；F-ICR-01～03 **ACCEPTED／OPEN** |
| PR #7 Merge／master CI | Merge Commit `4e54013c2b5893f3f529f6749bf6079950f3a149`；Run `49236745788` SUCCESS |
| PR #8 角色分工 Accepted Candidate | `7d8a28189ac8a20a48e1eb67c4deee0d6de87ac3`；Independent CR **PASS WITH NOTES**；Owner Final Acceptance **已接受** |
| PR #8 Reviewed／CI Head | Candidate＝CI headSha；PR CI Run `49237805415` SUCCESS |
| PR #8 Merge | Merge Commit `56ba26793486a3f7df9a14da334c4eadd210b1fa`（parents：`4e54013…`＋`7d8a281…`；非 squash／rebase） |
| PR #8 master CI | Run `49240334586` SUCCESS（headSha＝`56ba267…`）；ruff／mypy／pytest 皆 SUCCESS |
| PR #9 Closeout（#7／#8 文件追溯） | **MERGED**；Merge Commit `995413c5043f7bbe35d0c305511d857be5744023`；master CI Run `49241540642` SUCCESS；Candidate／Head `38852d38b2d33496e51991445867c3afda6c1bb9` |
| PR #9 歷史接續修正 | 前一版曾將 tip 停在 `56ba267…`；PR #9 Merge 後 tip＝`995413c…`（歷史保留） |
| F-ICR-RS-01 | **CLOSED（文件同步）**；原始 Finding 歷史保留於 ICR 報告 |
| PR #10 Accepted Candidate | `52e335f649373d127ca6737df1ea9c1cb01c5bbe`；僅 `.github/workflows/pytest.yml` pin `actions/checkout` 完整 SHA |
| Trusted Ref Creation | Owner 以 API 建立遠端 `refs/heads/ci/pin-action-sha` → 既有 Candidate SHA（非重造 commit；非 force） |
| PR #10 Independent CR | **PASS WITH NOTES**；NOTE-ICR-01／02 **ACCEPTED**（當時 02＝OPEN／另案；02 後經 PR #14 **CLOSED**） |
| PR #10 Owner Final Acceptance | **APPROVED**；產品 UAT **N/A** |
| PR #10 PR CI | Run `49274851432` SUCCESS（headSha＝Candidate） |
| PR #10 Merge | Merge Commit `d890eba38a7ffc32eda87efa737888ac7d9dabf9`（parents：`995413c…`＋`52e335f…`；Merge Commit 方式） |
| PR #10 master CI | Run `49278616258` SUCCESS（headSha＝Merge） |
| PR #11 Closeout（PR #10 追溯） | **MERGED**；Merge Commit `2c2175396930ca07bf8a38fbd3da7a706fb64979`；Closeout 文件 Commit `3224fa8…` |
| Owner 封存／清理批次（B01～B12；依 Acceptance 報告） | B01～B03 **CLOSED**；B04／B05 母版本身 **N/A**（產品 P8a 要求不變）；B06～B09 **PASS**；B10 **PARTIAL PASS**；B11 **PASS WITH NOTES／CLOSED**；B12 待另行授權 |
| 永久封存 | **338** 檔（225 新增、113 去重）；私人 `BACKUP_INDEX` **已更新**（Owner 本機；本輪未存取 Backup） |
| 實際抽樣復原 | **13／13 PASS**（抽樣；**非**全量復原） |
| Temp 清理 | 6／8 目錄完整清理；兩處 `.pytest_cache` **PENDING**；額外建立之 Owner 專用 venv **已移除** |
| NOTE／Finding 維持 | NOTE-ICR-01 **ACCEPTED**；NOTE-ICR-02 **CLOSED**（PR #14／#15）；F-ICR-01～03 **ACCEPTED／OPEN**；F-ICR-RS-01 **CLOSED**；F-ICR-19-01～03 **ACCEPTED**；VP-001／004／005／006 **PASS**；VP-002-D／VP-003 **PENDING**；既有 DEFERRED 不啟動 |
| PR #12 Temp 命名 §3 | **MERGED**；Merge `0bb512b1199e77a114def5e9bd6b7f62406becc2`；master CI [`49302144408`](https://github.com/poyu88/python-engineering-template/actions/runs/49302144408) SUCCESS |
| PR #13 帳號／憑證分工 | **MERGED**；Merge `8df9866db89a68da08b4077fe8102225d519d414`；master CI [`49314441736`](https://github.com/poyu88/python-engineering-template/actions/runs/49314441736) SUCCESS |
| PR #14 Runtime（checkout v5.1.0） | **MERGED**；Accepted／Integration Head `e845085665769ae12445f8ae84bdb2d885a2a8b0`（原始 Candidate `ade139c…` 保留）；Independent CR **PASS WITH NOTES**；Owner Final Acceptance **APPROVED** |
| PR #14 Merge | Merge Commit `db314709588d72caaaba574d8d12f4c6ee6ca44e`（parents：`8df9866…`＋`e845085…`；Merge Commit 方式） |
| PR #14 master CI | Run [`49325439269`](https://github.com/poyu88/python-engineering-template/actions/runs/49325439269) SUCCESS（headSha＝Merge）；ruff／mypy／pytest 皆 SUCCESS；annotations 0；Node.js 20 deprecation **未再出現**；`actions/checkout@fbc6f399…`（v5.1.0／Node.js 24） |
| PR #15 NOTE-ICR-02 文件 | **MERGED**；Candidate `00e881bedc8840948375eadde2c53cdbab3a843d`；Merge `85fcb9e42f7d824a2639ab80bc99530dd7cf7dd1`；master CI [`49327677813`](https://github.com/poyu88/python-engineering-template/actions/runs/49327677813) SUCCESS |
| NOTE-ICR-02 | **CLOSED**（PR #14 Runtime＋PR #15 文件；見上列） |
| PR #16 Post PR#15 整合 | **MERGED**；Merge `8d69dfaaa9cb22542f019293714e2997134ddea8`（PR #17 Base） |
| PR #17 Governance Candidate | `84ef3ca2c41cc21c0da247ed544cc0c75502efb4`；Candidate CI [`49493502452`](https://github.com/poyu88/python-engineering-template/actions/runs/49493502452) SUCCESS |
| PR #17 Reviewed Head | `8b0780a49ebcf087c08534dabd048a81d43cd83f`；Reviewed CI [`49493841695`](https://github.com/poyu88/python-engineering-template/actions/runs/49493841695) SUCCESS |
| PR #17 Independent CR／Acceptance | **PASS WITH NOTES**／**ACCEPTED**；CR-01 **ACCEPTED**（非阻擋）；P0／P1 **PASS** |
| PR #17 Merge | Merge Commit `92e71539a5deb22cb5ad0ef31e3c03dca8fe2291`（parents：`8d69dfa…`＋`8b0780a…`） |
| PR #17 master CI | Run [`49494951032`](https://github.com/poyu88/python-engineering-template/actions/runs/49494951032) SUCCESS（headSha＝Merge） |
| VP-005／VP-006 | VP-005 **PASS**；VP-006 **PASS**（Owner 裁定；歷史缺件已接受；見 Stage H） |
| PR #17 部分封存／清理 | INDEX Session 已追加（歷史）；VP-006 其後由 Owner 裁定 PASS；Full Restore **未**宣稱 |
| PR #19 Workspace Governance | Candidate `64b882b…`；PR CI `49511805141` SUCCESS；ICR **PASS WITH NOTES**；Owner Acceptance **ACCEPTED**；Merge `c72db8b…`；master CI `49526097731` SUCCESS；WS-01～WS-08 **PASS** |
| PR #19 永久封存 | **PENDING**（待 billh；不得提前宣稱完成） |
| 正式新版 Tag／Release／下游 Adoption | **尚未完成**（`v1.2.0` 仍為正式發布基準） |
| Temp 命名規範（§3）／工作區 §1.1 | §3 自既有合併後生效；Backup **§1.1** 自 PR #19 合併後生效（適用後續新增產物／作業；歷史不強制遷移） |

---

## 12. 權威文件索引

| 主題 | 權威路徑 |
|---|---|
| Agent 入口／禁令／中文與 README 要求 | [`AGENTS.md`](AGENTS.md) |
| 開發流程／授權／CR／UAT／隔離 | [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) |
| 資安政策 | [`docs/SECURITY_POLICY.md`](docs/SECURITY_POLICY.md) |
| 編碼標準 | [`docs/CODING_STANDARDS.md`](docs/CODING_STANDARDS.md) |
| 如實記錄原則／四種狀態／Anti-gaming | [`docs/AGENT_INTEGRITY.md`](docs/AGENT_INTEGRITY.md) |
| 待驗證登記 | [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md) |
| 技術債 | [`docs/ENGINEERING_BACKLOG.md`](docs/ENGINEERING_BACKLOG.md) |
| 已知限制 | [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) |
| 備份／Temp 命名（§3）／暫存清理方案 B（§7） | [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md) |
| TDD | [`docs/test/TDD.md`](docs/test/TDD.md) |
| 規範版本與發布證據 | [`STANDARDS_VERSION.md`](STANDARDS_VERSION.md) |
| 變更紀錄 | [`CHANGELOG.md`](CHANGELOG.md) |
| CI 行為 | [`.github/workflows/pytest.yml`](.github/workflows/pytest.yml) |
| 依賴 | `pyproject.toml`／`uv.lock` |
