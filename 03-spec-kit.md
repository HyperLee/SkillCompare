# GitHub Spec Kit 工作流指南

Spec Kit 提供 Specify CLI、文件範本和代理 skills，可把功能意圖轉成可審查的規格、設計與工作項目。主要流程是規格驅動開發（Spec-Driven Development，SDD）。每一步都讀取前一階段的產物，團隊也可以在同一份實作開始前審查需求與技術方向。核心 SDD 適用於新功能，缺陷修復和構想評估有各自的擴充流程。

本指南以 **Spec Kit `v1.4.3`** 和該版本的 Codex CLI 整合為基準。 [官方 GitHub 儲存庫](https://github.com/github/spec-kit) · [v1.4.3 發布紀錄](https://github.com/github/spec-kit/releases/tag/v1.4.3) · [Codex 整合文件](https://github.com/github/spec-kit/blob/v1.4.3/docs/integrations/codex.md)

## 安裝與初始化既有專案

準備 Python 3.11 以上、`uv` 以及 Codex CLI。在終端機用發布紀錄提供的固定版本安裝方式。接著切到開發專案根目錄，建立可比較的版本基準，再初始化。`--force` 允許在非空目錄初始化，管理路徑衝突時可能覆寫檔案，適合先在可審查的分支中操作並檢查差異。

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.4.3
cd /path/to/your/repo
specify init --here --force --integration codex
```

全新專案可使用 `specify init my-project --integration codex`。已由 Spec Kit 管理的專案要新增 Codex 整合時，使用 `specify integration install codex`。初始化會建立 `.specify/` 的專案資源，Codex skills 放在 `.agents/skills/speckit-<command>/SKILL.md`。進入專案的 Codex 聊天後，以 `$speckit-…` 選取所需 skill。Git 初始化與功能分支自動化由選用的 `git` 擴充管理，團隊也可沿用手動建分支的流程。 [既有專案導入](https://github.com/github/spec-kit/blob/v1.4.3/docs/how-to/existing-projects.md) · [Codex 整合與呼叫方式](https://github.com/github/spec-kit/blob/v1.4.3/docs/integrations/codex.md)

## SDD 階段與產物

```text
專案原則 → 功能規格 → 技術計畫 → 工作清單 → 實作 → 收斂檢查
```

`constitution` 通常在專案建立原則時執行，原則變更時再更新。之後每個功能重複規格、計畫、拆解、實作與收斂。若有影響驗收的歧義或需要多人審查，可加上表中的三個選用步驟。

```text
    [專案原則] $speckit-constitution
       產物：.specify/memory/constitution.md
       |
       v
    [功能規格] $speckit-specify
       產物：specs/<feature>/spec.md
       |
       +-- 選用 $speckit-clarify：將澄清結果補入 spec.md
       |
       v
    [技術計畫] $speckit-plan
       產物：plan.md 與設計文件
             例如 research.md、data-model.md、quickstart.md
             有外部介面時可產生 contracts/
       |
       +-- 選用 $speckit-checklist：產生需求品質清單，由審查者核對
       |
       v
    [工作清單] $speckit-tasks
       產物：依使用者故事與工作依賴安排的 tasks.md
       |
       +-- 選用 $speckit-analyze：比對 spec.md、plan.md、tasks.md
       |                         回報衝突、遺漏及歧義
       v
+-> [實作] $speckit-implement
|      產物：程式變更、測試結果與 tasks.md 的進度
|      |
|      v
|   [收斂檢查] $speckit-converge
|      |
+------+- 發現缺口：將新待辦附加到 tasks.md，回到實作
       |
       +-- Converged --> 依團隊流程驗收、審查或開 PR
```

| 順序 | Codex skill | 輸入與產物 | 人工審查點 |
| --- | --- | --- | --- |
| 1 | `$speckit-constitution` | 將專案共同接受的原則寫入 `.specify/memory/constitution.md` | 確認相容、測試與維護等規則有具體依據 |
| 2 | `$speckit-specify` | 將功能描述轉成 `specs/<feature>/spec.md`，寫需求、使用者故事和成功準則 | 確認對象、欲達成的結果、例外和相容邊界 |
| 3 | `$speckit-clarify`（選用） | 就未定義情境提問，將答案補入 `spec.md` | 優先決定會改變介面或驗收的問題 |
| 4 | `$speckit-plan` | 讀取原則和規格，產生 `plan.md` 和設計產物，例如 `research.md`、`data-model.md`、`quickstart.md`，有外部介面時可產生 `contracts/` | 核對對既有系統的影響與技術取捨 |
| 5 | `$speckit-checklist`（選用） | 產生檢查需求品質的自訂清單 | 檢查範圍是否完整、用語是否明確、需求是否可衡量。由審查者判定並勾選 |
| 6 | `$speckit-tasks` | 將設計產物轉成按依賴和使用者故事安排的 `tasks.md`，標出可平行的工作 | 確認每個故事有足夠的實作與驗證工作。若需要 TDD，應在規範或規格明確要求 |
| 7 | `$speckit-analyze`（選用） | 唯讀比對 `spec.md`、`plan.md` 與 `tasks.md`，報告衝突、遺漏及歧義 | 修正問題所在的來源文件，再重跑分析 |
| 8 | `$speckit-implement` | 依 `tasks.md` 實作，可在提示中指定要做的階段。遇到未勾選的 checklist 時會詢問是否繼續 | 檢查實際的程式變更、測試結果及未完成的 tasks |
| 9 | `$speckit-converge` | 實作後對照程式、規格、設計和任務。發現缺口時將待辦附加到 `tasks.md` | 有新待辦時再執行 implement 和 converge。拿到 `Converged` 後，仍可按團隊流程驗收、審查或開 PR |

`specify`、`clarify` 可維護內建的 `checklists/requirements.md`。由 `checklist` 產生的自訂清單則交由審查者核對，清單勾選表示需求品質通過檢查。`implement` 讀取清單作為關卡，實作進度記錄在 `tasks.md`。`converge` 要在當前 `tasks.md` 已實作後執行，缺口由它新增為 tasks，再由 `implement` 修改程式。 [SDD 指令參考](https://github.com/github/spec-kit/blob/v1.4.3/docs/reference/agentic-sdd.md) · [技術計畫產物](https://github.com/github/spec-kit/blob/v1.4.3/templates/commands/plan.md)

## 訂單 CSV 匯出的操作範例

在已初始化的 ASP.NET Core 專案開啟 Codex。下面列出建議順序和各階段的操作範例。在聊天中逐項執行，審查結果後再進下一步。

| 階段 | 操作範例 |
| --- | --- |
| 專案原則 | `$speckit-constitution 採用專案現有的 API 相容規則與驗證流程。公開行為變更應有 API 層測試。` 已有合適的原則時可沿用 |
| 規格 | `$speckit-specify 為現有訂單查詢新增 CSV 匯出。沿用既有查詢篩選，只匯出呼叫者可讀取的訂單，空結果保留 CSV 欄名。` |
| 澄清 | `$speckit-clarify 核對現有篩選的定義、訂單可見範圍與空結果的欄名。` |
| 計畫 | `$speckit-plan 沿用專案既有的 ASP.NET Core、查詢與授權架構。寫出匯出端點的合約與 API 層驗證案例。` |
| 需求檢查 | `$speckit-checklist 核對匯出需求是否能分別驗收篩選、資料可見性和空結果。` |
| 拆工作與分析 | `$speckit-tasks` 產生工作清單。審查後再執行 `$speckit-analyze` 檢查三項驗收條件能否從規格追溯到 tasks |
| 實作與收斂 | `$speckit-implement` 依清單執行。核對 API 測試結果後執行 `$speckit-converge`。若新增待辦，再做一輪實作與收斂 |

驗收時用同一個篩選條件對照既有查詢和匯出結果，用符合篩選但呼叫者無權讀取的訂單確認資料可見範圍，再用零筆結果確認標頭。規格記錄使用者可見行為，技術計畫說明如何重用邊界，任務則包含可執行的檢查。 [SDD 快速入門](https://github.com/github/spec-kit/blob/v1.4.3/docs/quickstart.md)

### 需求改變時從哪裡接續

若規格確認後新增「必須具備匯出角色」，先把使用條件和拒絕行為寫回 `spec.md`，再更新 `plan.md` 的授權邊界與相關合約，以及 `tasks.md` 的實作和測試項目。需要時先用 analyze 查一致性，再 implement、converge。若變更只影響內部的技術做法，可從 `plan.md` 更新受影響的工作。 [既有規格演進指南](https://github.com/github/spec-kit/blob/v1.4.3/docs/how-to/evolving-specs.md)

## 其他流程、優點與常見卡點

- **修復缺陷。** 可在專案終端機用 `specify extension add bug` 安裝官方隨附的擴充，再於 Codex 依序用 `$speckit-bug-assess`、`$speckit-bug-fix`、`$speckit-bug-test`。修復報告放在 `.specify/bugs/<slug>/`，判斷重點是原始症狀是否已驗證消失。 [缺陷修復指南](https://github.com/github/spec-kit/blob/v1.4.3/docs/guides/bugfix.md)
- **評估構想。** 可用 `specify extension add assess` 安裝官方隨附的評估擴充。評估結果和理由放在 `.specify/assessments/<slug>/`。若決定開發，才把決策摘要帶入功能規格。 [構想評估指南](https://github.com/github/spec-kit/blob/v1.4.3/docs/guides/assessment.md)
- **優點。** 同一個功能的意圖、設計、待辦和驗證關係有固定入口。規格和計畫在 PR 裡可直接檢視，方便新接手的開發者和不同角色的審查者。
- **代價。** 需求變動時需要同步多份產物，模板太重也會拖慢小變更。可先用核心流程處理邊界明確的功能，再按風險決定要加哪些檢查。發現文件互相矛盾時，回到當初記錄該決策的文件修正。

延伸閱讀 [pstack 指南](01-pstack.md)、[Matt Pocock Skills 指南](02-matt-pocock-skills.md)、[三套工作流比較](04-workflow-comparison.md)。
