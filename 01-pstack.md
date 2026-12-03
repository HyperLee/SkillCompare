# pstack 工作流指南

pstack 把工程任務交給一套依目的選擇的工作手冊（playbook）。在 Codex 裡，開發者先給目標、限制和可觀察的完成條件。`poteto-mode` 選擇工作手冊，主代理負責實作、分工和驗收，最後交代成果、證據和缺口。這套方式特別適合需要查明根因、比較設計方案，或在實際應用上確認行為的任務。

本指南以 HyperLee 維護的 **pstack for Codex** 提交 `c0dcded` 為基準。移植源自 Lauren Tan（poteto）的 Cursor 插件 `0.15.43`，該提交的移植紀錄另有比對上游 `0.15.44`。58 個主要 skills、22 個 playbooks、24 個工程原則皆為此 Codex 版本的盤點。 [官方 Cursor pstack](https://github.com/cursor/plugins/tree/main/pstack) · [Codex 移植版](https://github.com/HyperLee/pstack/tree/c0dcded4c70b16c311212bbf2bb0b680b611a9c7) · [移植紀錄](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/codex-migration.md)

## 安裝與第一次使用

基本安裝需要 Python 3.9 以上、Git 和支援 skills 的 Codex。此基準的驗證環境為 macOS，指南以 macOS／Linux 的 POSIX 環境為主。原生 Windows 的安裝及進階工具行為仍待驗證。 [安裝指南](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/01-setup.md) · [驗證紀錄](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/verification.md)

用終端機取得 Codex 移植版。以下示範固定在本指南的來源基準。

```bash
git clone https://github.com/HyperLee/pstack.git
cd pstack
git checkout --detach c0dcded4c70b16c311212bbf2bb0b680b611a9c7
```

在 pstack 來源目錄選擇一種安裝方式。先用 `--dry-run` 預覽安裝範圍和衝突。

```bash
python3 scripts/install-skills.py --user --dry-run
python3 scripts/install-skills.py --user
```

個人安裝在 `~/.agents/skills/` 建立指向來源 checkout 的連結，適合自己跨專案使用。保留來源目錄，連結才有有效的目標。團隊要共用固定版本時，可以改用專案安裝。以下的 `/path/to/your/repo` 要換成開發專案的絕對路徑。

```bash
python3 scripts/install-skills.py --project "/path/to/your/repo" --dry-run
python3 scripts/install-skills.py --project "/path/to/your/repo"
```

專案安裝會將套件放在 `.codex/pstack/`，並在 `.agents/skills/` 建立相對連結。團隊要共用安裝結果時，應一併納入版本控制。同名 skill 同時存在於個人與專案層級時，先在 Codex 的 skill 選擇介面確認來源。 [安裝方式與衝突行為](https://github.com/HyperLee/pstack/tree/c0dcded4c70b16c311212bbf2bb0b680b611a9c7#安裝)

開啟目標專案後，在 Codex 聊天選取 `$poteto-mode`。使用預設值即可上手。需要控制推理預算、模型或 worker 數量時，再使用 `$setup-pstack`。設定檔依專案 `.codex/pstack.json`、個人 `~/.codex/pstack.json`、套件預設的順序選取。套件預設讓角色繼承目前聊天的模型與推理設定，同時最多三個 workers，實際容量由執行環境決定。 [設定與角色](https://github.com/HyperLee/pstack/tree/c0dcded4c70b16c311212bbf2bb0b680b611a9c7#模型推理預算與設定檔)

## 主代理怎麼處理一項任務

```text
目標、限制、完成條件
  → 判斷任務類型並選擇 playbook
  → 讀現有程式、資料形狀與約束
  → 設計、實作或調查，依需要分派獨立工作
  → 核對實際結果與完成條件
  → 交付變更、驗證證據與待確認事項
```

```text
[選擇工作手冊] $poteto-mode
   輸入：功能目標、限制與完成條件
   產物：本例選用 feature playbook，整理任務步驟與驗收條件
   |
   v
[探查與設計]
   產物：既有查詢、篩選與授權邊界的整理，以及修改範圍
   |
   +-- 有介面取捨時用 architect：整理候選方案與選擇理由
   |
   v
[小步實作與分工]
   產物：可執行的 CSV 匯出路徑、程式變更與測試
   |
   +-- 有獨立工作時可分派，再由主代理核對各自的回報
   |
   v
[驗證與交付]
   產物：驗證指令、篩選／可見範圍／空結果的實測結果、
         變更位置與待確認事項
   |
   +-- 缺少可重跑的應用驗證時，可用 create-verification-skill
       建立 verify-<app>，記錄啟動、操作與觀察方式
```

| 階段 | 輸入與代理行動 | 產物與人工檢查點 |
| --- | --- | --- |
| 選擇工作手冊 | 讀取目標與限制。新功能走 feature，缺陷走 bug fix，結構調整走 refactoring | 任務步驟與完成條件。對照路由是否符合原意，例如既有行為是否應維持 |
| 探查與設計 | 新功能先查現有介面、資料形狀和責任邊界。介面有實質取捨時使用 `architect` | 受影響範圍、候選方案和選擇理由。由人確認產品取捨 |
| 實作與分工 | 以可驗證的小單位改動。可獨立的探索、測試或寫入工作再交給子代理 | 程式變更、測試與子代理回報。主代理核對每份回報的範圍、基準和結果 |
| 驗證與交付 | 用專案既有的測試與應用操作確認需求、失敗情境及回歸。依任務授權處理 PR | 指令、測試結果、可觀察行為及缺口。審查時把每個完成條件對到一筆證據 |

若專案沒有可重跑的驗證方式，可在有需要時用 `create-verification-skill` 建立 `verify-<app>`。這類專案 skill 記錄如何啟動應用、在哪裡操作，以及如何觀察結果與副作用。Bug fix 的典型證據是修復前可重現、修復後同一條路徑可通過。效能工作則需要可比較的基準。 [Feature playbook](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/skills/poteto-mode/playbooks/feature.md) · [驗證與交付](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/06-verify-and-ship.md)

### 何時用多代理

| Skill | 適用情境 | 要交回給主代理的內容 |
| --- | --- | --- |
| `swarm` | 要擴大覆蓋範圍，例如同時檢查查詢、授權與 API 測試 | 各自負責的範圍、結果、證據和缺口 |
| `arena` | 同一個設計問題有兩種以上值得驗證的解法 | 獨立提出的候選方案、比較依據與可整合的部分 |
| `interrogate` | 要審查某項變更是否存在能重現的缺陷 | 具體反例、觸發條件和確認結果 |

寫入工作使用各自的 worktree，或在適用時使用隔離的輸出位置，由主代理整合。子代理數量不足時可分批。若工具完全不可用，可循序完成探索並註明獨立性缺口。若獨立驗證是交付條件，該條件仍須補齊。同模型的兩次獨立嘗試仍屬同模型驗證。 [設計與分工指南](https://github.com/HyperLee/pstack/blob/c0dcded4c70b16c311212bbf2bb0b680b611a9c7/docs/guide/04-design.md)

## 訂單 CSV 匯出的操作範例

在既有 ASP.NET Core 專案的 Codex 聊天輸入以下範例。這是新功能，預期會選擇 feature 工作手冊。

```text
$poteto-mode 在既有 ASP.NET Core 訂單查詢加上 CSV 匯出。匯出沿用
既有查詢篩選，只含呼叫者可讀取的訂單，空結果保留 CSV 欄名。
先找出可重用的查詢和存取控制邊界，再做小步實作。請執行 API 層
驗證，逐一回報這三項條件的觀察結果。
```

1. **讀現有查詢。** 找出篩選如何解析、資料可見性在哪一層決定、既有 JSON 查詢是否可直接與匯出重用查詢邏輯。主代理確認修改範圍。
2. **定義可驗證的小單位。** 先接通一條最小匯出路徑，再加入沿用篩選和可見範圍的行為驗證。共用查詢由一個實作者負責。有人力與工具時，可另外分派唯讀回歸審查。
3. **驗證 API。** 用匹配條件且可讀取的訂單、匹配但不可讀取的訂單，以及不符合條件的訂單做對照。再用回傳零筆的篩選條件確認 CSV 只有欄名。
4. **交付。** 記錄變更位置、測試指令、三個條件的實際結果與任何未驗證範圍。若後續又新增匯出角色限制，把新條件納入完成條件，再回到既有授權邊界和回歸檢查。

## 平台差異、優點與常見卡點

| 平台 | 入口與能力重點 |
| --- | --- |
| Cursor 上游 | 透過 `/add-plugin pstack` 安裝，使用 `/setup-pstack`、`/poteto-mode`。可運用 Cursor 的 Custom Modes、`/loop` 和當前環境提供的其他整合 |
| Claude Code 上游適配 | 透過 `cursor/plugins` marketplace 安裝，使用 `/pstack:poteto-mode` 等具有命名空間的入口。需要 Cursor 專屬能力的步驟由適配層標示略過 |
| Codex 移植 | 使用原生 skill 選擇和當前可用子代理。PR 監看依任務內可用工具運作，Slack、tracker、webhook 等範本需另行接線 |

**優點**在於使用者用一個入口就能描述不同類型的工程工作，主代理可依任務選擇合適的證據。調查與實作的隔離，以及驗收時能重跑的指令，讓有爭議的結果更容易複核。

**代價**在於獨立代理、設計比較與實際驗證都會消耗額外時間和 token。若任務很小，可只用相關 skill 或縮小分工。若 CLI、測試環境或必要整合未就緒，須將其列為驗證或交付缺口。需要多次跨聊天接手時，應把關鍵決策與證據指向提交、專案文件或交接紀錄。 [上游安裝說明](https://github.com/cursor/plugins/blob/e58dd043600587dbaf58ba315e7f2b38373eeb43/pstack/README.md) · [Codex 平台限制](https://github.com/HyperLee/pstack/tree/c0dcded4c70b16c311212bbf2bb0b680b611a9c7#能力與限制)

延伸閱讀 [Matt Pocock Skills 指南](02-matt-pocock-skills.md)、[Spec Kit 指南](03-spec-kit.md)、[三套工作流比較](04-workflow-comparison.md)。
