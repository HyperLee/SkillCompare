# pstack、Matt Pocock Skills、Spec Kit、Superpowers、Addy Osmani Agent Skills 工作流比較

**pstack for Codex** 適合把一個已有明確完成條件的工程任務交給主代理，依任務類型分工並取得可檢查的證據。**Matt Pocock Skills** 適合在既有流程中插入需求訪談、領域建模、拆票或 TDD。**Spec Kit** 適合團隊需要按階段審查一個功能，並從規格一路追溯到設計、任務與驗收。**Superpowers** 適合需要先確認設計，再用實作計畫串起 TDD、程式碼審查與交付驗證的功能開發。**Addy Osmani Agent Skills** 適合想逐步導入工程技能，並把專案品質門檻、逐切片驗證與上線審查接進同一個流程的團隊。

比較基準為 pstack for Codex `c0dcded`、Matt Pocock Skills `abeeaf9`、GitHub Spec Kit `v1.4.3`、Superpowers `v7.0.1`、Addy Osmani Agent Skills `0.6.18`。操作範例採同一個既有專案情境，以公開文件與工作流定義推演。成本、速度與品質差異是定性判斷。五套工具的實際表現還會受到模型、專案測試、子代理工具和整合權限影響。 [pstack 指南](01-pstack.md) · [Matt Pocock Skills 指南](02-matt-pocock-skills.md) · [Spec Kit 指南](03-spec-kit.md) · [Superpowers 指南](05-superpowers.md) · [Addy Osmani Agent Skills 指南](06-addy-osmani-agent-skills.md)

## 工作流與主要產物

| 比較面向 | pstack for Codex | Matt Pocock Skills | Spec Kit | Superpowers | Addy Osmani Agent Skills |
| --- | --- | --- | --- | --- | --- |
| Star 數量 | [21,187](https://github.com/cursor/plugins)（整個插件庫） | [338,065](https://github.com/mattpocock/skills) | [153,559](https://github.com/github/spec-kit) | [331,649](https://github.com/obra/superpowers) | [122,230](https://github.com/addyosmani/agent-skills) |
| 日常入口 | `$poteto-mode` 接收目標與完成條件，依任務選擇工作手冊 | 開發者選取適合當下的 skill，可由 `ask-matt` 建議工作流 | Specify CLI 安裝和初始化。開發者在 Codex 協調 `$speckit-…` 的各階段 | 安裝後，代理依任務辨識並載入適用的 skill。新功能通常由 `brainstorming` 開始 | 按需選取共用 skill，或在 Claude Code 以 `/spec`、`/plan` 等生命週期命令進入 |
| 常見功能流程 | 選手冊 → 讀程式與資料形狀 → 設計／實作 → 核對產品行為 → 交付證據 | 訪談 → 整理 spec → 拆出垂直切片 tickets → TDD 實作與審查 | 專案原則 → 需求規格 → 技術計畫 → 任務 → 實作 → 收斂檢查 | 需求討論 → 確認設計 → 撰寫計畫 → TDD 實作與審查 → 驗證與收尾 | 確認規格 → 計畫與垂直切片 → 逐項 TDD、回歸與建置 → 審查 → 確認上線條件 |
| 主要交接物 | 變更與驗證證據，可依任務另有決策紀錄、交接說明或 PR | `GLOSSARY.md` 與 ADR 保存長期脈絡，spec 和 tickets 保存本次交付內容 | 功能目錄下的 `spec.md`、`plan.md`、`tasks.md`，另有專案原則與適用的設計產物 | 已確認的設計、逐步實作計畫，以及測試與審查結果 | `SPEC.md`、`tasks/plan.md`、`tasks/todo.md` 或指定 tracker。專案品質要求可記在 `CONSTRAINTS.md` |
| 人工決策點 | 確認任務範圍、不可自行決定的產品取捨、完成條件和外部操作 | 回答領域與需求問題，確認測試介面、拆票和阻擋關係 | 在每階段核對文件，特別是規格、架構取捨、需求清單及驗收證據 | 確認設計、審閱實作計畫、選擇執行方式及分支處置 | 核對需求、範圍、品質門檻與計畫。使用 `/build auto` 時明確核准整份計畫，遇到未決或高風險事項再確認 |
| 平行分工 | 可按覆蓋範圍、設計替代方案或驗證目標分派工作，主代理收斂結果 | `implement-spec` 可在獨立 worktree 實作阻擋條件已解除的 tickets | `tasks.md` 可標註可平行工作。執行方式取決於代理能力及是否配置 workflow | 可按計畫派子代理逐項實作及審查，並依相依關係安排順序。也可在目前工作階段依序執行 | 計畫可標記獨立工作。Claude Code 的 `/ship` 可並行交給程式審查、安全與測試角色，再由主代理彙整 |
| 變更管理 | 更新任務的目標與完成條件，調整 playbook 步驟並重驗受影響處 | 更新 spec 與 tickets 的驗收條件，領域用語或架構決策改變時再更新相應文件 | 更新持有該決策的產物，向後同步設計與任務，再分析、實作和收斂 | 更新設計及受影響的計畫步驟，補上驗收測試並重跑回歸驗證 | 更新待交付的規格與任務。已交付後用 `SPEC-<change>.md` 記錄變更，再按規格、計畫、實作與驗證推進 |
| Codex 導入 | 用第三方移植版的 Python 安裝器連結 skills，進階能力視個別相依和工具而定 | 官方儲存庫提供 Codex plugin 安裝，工程 skills 需設定 tracker 與領域文件 | 安裝 Specify CLI 並以 `codex` 整合初始化專案，產生 Codex skills 與專案資源 | 從官方插件市集安裝。Codex App 由 Plugins 進入，Codex CLI 使用 `/plugins` | 由上游 Git marketplace 安裝原生外掛，再依任務選取共用 skills。Claude Code 的短命令與專家角色有各自的介接 |

Star 數量查詢於 2026-12-03 14:36（台灣時間），取自 GitHub REST API 的 `stargazers_count`。pstack 是 Cursor 官方插件庫的子目錄，表中列的是 `cursor/plugins` 整個儲存庫的數量。

各工具也能走其他路徑。pstack 可調查缺陷、效能或重構，Matt Pocock Skills 可從既有工單或 `diagnosing-bugs` 開始，Spec Kit 有可獨立採用的 bug fixing 和構想評估擴充，Superpowers 可用 `systematic-debugging` 調查既有缺陷，Agent Skills 可從 `code-review-and-quality` 或 `debugging-and-error-recovery` 直接處理眼前工作。 [pstack 工作手冊入口](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/02-poteto-mode.md) · [Matt Pocock skill 索引](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/README.md#reference) · [Spec Kit v1.4.3 文件](https://github.com/github/spec-kit/tree/v1.4.3) · [Superpowers 工作流程](https://github.com/obra/superpowers/blob/v7.0.1/README.md#the-basic-workflow) · [Agent Skills 技能索引](https://github.com/addyosmani/agent-skills/blob/0.6.18/README.md#all-26-skills)

## 同一案例走五遍

### 起點與完成條件

在既有 ASP.NET Core 專案的訂單查詢新增 CSV 匯出。五套工具都用同樣的測試資料和驗收條件。

| 條件 | API 層要觀察到的結果 |
| --- | --- |
| 沿用既有查詢篩選 | 同一組篩選條件下，匯出的訂單和既有查詢允許顯示的訂單相符。資料中含至少一筆不符合條件的訂單作對照 |
| 只匯出呼叫者可讀取的訂單 | 提供符合篩選但呼叫者無權讀取的訂單，確認它不出現在 CSV |
| 空結果保留 CSV 欄名 | 選用無相符訂單的篩選條件，確認回應有欄名且無資料列 |

| 時點 | pstack for Codex | Matt Pocock Skills | Spec Kit | Superpowers | Addy Osmani Agent Skills |
| --- | --- | --- | --- | --- | --- |
| 開始 | 把三項驗收條件交給 `$poteto-mode`。主代理進 feature 路徑，先查既有篩選與授權的責任邊界 | 用 `grill-with-docs` 釐清「可讀取」與「同一組篩選」的定義，將共識與 API 測試介面整理進 spec | 用 `$speckit-specify` 形成使用者故事、相容要求和成功準則。必要時先 clarify，再由 plan 定義如何重用現有邊界 | 用 `brainstorming` 查清既有篩選與訂單可見範圍，將三項驗收條件納入設計供開發者確認 | 用 `spec-driven-development` 查既有查詢與授權邊界，將三項 API 驗收寫入 `SPEC.md`，請人確認 |
| 拆解與實作 | 以可驗證的小步加上匯出。若有代理容量，可分派相互獨立的 API 行為檢查與唯讀審查 | 用 `to-tickets` 拆出可匯出資料的第一條路徑和其後的回歸工作，按阻擋關係用 `implement` 完成 | 用 `$speckit-tasks` 連接項目與使用者故事。可先 analyze 檢查三個條件是否都映射到工作，再開始 implement | 用 `writing-plans` 寫出實作與 API 測試步驟。按選定方式執行計畫，先看到測試失敗，再實作到通過 | 寫 `tasks/plan.md`，以 `tasks/todo.md` 或 tracker 追蹤工作。第一個切片包含篩選與資料可見範圍，下一個補空結果合約，逐項跑 TDD、回歸和建置 |
| 交付 | 主代理回報同一組篩選、不可見資料和空結果的實際證據，並標示未能檢查的條件 | 讓 API 測試呈現新增行為，做規格與程式兩層審查。tickets 中的驗收結果可供下個實作者查閱 | 核對程式和 API 測試結果，再用 converge 檢查實作有沒有遺漏文件中的要求，必要時追加待辦 | 審查實作是否符合設計及程式碼品質要求。完成前重跑 API 測試，回報三項條件的驗證結果 | 審查差異與 API 測試，核對篩選、不可讀訂單與空結果欄名。回報專案品質檢查的結果，準備上線時另核對監測與回復方式 |

### 規格確認後新增匯出角色

假設產品後來要求「已登入者必須有匯出角色才能匯出」。本例約定已登入但無角色時回應 `403`。具備角色的帳號仍按原來的資料可見範圍與篩選匯出，空結果仍需有欄名。這同時涉及端點能否使用，以及端點能回傳哪些訂單。

| 工具 | 回到哪個階段 | 接手者如何知道已完成 |
| --- | --- | --- |
| pstack | 主代理更新完成條件，重查既有授權邊界，將角色檢查和回歸驗證納入工作手冊。若中途換代理，交接說明指向最新決定與測試 | 報告包含無角色的 `403`、有角色時的資料可見範圍，以及原有三個條件的證據 |
| Matt Pocock Skills | 有政策語意待定時再用訪談 skill。更新 tracker 的 spec 與受影響 tickets，在票上寫清楚拒絕行為和原資料範圍。涉及持久的架構決定時，再補 ADR | 工單的驗收條件、API 測試和規格審查一起覆蓋新角色及原本範圍 |
| Spec Kit | 先更新 `spec.md` 的使用條件，再更新 `plan.md` 和適用的端點合約，最後調整 `tasks.md`。視風險執行 analyze、implement、converge | 同一項要求可以從規格追到設計、工作項目與 API 測試，收斂檢查對照本輪更新的文件 |
| Superpowers | 更新設計中的端點角色要求和實作計畫，增加已登入但無匯出角色的測試，再重跑具備角色時的原有案例 | API 測試驗證無匯出角色時回傳 `403`，也驗證具備角色時的篩選、訂單可見範圍與空結果欄名 |
| Addy Osmani Agent Skills | 更新待交付的 `SPEC.md`，在計畫與清單或 tracker 補上角色要求。若原功能已交付，另寫 `SPEC-<change>.md` 說明新行為與回歸範圍 | 角色要求可從規格追到任務和 API 測試。驗證無角色時回應 `403`，有角色時重跑篩選、訂單可見範圍與空結果欄名 |

## 優缺點與成本從哪裡來

| 工具 | 優點 | 代價與容易出現的問題 |
| --- | --- | --- |
| **pstack for Codex** | 單一入口覆蓋多種工程任務。工作手冊能依任務要求選實際產品驗證、隔離審查或設計比較。主代理有明確的整合責任 | 檢查越多、代理越多，時間與 token 費用越高。分工可用性取決於 Codex 執行環境。若只在聊天中記錄目標與驗證，跨聊天接手時需另找決策與證據位置 |
| **Matt Pocock Skills** | 可逐項導入。領域詞彙和 ADR 能延續到下一個功能，tickets 可沿用團隊的 tracker。垂直切片與 TDD 讓可觀察行為較早進入回饋循環 | 需要人判斷下一個 skill，訪談和拆票品質也仰賴人確認。tracker 路徑、規格和票若不同步，代理可能在過期驗收條件上工作。大規模平行仍有 worktree 與整合成本 |
| **Spec Kit** | 文件位置與審查順序較可預期。跨角色協作時，需求、設計和任務可以分階段核對。需求改動後，analyze 能協助檢查文件間的缺漏 | 初始化會加入受管理資源。功能越常變動，維護多份相關產物的成本越高。清單勾選和收斂狀態各有特定意義，交付仍須核對實際程式與測試證據 |
| **Superpowers** | 設計確認、實作計畫和測試證據能串成可交接的流程。子代理執行方式提供逐項規格與程式碼審查 | 需求變更要同步設計、計畫與測試。逐項派代理和審查增加時間及 token 成本，並依賴宿主工具 |
| **Addy Osmani Agent Skills** | 可從單項技能開始，逐步加入規格、計畫、逐切片驗證與上線審查。`CONSTRAINTS.md` 可讓檢查方式與門檻在多個功能間共用 | 多輪測試、建置與審查占用時間。品質門檻需要接上實際工具才會阻擋變更。若要沿用命令協調與專家平行審查，需確認宿主支援 |

五套工具的驗證重點各有側重。pstack 可要求實際以使用者路徑操作應用，讓交付附上可重跑的證據。Matt Pocock Skills 用 TDD 在每個切片收集回饋，再用 spec 審查核對實作。Spec Kit 的 analyze 查文件一致性，converge 查實作與文件的落差，測試要求仍由專案原則及該功能的規格和任務落實。Superpowers 要求先看到新行為的測試失敗，再確認實作讓測試通過，並以最新的驗證結果支持交付。Agent Skills 把每個任務的行為測試與專案共用的完成定義接到審查及上線前檢查，可依 `CONSTRAINTS.md` 執行額外的品質門檻。若專案本身缺少可執行的 API 測試，五套流程都需要安排足以觀察結果的驗證方式。 [pstack 驗證指南](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/06-verify-and-ship.md) · [Matt Pocock TDD](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/tdd/SKILL.md) · [Spec Kit 檢查指令](https://github.com/github/spec-kit/blob/v1.4.3/docs/reference/agentic-sdd.md) · [Superpowers 完成前驗證](https://github.com/obra/superpowers/blob/v7.0.1/skills/verification-before-completion/SKILL.md) · [Agent Skills 品質約束](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/constraint-driven-development/SKILL.md)

Agent Skills 和 Spec Kit 都能從規格追到計畫與任務。Agent Skills 可保留專案指定的 tracker，並以 `CONSTRAINTS.md` 記錄跨功能的品質門檻。Spec Kit 以功能目錄和階段命令連結規格、設計及任務，並提供文件與實作的收斂檢查。Superpowers 則由確認設計接到實作計畫，子代理執行方式可逐項安排規格和品質審查。Agent Skills 的 Claude Code `/ship` 將獨立專家審查集中在交付判斷，並附上回復方案。 [Agent Skills 計畫](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/planning-and-task-breakdown/SKILL.md) · [Agent Skills Ship 命令](https://github.com/addyosmani/agent-skills/blob/0.6.18/.claude/commands/ship.md)

## 依情境選擇

| 你的主要需求 | 優先考慮 | 原因 |
| --- | --- | --- |
| **個人快速迭代**，功能概念還模糊，或只想補需求澄清、TDD、審查其中一環 | Matt Pocock Skills | 先使用需要的 skill。有跨聊天交接需求時，再把結論寫進 spec 或 ticket |
| **維護既有系統**，需要查根因、遵守相容要求，或在真實介面證明修復 | pstack for Codex | 可交代完成條件與既有證據，讓主代理選擇對應工作手冊，再以實際驗證和差異交付 |
| **跨角色協作**，產品要審需求、技術負責人要審設計、QA 要能追查驗收 | Spec Kit | 各角色能找到負責的文件，也能從使用者故事追到實作和驗證工作 |
| **團隊已有成熟的 tracker 流程**，想讓代理對齊詞彙或依工單平行做事 | Matt Pocock Skills | 既有 tracker 可持續承載工作。可從 `grill-with-docs`、`to-tickets` 或日常 TDD 開始，視票的獨立程度使用 `implement-spec` |
| **功能實作需要先確認設計，並按計畫做 TDD 與審查** | Superpowers | 可以按工作規模選擇同一工作階段執行或子代理逐項實作與審查，交付時保留測試證據 |
| **希望團隊共用可執行的品質門檻，並把驗證延伸到上線前** | Addy Osmani Agent Skills | 可先採用測試與審查技能，把現有檢查接到 `CONSTRAINTS.md`，再視工作需要加入規格、計畫與上線工作流 |

若需要混用，可以由 Spec Kit 的 `spec.md` 持有功能需求，用 Matt Pocock 的訪談 skill 釐清決策，再由 pstack 驗證高風險的 API 路徑。把訪談結論和驗證證據回填到該功能的規格與既有審查紀錄。若團隊以 tracker 的 spec 為主，則讓它繼續負責驗收條件，其他工具引用同一份規格。若用 Superpowers 按計畫實作，可讓設計與實作計畫引用同一份正式需求，並把測試結果回填到既有審查紀錄。已有正式規格與任務工具的團隊，也可採用 Agent Skills 的品質約束和上線檢查，沿用原先的功能驗收來源。

## 個人使用感想

### pstack for Codex

我還在摸索 pstack，因為釋出的是 CURSOR Plugin 要透過 codex 使用要去改寫但是有些沒辦法完全轉換以及工作流程關係比如 Slack or Linter 公司沒有導入體驗度不足，初步測試過幾輪單純用 Skill 沒有讓我特別想使用的吸引力。現在我會先用 `$poteto-mode` 說明目標與完成條件，讓主代理依任務選擇工作手冊。它跟 Matt Pocock Skills、Spec Kit 一樣，熟悉流程後我比較知道怎麼交代任務。對 pstack 而言，我會先從能實際驗證的完成條件著手。 [Codex 入口指南](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/02-poteto-mode.md)

我目前還沒感受到 Lauren Tan 分享的大量交付 PR 的效果。她分享的是多個代理平行做事、用可重跑的方式驗證變更，再接上 PR 審查與交付的整套做法。在 Codex 移植版裡，能做到哪一步也取決於環境可用的代理工具、專案的驗證方式和 PR 操作權限。 [Lauren Tan 訪談](https://www.youtube.com/watch?v=MN9dGgmLyso) · [Codex 驗證與交付](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/06-verify-and-ship.md)

### Matt Pocock Skills

我的感受是它比較以人為本(決策)，不讓 AI 幫忙決定減少偏差(換差)。用 `grill-with-docs` 做一輪「靈魂拷問」時，AI 會查現況、追問業務規則並提出建議，我來決定產品方向與取捨。像是訂單匯出時哪些資料可以給誰看，先把規則問清楚，再整理規格、拆票和實作，也能減少 AI 自行猜測需求的情況。 [官方 skill 索引](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/README.md#reference) · [訪談方式](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/productivity/grilling/SKILL.md)

### Spec Kit

我需要先熟悉各階段在做什麼，以及在 Codex 裡要用哪個 `$speckit-…` skill。完整走一輪，很像看一個團隊分工交接。PM 可以確認需求，SA 可以審技術方案，工程師依任務實作，QA 則能回頭追查驗收條件和驗證結果。這種分工讓我覺得流程完整、各階段的責任也很清楚。`clarify`、`checklist` 和 `analyze` 可以依功能的模糊程度和風險選用。 [Codex 整合](https://github.com/github/spec-kit/blob/v1.4.3/docs/integrations/codex.md) · [SDD 指令參考](https://github.com/github/spec-kit/blob/v1.4.3/docs/reference/agentic-sdd.md)

### Superpowers

我用起來比較順，因為 codex 安裝後 hook 設計很好，代理會依任務載入適用的 skill，少了我在每個階段手動切換的負擔。以新功能為例，代理先跟我釐清需求，由我確認設計，再整理成可執行的實作計畫。我同意開始後，代理就能沿著計畫做實作、測試和審查。 [官方工作流程](https://github.com/obra/superpowers/blob/v7.0.1/README.md#the-basic-workflow)

### 個人推薦

AI 框架我個人認為沒有高低之分只有當下適合不適合你的工作流程，說穿了這幾個框架做的大綱都差不多類似只是個人品味不同差異所以做出來的產品會有一些偏差。但是這幾套基本上品質都不會差，當你用久了就會知道哪一套適合你，哪一套不適合你。
或是可以基於這幾套框架做出自己的工作流程，這樣就不會被框架限制住。

## 與其他使用者心得比對

公開試用與討論中，有使用者也重視 Spec Kit 的分階段交接、Matt Pocock Skills 的需求訪談，以及 Superpowers 自動接續流程帶來的便利。比較有分歧的是完整流程花的時間值不值得，以及 pstack 在不同工具環境裡能帶來多少效益。以下是個別使用案例，涵蓋不同專案規模與代理工具。

| 工具 | 公開使用回饋與個人感想的對照 |
| --- | --- |
| **pstack for Codex** | 有 Cursor 使用者把 pstack 搭配 Cursor Projects、雲端代理和驗證流程，回報拆工與驗證更順。同一串也有人肯定 pstack，仍選擇自己審查 PR，另有使用者反映預設設定的成本較高。這些案例的工具與交付安排和我在 Codex 裡試用 `$poteto-mode` 的情境有差異。 [Cursor 使用者經驗與留言](https://www.reddit.com/r/cursor/comments/1xyko4b/killer_combo_cursor_projects_pstack_huge/) |
| **Matt Pocock Skills** | 有實作者試用 `grill-with-docs` 後，認為它問到了值得先確認的問題，呼應我想先釐清業務規則、自己掌握方向的做法。也有人反映訪談問得太多，尤其是需求已經明確時。 [實作評測](https://blog.scottlogic.com/2026/10/19/an-honest-review-of-matt-pococks-skills.html) · [使用者討論](https://www.reddit.com/r/ClaudeAI/comments/1vr72hz/grill_plan_skills_suck_anything_better/) |
| **Spec Kit** | 有團隊試用後認為，規格與計畫讓工作更容易在實作前審查，和我感受到的分階段交接相近。另一位使用者在同一個小型 CLI 上對照試做，完整流程抓到了額外的邊界案例，也花了更多成本。流程的完整度對跨角色交接有價值，小任務則要衡量審閱產物的時間。 [團隊試用回饋](https://github.com/github/spec-kit/discussions/2315) · [小型 CLI 對照試用](https://www.reddit.com/r/ClaudeAI/comments/1xof63m/tried_githubs_spec_kit_in_claude_code_vs_plain/) |
| **Superpowers** | 有使用者覺得它在 Claude Code 裡接得很順，換到 OpenCode 則覺得 skill 觸發太頻繁。也有人在新專案感受到好處，但在已有文件與工作流的專案覺得耗時。這補足了我對「順暢」的觀察。手動切換 skill 的負擔減少了，整體耗時仍會受任務規模和既有流程影響。 [跨工具使用回饋](https://www.reddit.com/r/opencodeCLI/comments/1roe3m4/how_is_your_experience_with_superpowers_in/) · [新舊專案使用回饋](https://www.reddit.com/r/ClaudeCode/comments/1uxh2ck/built_an_entire_app_with_vanilla_claude_code_is/) |

也有使用者把 Matt Pocock Skills 和 pstack 接在一起。先用訪談和規格把方向定清楚，再用 pstack 實作與驗證。這個例子讓兩套工具的差異更具體，前者的價值在開工前就能感受到，後者則要看實作與交付時拿到了哪些驗證證據。 [混用經驗](https://www.reddit.com/r/cursor/comments/1xyko4b/killer_combo_cursor_projects_pstack_huge/)

## 官方 GitHub 與版本基準

- **pstack** 由 Lauren Tan 發布於 Cursor 插件庫。本篇以 HyperLee 的 Codex 移植版比較。 [官方 Cursor pstack](https://github.com/cursor/plugins/tree/main/pstack) · [Codex 移植版 c0dcded](https://github.com/HyperLee/pstack/tree/c0dcded4c70b16c311212bbf2bb0b680b611a9c7)
- **Matt Pocock Skills** 以 `abeeaf9` 的 README 與工程 skills 為基準。 [官方 GitHub](https://github.com/mattpocock/skills) · [固定提交](https://github.com/mattpocock/skills/tree/abeeaf95660ba9e8b7c753eb38f441ca707a8823)
- **GitHub Spec Kit** 以 `v1.4.3` 的核心 SDD、CLI 和 Codex 整合為基準。 [官方 GitHub](https://github.com/github/spec-kit) · [v1.4.3 發布紀錄](https://github.com/github/spec-kit/releases/tag/v1.4.3)
- [**superpowers**](https://github.com/obra/superpowers) 以 `v7.0.1` 的 README 與技能文件為基準。 [固定版本 README](https://github.com/obra/superpowers/blob/v7.0.1/README.md)
- **Addy Osmani Agent Skills** 以 `0.6.18` 的共用 skills、各宿主介接與上游評估定義為基準。 [官方 GitHub](https://github.com/addyosmani/agent-skills) · [0.6.18 發布紀錄](https://github.com/addyosmani/agent-skills/releases/tag/0.6.18) · [固定提交](https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74)
