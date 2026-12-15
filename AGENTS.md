# AGENTS.md — 所有 Agent 的共同入口

本檔是跨 Agent 的**精簡入口**，不是第二套完整規範。細節以各唯一權威來源為準。

## 開發前必讀

依任務至少閱讀：

| 需求 | 權威文件 |
|---|---|
| 流程／權限／Code Review／使用者驗收（UAT）／合併／隔離 | [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) |
| 風格／Docstring／Ruff／Mypy | [`docs/CODING_STANDARDS.md`](docs/CODING_STANDARDS.md) |
| 測試驅動開發（TDD）方法 | [`docs/test/TDD.md`](docs/test/TDD.md) |
| 測試與驗收結果的如實記錄原則、工程驗證結果的四種狀態、禁止以不正當方式讓測試或驗收通過 | [`docs/AGENT_INTEGRITY.md`](docs/AGENT_INTEGRITY.md) |
| 待驗證事項登記 | [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md) |
| 技術債／成熟度 | [`docs/ENGINEERING_BACKLOG.md`](docs/ENGINEERING_BACKLOG.md)、[`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) |
| 備份／產物分類／工作區辨識與存取確認／Temp 任務目錄與產物命名／暫存環境的管理與清理方案 B | [`docs/BACKUP_AND_ARTIFACT_POLICY.md`](docs/BACKUP_AND_ARTIFACT_POLICY.md)（**§1.1** 工作區辨識／用途分界／存取確認；§3 命名權威；§7 清理唯一權威；結案例行清理由 Owner 或 Owner Archive Agent 執行） |
| 正式角色與證據移交 | [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §1.1／§2.7.1／§2.12 |
| 資安政策（機密／憑證／威脅類別／事件） | [`docs/SECURITY_POLICY.md`](docs/SECURITY_POLICY.md) |
| 風險導向隔離／三層隔離／執行階段路徑確認／文件與 SHA 追溯 | [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §2.9.1／§2.9.2／§2.10／§2.10.1／§2.11 |
| 執行身分／可信管理環境／ICR 獨立性 | [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §1.1／§2.7；[`docs/SECURITY_POLICY.md`](docs/SECURITY_POLICY.md) REQ-P5a |
| 產品需求 | [`docs/prd/PRD.md`](docs/prd/PRD.md) |
| 技術契約 | [`docs/spec/SPEC.md`](docs/spec/SPEC.md) |
| 工具與依賴 | `pyproject.toml`／`uv.lock` |
| CI 實際行為 | [`.github/workflows/pytest.yml`](.github/workflows/pytest.yml) |
| 規範版本 | [`STANDARDS_VERSION.md`](STANDARDS_VERSION.md) |
| 母版導覽／交接入口 | [`README.md`](README.md)（導覽用；不取代上表權威文件） |

Cursor Rules（`.cursor/rules/*.mdc`）與 [`BUGBOT.md`](.cursor/BUGBOT.md) 僅為精簡指針。

## 工程角色（精簡）

細節見 [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) §1.1。

| 角色 | 責任（摘要） | 不得 |
|---|---|---|
| Implementation Agent | 實作、測試、授權下之 Git 操作（開發身分：Commit／Push／PR／經授權 Merge）、Closeout 文件、證據輸出至授權 Temp、提出清理清單 | 冒充 Independent CR；寫私人 Backup／`BACKUP_INDEX`；自行結案 Temp 清理；擅自個人 Token／擴大權限 |
| Independent CR Agent | 獨立審查、隔離驗證、報告與 Evidence Index／SHA-256、證據移交至授權 Temp（獨立性＝角色／工作階段／證據；不以 OS 帳號不同為唯一標準） | 擅自修碼或代 Final Acceptance；取得私人 Backup；結案 Temp 清理 |
| Owner Archive Agent | 永久封存、SHA-256 核對、`BACKUP_INDEX`、§7 結案 Temp 清理與清理紀錄（**執行角色，非決策角色**；於 Owner 指定可信環境） | 代 Final Acceptance／風險接受／發布裁決；執行未受信任之開發程式／Hooks／venv 作為正式依據 |
| Owner | 契約與 Final Acceptance、風險裁決、各階段授權、指定 Temp／Backup Root 與可信管理／執行環境；核發開發憑證（非代行日常 Push） | —（最終決策不得由 Agent 代行） |

執行身分與隔離程度依資料接觸、執行物可信度、權限與副作用決定；開發身分隔離目的為技術權限防護正式資料，**非**依工作名稱強制分配 OS 帳號。低風險文件／紀錄／證據核對／Closeout 得由 Owner 授權於**可信管理環境**完成。細節見 Workflow §1.1／§2.7／§2.10.1；**不**放寬正式資料保護或 REQ-P8／P8a。

## 中文品質與 README 維護（長期要求）

本節為共通文件與對外文字的長期要求；細節仍以各權威文件為準，**不**另立第二套驗收制度。

1. **用語**：使用自然、流暢、符合台灣用語的繁體中文，避免英文逐字直譯。
2. **專有名詞**：必要時採「自然中文說明（English Term）」；區分通用專業術語（如 Code Review、pytest）與母版自行定義的制度名稱（如工程驗證結果的四種狀態、待驗證事項）。
3. **適用範圍**：圖形介面（GUI）、命令列介面（CLI）、確認訊息、README、使用手冊、架構說明、工程報告、待辦事項及使用者驗收（UAT）指南均適用。
4. **README 角色**：根目錄 [`README.md`](README.md) 應兼具使用手冊、架構導覽與工程交接用途，讓使用者與 Agent 能理解並接續整套工程制度。
5. **何時更新 README**：於適當時機更新，使內容與實際工程進度、已完成事項、剩餘待辦、版本基準及後續接續位置保持一致。重要功能完成、正式結案、架構變更、階段性交接，以及**永久封存／Temp 清理**等階段性結案時，應避免仍保留明顯過時的工程狀態。以閱讀便利、資訊正確及維護成本為原則；**不**強制固定更新時機、更新頻率、角色分類、章節格式或額外檢查清單；**不**為 README 更新另建獨立工程流程，亦**不**為個別狀態變更反覆建立 Closeout PR。
6. **權威邊界**：README **不**取代本檔或其他權威文件。README 與權威來源／證據的**文字不一致**時，應先列為**待確認事項**，**不得**擅自改變正式驗收狀態（`PASS`／`FAIL`／`PENDING`／`N/A`），也**不得**覆寫歷史驗收結果。狀態分類、規則語意、正式檔名與程式識別名稱須保留；僅改善難懂用語時，不得削弱既有約束。

## 核心禁止事項（強制）

1. **禁止**虛構測試結果、RED／GREEN 歷史、CI／使用者驗收（UAT）／驗收證據，或虛構驗證規則／預期結果／`PASS`。
2. **禁止**弱化測試斷言、刪除／skip／xfail 必要驗證，或擅自降低 Coverage／型別／Lint 門檻。
3. **禁止**未經 Owner 明確授權執行 Commit、Push、建立／合併 Pull Request（PR）、Merge、Tag。
4. **禁止** Force Push 或改寫遠端 Git 歷史（**無例外**；Agent 永不執行）。
5. **禁止**在規範衝突時自行選擇較寬鬆的規則；必須回報並以較嚴格／權威文件為準。規範衝突導致**當前**驗證無法完成時，該項工程驗證結果標 `PENDING`；**禁止**藉此覆寫已完成的歷史驗收結果，也**禁止**以 `PENDING` 掩蓋已證實的 `FAIL`。
6. **禁止**使用無理由的 `Any`、全域 `ignore_missing_imports`、無理由 `type: ignore`／`noqa`、Coverage 排除或 `continue-on-error` 逃避驗收。
7. **禁止**為滿足規格完整性而強行實作缺乏需求／契約／案例的驗證機制，或製造假性 `PASS`。
8. **禁止**未經 Owner 授權擅自啟動 `ENGINEERING_BACKLOG` 中的 DEFERRED 項目。
9. **禁止**擅自建立其他永久備份根；永久／暫存根由 Owner 指定。**禁止**刪除 Backup／正式 Repository／共用 Cache／他專案。**禁止** Implementation／Independent CR Agent 擅自執行結案後可重建 Temp 之例行清理；該清理僅 **Owner** 或 Owner 指定之 **Owner Archive Agent**，且須 Backup Policy **§7.3** 全部滿足（方案 B）。歷史 Temp 仍須 §7.5 清單授權。細節見該檔（**不**在本入口重抄 §7 全文）。
10. **禁止**以自我檢查冒充獨立 Code Review（Independent CR）；禁止新建 Overall PASS 聚合器；禁止盲目全庫替換狀態字串。
11. 開發前必須閱讀與本次變更相關的權威文件；不得假定未記載的政策。通用工程要求以本檔與權威文件為準；任務 Prompt 應**引用**而非重複抄寫完整治理全文。
12. 缺規則／資料／環境／權限時標 `PENDING` 並登記 [`docs/VERIFICATION_PENDING.md`](docs/VERIFICATION_PENDING.md)；不停止其他可完成工作。
13. **禁止**將技術能力（含已具備之目錄寫入或較高系統權限）推論為已取得任務操作授權或 Final Acceptance 權。
14. Windows Agent Prompt 之路徑宜使用**正斜線**（例如 `C:/project/_temp/agent_workspace/`）。完整路徑應避免轉義歧義；僅在工具要求時改原生格式，且不得改變目錄名或授權邊界。**母版不得**硬編碼個人帳號、電腦名稱、SID、私人絕對路徑、IDE 品牌、個人憑證或特定產品資料庫位置。

## 衝突處理

| 衝突類型 | 以誰為準 |
|---|---|
| Rule vs Workflow | `docs/DEVELOPMENT_WORKFLOW.md` |
| Rule vs Coding Standards | `docs/CODING_STANDARDS.md` |
| Rule vs TDD.md | `docs/test/TDD.md` |
| 文件表格 vs CI YAML | `.github/workflows/pytest.yml` |
| 依賴清單 | `pyproject.toml`／`uv.lock` |
| 測試與驗收結果的如實記錄原則／工程驗證結果的四種狀態 | `docs/AGENT_INTEGRITY.md` |
| 待驗證事項 | `docs/VERIFICATION_PENDING.md` |
| 備份／Temp 清理執行者 | `docs/BACKUP_AND_ARTIFACT_POLICY.md` §7 |
| 角色與證據移交 | `docs/DEVELOPMENT_WORKFLOW.md` §1.1／§2.12 |
| README 導覽 vs 權威文件 | 各權威文件（README 僅導覽） |

發現規範衝突：回報衝突；若因此導致**當前**驗證無法完成，該項標 **`PENDING`**，不得靜默採寬鬆解釋。README 純文字不一致先列待確認，不得擅自改正式狀態或覆寫歷史結果。

## 工程驗證結果的四種狀態（摘要）

個別工程檢查結果僅能使用：`PASS`｜`FAIL`｜`PENDING`｜`N/A`。意義與對照見 [`docs/AGENT_INTEGRITY.md`](docs/AGENT_INTEGRITY.md)。

- 缺規則／資料／環境／權限，或規範衝突致當前無法完成可信驗證 → 可標 `PENDING`。
- 已證實不符合 → 必須 `FAIL`；**禁止**以 `PENDING` 掩蓋。
- 已完成的歷史驗收結果**不得**擅自覆寫。

工具是否採用（例如 `NOT_ADOPTED`）是**採用資訊**，**不是**上述四種狀態之一，不得直接等同 `N/A`。

## 必要品質檢查（L1，成熟工具強制）

本機與 CI 共用同一組成熟工具必要檢查（各自獨立執行與記錄 exit code；**無**自訂 Overall PASS 聚合器）：

```powershell
uv sync --locked --dev
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy
uv run --locked pytest
```

- Ruff lint／format
- Mypy（`src/`、`hooks/`、`tests/support/`）
- pytest
- Branch Coverage（`src/app`，門檻 80%）

Cursor 敏感 Hooks 為 **L3 輔助警示**，非正式安全驗收唯一依據；其原生 `detection_status` 字串不得當工程驗證結果的四種狀態替換。
