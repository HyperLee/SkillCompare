# Matt Pocock Skills 工作流指南

Matt Pocock Skills 是一組可以單獨使用、也能依需要串接的 agent skills。開發者挑選下一步，例如先把模糊的需求問清楚，再把已確認的決策交給 issue tracker，最後讓代理按可驗收的工作單位實作。這套做法尤其重視**領域用語、可測試的模組介面，以及小步取得回饋**。

本指南以 `mattpocock/skills` 提交 `abeeaf9` 為基準。這個版本的工程流程使用 `to-spec`、`to-tickets` 與 `GLOSSARY.md` 等名稱。若手上的教學使用其他名稱，以已安裝版本的 README 和 skill 清單為準。 [官方 GitHub 儲存庫](https://github.com/mattpocock/skills) · [本指南的來源版本](https://github.com/mattpocock/skills/tree/abeeaf95660ba9e8b7c753eb38f441ca707a8823)

## 安裝與專案設定

使用支援 plugin 指令的 Codex CLI，在終端機執行官方 README 的安裝方式。

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

依 README，Codex plugin 會於啟動時更新。偏好可編輯的檔案時，README 也提供 `skills.sh` 手動更新方式。每個代理環境選一種安裝方式，可避免同一個 skill 出現兩份。指南的來源提交用來核對流程，安裝命令取用 marketplace 發布的版本。 [官方安裝說明](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/README.md#installation-30-second-setup)

開啟開發專案，在 Codex 聊天的 skill 選擇介面選取 `setup-matt-pocock-skills`。通常每個 repo 設定一次。

| 要確認的設定 | 如何選擇 | 留下的資料 |
| --- | --- | --- |
| Issue tracker | 使用既有的 GitHub／GitLab tracker，或選本機 Markdown。其他 tracker 需要描述團隊原有操作方式 | `docs/agents/issue-tracker.md`，告訴代理去哪裡讀取和發佈 spec 或 tickets |
| Triage 標籤 | 已安裝 `triage` 時，確認可由代理處理、待補資訊等標籤沿用哪些名稱 | `docs/agents/triage-labels.md`，記錄所選標籤 |
| 領域文件 | 單一領域通常採根目錄的 `GLOSSARY.md` 與 `docs/adr/`。多領域 repo 可按設定使用詞彙表索引和分區文件 | `docs/agents/domain.md`，讓其他 skills 能找到詞彙表和架構決策紀錄 |

設定 skill 會先讀取專案狀態並請人確認設定，再寫入指引。`AGENTS.md` 或 `CLAUDE.md` 中的 `Agent skills` 段落提供這些資料的入口。使用外部 tracker 時，先確認代理能存取正確 repo 且具備授權。 [專案設定 skill](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/setup-matt-pocock-skills/SKILL.md)

## 從需求到交付

```text
未決問題 → grill-with-docs → 共識、領域詞彙、必要的 ADR
已確認的方案 → to-spec → tracker 裡的規格
規格、計畫或對話 → to-tickets → 可驗收的 tickets 與相依關係
可開始的工作 → implement 或 implement-spec → 程式、測試、審查結果
```

這是一條適合完整功能的組合。規模較小時可直接從既有工單進 `implement`，明確的缺陷可先用 `diagnosing-bugs`。`ask-matt` 可協助判斷要選哪個 skill。套件區分使用者主動選取的 skills，以及代理可在任務中自行挑用的 skills。前者包含 `grill-with-docs`、`to-spec`、`to-tickets` 和 `implement`，後者包含 `tdd`、`code-review` 與 `diagnosing-bugs`。 [官方 skill 索引](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/README.md#reference)

| 階段 | 輸入與操作 | 產物與人工檢查點 |
| --- | --- | --- |
| `grill-with-docs` | 給它功能構想、已有程式與未決事項。請代理依既有詞彙和程式逐題釐清 | 已確認的行為、詞彙表更新，及值得長期保留的架構決策紀錄（ADR）。人要確認領域語意及具產品影響的取捨 |
| `to-spec` | 使用已討論的內容，先確認在哪個可觀察的介面測試，再整理需求、使用者故事、實作與測試決策 | 專案 tracker 裡的 spec。送出前核對測試能看見使用者要求的結果，並確認 tracker 位置 |
| `to-tickets` | 從規格、計畫或對話切出能交付一小段完整行為的票，明確列出票的阻擋關係 | 一票一份驗收條件。核對每張票能獨立展示什麼，以及它是否真的受前票阻擋 |
| `implement` | 輸入一份 spec 或一組 tickets。使用指定的測試介面做 TDD，執行專案檢查並做程式碼審查 | 程式、行為測試、審查結果與目前分支的提交。人要確認測試覆蓋、差異與工作分支 |

更多階段細節見 [需求釐清](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/grill-with-docs/SKILL.md)、[規格](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/to-spec/SKILL.md)、[tickets](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/to-tickets/SKILL.md) 與 [實作](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/implement/SKILL.md)。

### 什麼是垂直切片與測試介面

垂直切片是可以從使用者入口一路執行的小功能。以 CSV 匯出為例，第一張票可以交付「已能讀取訂單的呼叫者可以匯出符合現有篩選的少量資料」，包含 API、必要的查詢整合、CSV 內容和測試。下一張票可在該路徑上驗證空結果與不同資料可見範圍。票的依賴由實際阻擋關係決定。

測試介面（test seam）是能在測試中呼叫、也能觀察結果的邊界，例如以現有 API 測試送出匯出請求並讀取回應。一次驗證一項行為，先讓新測試因缺少該行為而失敗，再做最小實作使測試通過，最後在測試維持通過時整理程式。`code-review` 的兩個審查面向分別是程式是否符合專案規範，以及是否忠實交付票或 spec。 [TDD skill](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/tdd/SKILL.md) · [Code review skill](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/code-review/SKILL.md)

### 何時升級到 `implement-spec`

當一份 spec 拆成多張票，且同時有幾張票的阻擋條件已解除，可以用 `implement-spec`。它用整合分支管理完成狀態，各實作者在獨立分支與 worktree 執行，整合後再讓已解除阻擋的票開始。這條路徑依賴可用的 subagents、Git 和 tracker。若大部分票共用同一個查詢或介面，循序用 `implement` 較容易控制衝突與審查成本。 [Implement Spec skill](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/implement-spec/SKILL.md)

## 訂單 CSV 匯出的操作範例

本例使用 ASP.NET Core 和本機 Markdown tracker。每一列可在 Codex 中選取相應 skill，再加上右欄的文字。

| 選取的 skill | 可直接改寫使用的提示 |
| --- | --- |
| `grill-with-docs` | 我想加訂單 CSV 匯出。請先查看既有查詢，逐題確認哪些篩選應沿用、使用者能匯出哪些資料，以及空結果的內容。 |
| `to-spec` | 把已確認的行為整理成訂單 CSV 匯出規格，先和我確認 API 層的測試介面。使用本機 Markdown tracker。 |
| `to-tickets` | 讀取訂單 CSV 匯出規格，先切出可匯出符合篩選資料的最小路徑，再補齊空結果及資料可見性的回歸條件。把阻擋關係列在各票。 |
| `implement` | 實作這個功能的可開始工單。透過現有 API 測試驗證篩選、資料可見性及空結果，最後做程式碼與規格審查。 |

本例的規格可放在 `.scratch/order-csv-export/spec.md`，tickets 放在 `.scratch/order-csv-export/issues/`，例如 `01-export-filtered-orders.md`。用 API 層測試分別確認三項條件。匯出沿用同一套查詢篩選，CSV 僅含呼叫者可讀取的訂單，零筆時仍含 CSV 欄名。若團隊後來加上匯出角色限制，先確認哪些人受影響，更新 spec 和受影響的 tickets，再加一項行為測試。 [本機 Markdown tracker 規則](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md)

## 優點與常見卡點

- **可在既有流程中局部導入。** 可以先用訪談、TDD 或審查。規模擴大後再加規格、tickets 和多代理分工。詞彙表與 ADR 能在功能完成後繼續支援日常維護。
- **需要人選擇下一步並維護脈絡。** 如果訪談只留在聊天裡，下一位實作者可能得重問。把已確認的行為寫入 spec，讓 glossary 定義長期用語、ADR 保存重要架構取捨。
- **拆票品質決定回饋速度。** 票太大，錯誤較晚被發現。票彼此高度重疊時，平行實作會增加整合成本。選擇能展示小段使用者行為的票，讓相依關係反映實際工作。

延伸閱讀 [pstack 指南](01-pstack.md)、[Spec Kit 指南](03-spec-kit.md)、[三套工作流比較](04-workflow-comparison.md)。
