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
| [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md) | 備份／產物分類；暫存環境的管理與清理方案 B（§7） |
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
| **Owner** | Final Acceptance、風險裁決、Commit／Push／PR／Merge／Tag 授權、啟動 DEFERRED、指定備份／暫存根與可信環境 |
| **Implementation Agent** | 依 TDD 實作；誠實標示四態；授權下 Git；Closeout（含封存／清理狀態）；證據輸出至授權 Temp；提出清理清單 |
| **Independent CR Agent** | 非實作者審查；隔離驗證；報告與 Evidence Index／SHA-256；證據移交 Temp；未授權不得改碼或 Merge |
| **Owner Archive Agent** | 永久封存、SHA-256／INDEX、§7 結案 Temp 清理與清理紀錄（**執行角色，非決策**） |
| **UAT 執行者** | 依範本做使用者場景驗收；產出進隔離路徑；不得寫正式資料路徑 |

細節見 [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §1.1／§2.12。Implementation／Independent CR **不得**自行結案 Temp 清理或寫私人 Backup。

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
4. 重要功能完成、正式結案、架構變更、階段交接時，核對並更新本 README 的功能、進度、待辦與接續位置。
5. README **不**取代權威文件；文字不一致先列待確認，**不得**擅自變更正式驗收狀態或覆寫歷史結果。

---

## 9. 備份、隔離與暫存清理（摘要）

權威全文：[`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md)。隔離矩陣：Workflow §2.10。

| 主題 | 要點 |
|---|---|
| 唯一根 | Owner 指定**唯一**永久備份根與暫存根；Agent 不得擅自另建永久備份根 |
| 長期授權 Temp 工作區 | Temp Root 下可設長期工作區；各專案專案子目錄再依任務建子目錄；免每次重申請目錄權限 |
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

> 以下為交接導覽；正式證據以 `STANDARDS_VERSION.md`、`CHANGELOG.md`、`VERIFICATION_PENDING.md`、`ENGINEERING_BACKLOG.md` 為準。

### 11.1 已完成（母版 1.2 治理主線）

- 工程驗證結果的四種狀態、待驗證登記、風險導向隔離、文件／SHA 追溯、暫存環境的管理與清理方案 B。
- Independent CR／Owner Final Acceptance（2026-12-03）；Merge 與 master CI 證據已登錄。
- 正式 Tag／Release **`v1.2.0`**（peeled `0d854731875fd058874e884b0bc94b7561ef0fcb`；**≠** 後續治理／CI pin master tip）。
- 遠端 CI 實跑結案（VP-001 **PASS**）；Independent CR 閉環（VP-004 **PASS**）。
- 共通資安治理（PR #7）：Owner Final Acceptance 後已 **MERGED**；master CI SUCCESS（見 §11.4）。
- 角色分工與證據封存清理規範（PR #8）：Owner Final Acceptance 後已 **MERGED**；master CI SUCCESS（見 §11.4）。
- PR #7／#8 Closeout 文件追溯（PR #9）：已 **MERGED**；Merge Commit `995413c5043f7bbe35d0c305511d857be5744023`（見 §11.4；修正歷史接續）。
- CI Actions 完整 Commit SHA pin（PR #10）：Owner Final Acceptance 後已 **MERGED**；master CI SUCCESS（見 §11.4）。

### 11.2 仍待驗證／已知限制（摘要）

| ID／項目 | 狀態 | 說明 |
|---|---|---|
| VP-002-D | `PENDING` | Evidence Manifest 外部消費者相容（不得以 A／B／C 或 CI 綠燈推論）；**暫停追加** |
| VP-003 | `PENDING` | Cursor IDE runtime 下敏感 Hooks 行為（CLI 契約 ≠ runtime）；**暫停追加** |
| ENG-001～004 等 | DEFERRED | 自訂 Quality Gate／聚合器等；不得擅自重啟 |
| ENG-007／Hooks | EXPERIMENTAL／L3 | 非正式完整安全邊界 |
| Python | 僅 3.11 | 未驗證其他版本 |
| Node.js 20 deprecation（Actions） | OPEN（NOTE-ICR-02） | pinned `actions/checkout@11d5960a…`（v4.4.0）於 CI 出現 Node 20→24 強制執行 annotation；**不阻擋** PR #10 Merge；另案處理，本輪不升級 Actions／Runtime |
| PR #7～#10 永久封存與 Temp 清理 | `PENDING` | 待 Owner／Owner Archive Agent；未完成前相關 Temp 不清理 |

### 11.3 下一次接續位置（建議）

1. Owner 核對本 Closeout 文件 PR（合併另授權；**不得**直接 Push master）。
2. PR #7～#10 永久證據封存、私人 `BACKUP_INDEX` 更新與相關 Temp 清理：待 Owner／Owner Archive Agent（**PENDING**；非 Merge 阻擋項）。
3. NOTE-ICR-02／Node.js 20 deprecation：另案處理；本輪不升級 Actions 或 Node Runtime。
4. 待驗證事項依 [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md) 繼續（VP-002-D／VP-003 **PENDING**、暫停追加）；既有 DEFERRED 不啟動。
5. 正式新版 Tag／Release／下游 Adoption 另授權；本母版 Agent 不逕改他庫。

### 11.4 Closeout 與工程進度（實際）

| 項目 | 狀態 |
|---|---|
| 正式 Release Tag `v1.2.0`（peeled） | `0d854731875fd058874e884b0bc94b7561ef0fcb`（Tag Object `65439cee…`）— **發布基準**；≠ 後續 master tip |
| 已驗收 master tip（PR #10 Merge；本 Closeout Base） | `d890eba38a7ffc32eda87efa737888ac7d9dabf9`（**不**在本文件 Commit 預填自身 SHA） |
| PR #6 文件變更 | 已合併於 master |
| PR #7 資安政策 Accepted Candidate | `7f4a332d29e49d31a5838ffefa7e409eee36a9b7`；Independent CR PASS WITH NOTES；F-ICR-01～03 **ACCEPTED／OPEN** |
| PR #7 Merge／master CI | Merge Commit `4e54013c2b5893f3f529f6749bf6079950f3a149`；Run `49236745788` SUCCESS |
| PR #8 角色分工 Accepted Candidate | `7d8a28189ac8a20a48e1eb67c4deee0d6de87ac3`；Independent CR **PASS WITH NOTES**；Owner Final Acceptance **已接受** |
| PR #8 Reviewed／CI Head | Candidate＝CI headSha；PR CI Run `49237805415` SUCCESS |
| PR #8 Merge | Merge Commit `56ba26793486a3f7df9a14da334c4eadd210b1fa`（parents：`4e54013…`＋`7d8a281…`；非 squash／rebase） |
| PR #8 master CI | Run `49240334586` SUCCESS（headSha＝`56ba267…`）；ruff／mypy／pytest 皆 SUCCESS |
| PR #9 Closeout（#7／#8 文件追溯） | **MERGED**；Merge Commit `995413c5043f7bbe35d0c305511d857be5744023`；master CI Run `49241540642` SUCCESS；Candidate／Head `38852d38b2d33496e51991445867c3afda6c1bb9` |
| PR #9 歷史接續修正 | 前一版 §11.4 曾將「最新 master tip」停在 `56ba267…`（僅 PR #8 Merge）；**實際**於 PR #9 Merge 後 tip＝`995413c…`。本節補登 PR #9，避免接續斷層 |
| F-ICR-RS-01 | **CLOSED（文件同步）**；原始 Finding 歷史保留於 ICR 報告 |
| PR #10 Accepted Candidate | `52e335f649373d127ca6737df1ea9c1cb01c5bbe`；僅 `.github/workflows/pytest.yml` pin `actions/checkout` 完整 SHA |
| Trusted Ref Creation | Owner 以 API 建立遠端 `refs/heads/ci/pin-action-sha` → 既有 Candidate SHA（非重造 commit；非 force） |
| PR #10 Independent CR | **PASS WITH NOTES**；NOTE-ICR-01／02 **ACCEPTED**（02＝OPEN／另案） |
| PR #10 Owner Final Acceptance | **APPROVED**；產品 UAT **N/A** |
| PR #10 PR CI | Run `49274851432` SUCCESS（headSha＝Candidate） |
| PR #10 Merge | Merge Commit `d890eba38a7ffc32eda87efa737888ac7d9dabf9`（parents：`995413c…`＋`52e335f…`；Merge Commit 方式） |
| PR #10 master CI | Run `49278616258` SUCCESS（headSha＝Merge） |
| NOTE／Finding 維持 | NOTE-ICR-01 **ACCEPTED**；NOTE-ICR-02 **ACCEPTED／OPEN**；F-ICR-01～03 **ACCEPTED／OPEN**；F-ICR-RS-01 **CLOSED**；VP-001／004 **PASS**；VP-002-D／003 **PENDING**（暫停追加） |
| 永久封存（含 PR #10 ICR／Acceptance／Merge／CI） | **PENDING**（待 Owner Archive Agent） |
| 私人 BACKUP_INDEX 更新 | **PENDING** |
| 暫存清理 | **PENDING**（須封存與 §7.3 核對後；本輪未清理） |
| 正式新版 Tag／Release／下游 Adoption | **尚未完成**（`v1.2.0` 仍為正式發布基準） |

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
| 備份與暫存環境的管理與清理方案 B | [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md) |
| TDD | [`docs/test/TDD.md`](docs/test/TDD.md) |
| 規範版本與發布證據 | [`STANDARDS_VERSION.md`](STANDARDS_VERSION.md) |
| 變更紀錄 | [`CHANGELOG.md`](CHANGELOG.md) |
| CI 行為 | [`.github/workflows/pytest.yml`](.github/workflows/pytest.yml) |
| 依賴 | `pyproject.toml`／`uv.lock` |
