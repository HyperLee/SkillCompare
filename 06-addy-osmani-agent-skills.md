# Addy Osmani Agent Skills 工作流指南

Agent Skills 是 Addy Osmani 為 AI 程式開發代理整理的工程工作流程。它把需求釐清、規格、實作、驗證、審查和上線整理成可單獨採用的 skills。同一個專案可以先用 `code-review-and-quality` 審查差異，下一個功能再加入規格與計畫，逐步建立全團隊共用的品質門檻。 [官方 GitHub](https://github.com/addyosmani/agent-skills)

本文以 `0.6.18` 為基準，主要示範 Codex 的操作，並用 Claude Code 的命令說明上游如何串接流程。訂單 CSV 匯出是依固定版本的實作定義推演的案例。 [發布紀錄](https://github.com/addyosmani/agent-skills/releases/tag/0.6.18) · [固定提交 e997ac5](https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74) · [五套工作流比較](04-workflow-comparison.md)

## 儲存庫架構

| 路徑 | 用途 |
| --- | --- |
| `skills/` | 共用的 26 個技能。每個 `SKILL.md` 定義何時使用、接下來怎麼做、如何驗證。各技能的補充文件或可執行工具放在自己的目錄。 |
| `agents/` | 5 個專家角色，定義審查角度與輸出格式，可供人直接選用，或由宿主命令協調。 |
| `references/` | 7 份共用參考，包括完成定義、測試模式、安全、效能、無障礙、可觀測性與多角色協調。 |
| `.codex-plugin/`、`.agents/plugins/` | Codex 的外掛與 marketplace 資訊，指向共用的 `skills/`。 |
| `.claude-plugin/`、`.claude/commands/` | Claude Code 的外掛資訊與生命週期命令。Gemini CLI 使用 `.gemini/commands/`，Antigravity CLI 的根目錄 `commands/` 使用舊式 TOML 定義。 |
| `hooks/` | 可選輔助功能。`session-start.sh` 提供給缺少原生 skill 路由的宿主自行接線。另有網頁來源快取，以及簡化程式時暫時遮蔽特定區塊的選用 hook。 |
| `evals/`、`scripts/`、`.github/workflows/` | 維護者用來驗證技能結構、命令、參考檔、路由與外掛安裝。 |

Skill 的 `name` 與 `description` 用來判斷何時載入。載入後，代理依步驟執行，查看常見的跳步理由與警訊，並根據驗證段落提出測試、建置或量測結果。需要細節時才讀 `references/`，所以安裝整包和每回合讀完整包是兩回事。上游根目錄的 `AGENTS.md` 用於維護該儲存庫，導入其他專案時應採用自己的專案指令。 [Skill 結構](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/skill-anatomy.md) · [上游專案指令](https://github.com/addyosmani/agent-skills/blob/0.6.18/AGENTS.md)

`0.6.18` 已把各 skill 用到的共用清單複製到該 skill 的 `references/shared/`，單項安裝也會帶上這些檔案。固定版本的 README 仍有舊限制，實際分發內容以發布紀錄、版控中的副本與 CI 的 `--check` 為準。 [已隨 skill 分發的完成定義](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/incremental-implementation/references/shared/definition-of-done.md) · [共用參考同步工具](https://github.com/addyosmani/agent-skills/blob/0.6.18/scripts/sync-shared-references.js)

## 安裝與第一次使用

### Codex

以下語法已用 Codex CLI `0.172.0` 的 `--help` 核對。第一行把固定版本的 Git 儲存庫加入 marketplace，第二行安裝同名外掛。上游安裝指南提到的 `0.122.0` 當時只提供 `plugin marketplace` 子命令。 [Codex CLI 0.172.0](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [0.122.0 命令定義](https://github.com/openai/codex/blob/rust-v0.122.0/codex-rs/cli/src/main.rs#L187-L191)

```bash
codex plugin marketplace add addyosmani/agent-skills --ref 0.6.18
codex plugin add agent-skills@agent-skills
```

開啟新的 Codex 工作階段後，可以直接描述任務讓 Codex 選取技能。在 Codex CLI `0.172.0` 的互動介面，用 `$` 開啟個別技能選單，選取 `$spec-driven-development` 後可接著輸入「先讀現有查詢與授權規則，整理訂單 CSV 匯出的驗收條件」。上游安裝指南以 `@` 示範，CLI 的 `@` 選單也會列出外掛，可能省略已有對應外掛項目的個別技能。 [Codex 安裝指南](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/codex-setup.md) · [CLI 選單定義](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/tui/src/bottom_pane/chat_composer.rs#L36-L38)

Codex 外掛載入共用 skills，Claude Code 的短命令和專家角色由 Claude Code 介接提供。Codex 有自己的按需路由，所以上游建議讓 `using-agent-skills` 保持可按需載入，避免在 `AGENTS.md` 預載全文。 [Codex 安裝指南](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/codex-setup.md) · [外掛 manifest](https://github.com/addyosmani/agent-skills/blob/0.6.18/.codex-plugin/plugin.json) · [Marketplace manifest](https://github.com/addyosmani/agent-skills/blob/0.6.18/.agents/plugins/marketplace.json)

### Claude Code 與其他宿主

Claude Code 的原生安裝入口如下。名稱撞到宿主內建命令時，可用 `/agent-skills:review` 這類帶命名空間的形式。 [上游安裝說明](https://github.com/addyosmani/agent-skills/blob/0.6.18/README.md#quick-start)

```text
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

| 宿主或分發方式 | 要選的入口 |
| --- | --- |
| `skills` CLI | `npx skills add addyosmani/agent-skills --list` 可先列出技能。用 `npx skills add addyosmani/agent-skills --skill code-review-and-quality` 選裝審查技能。 [上游安裝說明](https://github.com/addyosmani/agent-skills/blob/0.6.18/README.md#quick-start) |
| Cursor、OpenCode | 將 skills 放進宿主的技能目錄，透過專案規則與宿主的技能機制使用。 [Cursor](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/cursor-setup.md) · [OpenCode](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/opencode-setup.md) |
| Gemini CLI、Antigravity CLI | Gemini CLI 可裝原生 skills，也有專用 TOML 命令。Antigravity CLI 可裝外掛，受舊式命令轉換問題影響的版本可直接呼叫帶命名空間的 skill。 [Gemini CLI](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/gemini-cli-setup.md) · [Antigravity CLI](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/antigravity-setup.md) |
| GitHub Copilot、Command Code | 依宿主專用方式安裝或引用技能與角色。 [GitHub Copilot](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/copilot-setup.md) · [Copilot CLI](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/copilot-cli-setup.md) · [Command Code](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/commandcode-setup.md) |
| Windsurf、Kiro 或其他宿主 | 依宿主的專案規則或技能載入機制設定。 [Windsurf](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/windsurf-setup.md) · [其他宿主](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/other-hosts.md) |

## 26 個 skills 如何選

下表沿用上游 README 的階段分組。技能可以跨階段搭配，例如 BUILD 寫測試時也會用到 VERIFY 的除錯流程。 [上游技能索引](https://github.com/addyosmani/agent-skills/blob/0.6.18/README.md#all-26-skills)

| 階段 | Skill | 何時用、會得到什麼 |
| --- | --- | --- |
| 導覽 | `using-agent-skills` | 依任務找對技能，提醒代理交代假設、限制變更並取得證據。 |
| 定義 | `interview-me` | 需求欠明確時逐題訪談，找出會改變實作的決策與驗收條件。 |
| 定義 | `idea-refine` | 先展開構想與替代方向，再收斂為最小可行範圍和待驗證假設。 |
| 定義 | `spec-driven-development` | 形成涵蓋目標、命令、結構、風格、測試和界線的規格，確認後再規劃。 |
| 定義 | `constraint-driven-development` | 寫下專案品質門檻、量測方式、執行時點及例外。 |
| 規劃 | `planning-and-task-breakdown` | 把規格拆成有相依順序、驗收條件及驗證步驟的小任務。 |
| 實作 | `incremental-implementation` | 每次完成並驗證一條可觀察的路徑，保留可回復的變更。 |
| 實作 | `test-driven-development` | 從會因正確原因失敗的測試開始，以最小實作讓它通過再重構。 |
| 實作 | `context-engineering` | 選擇適量的專案規則、來源和交接資料，讓新工作階段接得上。 |
| 實作 | `source-driven-development` | 依版本查官方文件，讓框架與套件決策有可核對的來源。 |
| 實作 | `doubt-driven-development` | 請獨立上下文檢驗高風險判斷，再用證據處理分歧。 |
| 實作 | `frontend-ui-engineering` | 依既有設計系統實作介面，檢查狀態、響應式布局和可及性。 |
| 實作 | `api-and-interface-design` | 先確定介面合約、錯誤行為與相容性，再落實端點和模組邊界。 |
| 驗證 | `browser-testing-with-devtools` | 用 Chrome DevTools MCP 觀察 DOM、主控台、網路和頁面互動。 |
| 驗證 | `debugging-and-error-recovery` | 重現、定位、縮小問題，修復後加上能捕捉同一問題的回歸驗證。 |
| 審查 | `code-review-and-quality` | 從正確性、可讀性與簡潔性、架構、安全性與效能檢查差異。 |
| 審查 | `code-simplification` | 把程式變得更易讀，並以既有行為與測試核對改動。 |
| 審查 | `security-and-hardening` | 確認信任邊界、輸入、授權和資料保護，將檢查結果帶進審查。 |
| 審查 | `performance-optimization` | 先量測並定位瓶頸，再比較修改前後的結果。 |
| 審查 | `accessibility-engineering` | 用自動化加上鍵盤與輔助科技的人工檢查，依影響排序修復。 |
| 交付 | `git-workflow-and-versioning` | 用可單獨理解和回復的提交保留變更意圖。 |
| 交付 | `ci-cd-and-automation` | 把快速檢查與其他驗證安排到相應的 CI 和部署階段。 |
| 交付 | `deprecation-and-migration` | 規劃舊介面退場、相容期與資料或呼叫端遷移。 |
| 交付 | `documentation-and-adrs` | 保存重要架構選擇、理由和後果，必要時更新 API 文件。 |
| 交付 | `observability-and-instrumentation` | 設計日誌、指標、追蹤與告警，讓上線後可察覺異常。 |
| 交付 | `shipping-and-launch` | 確認上線前檢查、分階段開放、監測和回復方式。 |

## 命令、專家角色與品質門檻

### Claude Code 的十個入口

| 命令 | 主要行為與產物 |
| --- | --- |
| `/spec` | 釐清範圍並寫出 `SPEC.md` 或變更規格，交給人確認。 |
| `/plan` | 讀規格與相關程式，寫出 `tasks/plan.md`。逐項工作用 `tasks/todo.md` 或團隊指定的 tracker。 |
| `/build` | 依計畫完成下一個切片，做 TDD、回歸測試與建置，提交後停在該任務邊界。 |
| `/test` | 補強或執行測試，以失敗到通過的結果證明變更。 |
| `/constraints` | 建立或調整 `CONSTRAINTS.md`，記錄檢查方式和執行時點。 |
| `/review` | 依五個面向檢視變更，整理需要處理的發現。 |
| `/webperf` | 以 `web-performance-auditor` 量測網頁效能，交代量測品質與瓶頸。 |
| `/a11y` | 以 `accessibility-auditor` 的角度整理可及性檢查與改善項目。 |
| `/code-simplify` | 找出可簡化的實作，驗證行為維持一致。 |
| `/ship` | 將程式審查、安全、測試三個專家報告彙整成是否可上線的決策與回復計畫。 |

`/build auto` 是 Claude Code `/build` 包裝命令的另一種執行方式。它先找 `SPEC.md`、根目錄的變更規格、`docs/SPEC.md` 或 `spec/` 下的規格，再檢查工作樹是否混有無關變更。缺少 `tasks/plan.md` 時會產生計畫，並用 `Source spec:` 記錄來源。已有計畫時會核對這一行，若來源不同則停下確認。計畫得到明確核准後，按相依順序逐項確認測試先失敗、最小實作通過，再執行回歸、建置與提交。無法排除的失敗、規格未決或高風險操作會暫停，排除後再呼叫命令接續。 [命令原始檔](https://github.com/addyosmani/agent-skills/tree/0.6.18/.claude/commands) · [Build 流程](https://github.com/addyosmani/agent-skills/blob/0.6.18/.claude/commands/build.md)

`code-reviewer`、`security-auditor` 與 `test-engineer` 分別查程式品質、安全與測試證據。`/ship` 可將三項獨立檢查平行交給這些角色，主代理彙整阻擋項、建議與回復方案。`web-performance-auditor` 與 `accessibility-auditor` 分別處理網頁效能與可及性。角色可以使用相關 skill，分工和收斂由使用者或命令負責。Codex 可選用已安裝的審查 skills，並依當下可用的分工工具與授權安排獨立檢查。 [角色和協調規則](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/agents.md) · [Ship 流程](https://github.com/addyosmani/agent-skills/blob/0.6.18/.claude/commands/ship.md)

### `CONSTRAINTS.md` 與完成定義

`CONSTRAINTS.md` 記錄整個專案採用的品質要求、門檻、檢查命令、執行階段與例外。可以先把原有的建置、測試和安全檢查列為實際門檻，再把尚在建立基線的指標設為觀察項。要阻擋不符合門檻的變更，需把對應工具接上 CI 或適當的執行階段，並用合格、不合格與工具故障的情境核對結果。審查時也要看測試是否被跳過，或門檻是否隨功能變更被下調。完成定義是每項變更都要過的共同檢查，功能的驗收條件則記錄在規格和任務。 [品質約束](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/constraint-driven-development/SKILL.md) · [完成定義](https://github.com/addyosmani/agent-skills/blob/0.6.18/references/definition-of-done.md)

## 訂單 CSV 匯出範例

在既有 ASP.NET Core 專案的訂單查詢新增 CSV 匯出。同一組篩選要選到既有查詢允許顯示的訂單，符合篩選但呼叫者無權讀取的訂單必須排除，空結果仍需保留 CSV 欄名。以下採 Codex 的 skill 入口，Claude Code 可透過對應命令走同樣的驗收步驟。

```text
[確認規格] spec-driven-development
   產物：SPEC.md，記錄功能目標、修改界線與 API 驗收條件
   |
   +-- 要建立共用品質門檻時，用 constraint-driven-development
   |   產物：CONSTRAINTS.md，記錄門檻、檢查命令與執行時點
   |
   v
[規劃可逐項驗收的工作] planning-and-task-breakdown
   產物：tasks/plan.md，記錄相依順序與驗證方式
         tasks/todo.md 或指定 tracker，記錄任務狀態
   |
   v
[逐項實作與驗證] incremental-implementation + test-driven-development
   |  每項先看測試失敗，再做最小實作，重跑回歸與建置
   |  產物：程式變更、API 測試結果、建置結果與任務進度
   |
   +-- 還有可開始的任務：回到本階段，驗證下一項
   |
   v
[審查與交付] code-review-and-quality
   產物：審查結果與交接紀錄，指向差異、測試和未驗項目
   |
   +-- 需要上線時用 shipping-and-launch
       產物：上線檢查、監測項目、阻擋條件與回復方式
```

| 階段 | 在 Codex 可以怎麼交代 | 可檢查的產物 |
| --- | --- | --- |
| 確認規格 | 用 `spec-driven-development` 查現有查詢、篩選與訂單可見範圍的責任。先定義三項 API 驗收，並請人確認規格。 | `SPEC.md` 記錄目標、現有專案命令、修改界線與驗收條件。 |
| 規劃切片 | 用 `planning-and-task-breakdown` 規劃第一條可用的匯出路徑。第一項即包含篩選與資料可見範圍，下一項補齊空結果合約。 | `tasks/plan.md` 記錄設計、相依順序與驗證，每項完成狀態寫在 `tasks/todo.md` 或指定 tracker。 |
| 逐項實作 | 用 `incremental-implementation` 與 `test-driven-development`，先看到 API 測試失敗，再用最小改動讓它通過，重跑回歸與建置後更新任務狀態。 | 一組資料含符合篩選且可讀、符合但不可讀、可讀但不符合的訂單。另一案例驗證空結果有欄名且無資料列。 |
| 審查與交付 | 用 `code-review-and-quality` 檢查匯出是否沿用現有篩選與資料授權邊界。若要上線，用 `shipping-and-launch` 交代監測、阻擋條件及回復方式。 | 交接紀錄指向本次差異、測試結果、未驗項目，以及適用的專案品質檢查。 |

規格確認後，若產品新增「已登入者必須有匯出角色」，先更新待交付的規格與受影響任務，記錄無角色時回應 `403`。讓具備角色的帳號重跑原有三項驗收，分別確認篩選、訂單可見範圍及空結果欄名。若原功能已交付，則依上游的規格演進流程另開 `SPEC-<change>.md`，描述現況、新要求與受影響的驗收條件。上線後將已交付的內容併回原規格並標記變更規格已實作。 [規格流程與演進](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/spec-driven-development/SKILL.md) · [計畫與任務](https://github.com/addyosmani/agent-skills/blob/0.6.18/skills/planning-and-task-breakdown/SKILL.md)

跨工作階段接手時，先讀規格、計畫、任務狀態和 `git status`。以目前程式版本核對已完成項目的證據，並重跑受到新變更影響的檢查。 [跨工作階段交接](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/getting-started.md#working-across-sessions)

## 上游怎麼驗證 skills

| 層次 | 檢查內容 | 執行方式 |
| --- | --- | --- |
| 結構 | Frontmatter、命名、章節、參考檔、命令對照、產物路徑和 manifest 版本。 | CI 執行各項驗證程式，也會檢查 skill 內共用參考檔副本是否與原始檔一致。 |
| 觸發與路由 | 用正反例檢查適用的 skill 在確定性排序中的位置，也檢查描述是否太容易互相混淆。 | CI 執行 `node scripts/run-evals.js --min-rank1 95`。這是上游路由評估的門檻。 |
| 模型行為 | 用測試案例觀察代理是否做到技能要求，再依驗收項目評分。另有 Claude Code 外掛觸發案例。 | 行為評估按需執行，例如 `node scripts/run-evals.js --behavioral test-driven-development`，需要模型與 token。 |

觸發評估量的是上游的確定性排序，Claude Code 的模型行為評估只涵蓋執行時選定的案例。採用到自己的專案後，仍應用該宿主的實際技能載入結果和專案測試判斷效果。 [評估定義與執行方式](https://github.com/addyosmani/agent-skills/blob/0.6.18/evals/README.md) · [CI 工作流程](https://github.com/addyosmani/agent-skills/blob/0.6.18/.github/workflows/test-plugin-install.yml)

## 導入取捨

- **既有專案**可先做唯讀審查，接著以測試鎖定既有行為，再在新功能採用完整規格與切片流程。可先用原有的測試、CI 和 tracker，降低導入成本。
- **新專案**可從規格、品質門檻、TDD 和小型提交開始，再依需求加入介面設計、部署及可觀測性檢查。
- **每項工作的成本**主要來自確認規格和計畫、執行多輪驗證，以及審查回饋。能否自動完成並行審查，取決於宿主有沒有相應命令、分工工具與權限。既有的 CI 若尚未支援某個品質門檻，還需要實作檢查並驗證阻擋行為。 [官方導入指南](https://github.com/addyosmani/agent-skills/blob/0.6.18/docs/adoption-guide.md)
