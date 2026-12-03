# Superpowers 工作流指南

[**superpowers**](https://github.com/obra/superpowers) 是一套給 AI 程式開發代理使用的軟體開發方法與 skills。它把需求澄清、設計確認、實作計畫、測試、審查和交付串起來。當代理辨識到適用的任務時，會依宿主支援的機制載入相關 skill。本文以 **Superpowers `v7.0.1`** 為基準。 [固定版本 README](https://github.com/obra/superpowers/blob/v7.0.1/README.md)

## 安裝與第一次使用

- **Codex App**：在側欄開啟 Plugins，於 Coding 類別找到 Superpowers，按「+」並依畫面指示安裝。 [Codex App 安裝說明](https://github.com/obra/superpowers/blob/v7.0.1/README.md#codex-app)
- **Codex CLI**：在互動介面輸入 `/plugins`，搜尋 `superpowers` 並選擇 Install Plugin。 [Codex CLI 安裝說明](https://github.com/obra/superpowers/blob/v7.0.1/README.md#codex-cli)

在目標專案開啟新工作階段，描述功能和可觀察的完成條件，例如「為既有訂單查詢新增 CSV 匯出，先確認篩選及授權規則」。可觀察代理是否先依 `brainstorming` 讀取專案脈絡、釐清需求並整理設計。Claude Code、Cursor 等宿主有各自的安裝入口。 [官方安裝索引](https://github.com/obra/superpowers/blob/v7.0.1/README.md#installation)

## 從構想到交付

```text
[釐清需求並確認設計] brainstorming
   產物：已確認的匯出行為與設計
         小變更可在聊天確認，需要保存時可寫入 docs/superpowers/specs/
   |
   +-- 視需要用 using-git-worktrees：隔離變更並建立測試基準
   |
   v
[撰寫實作計畫] writing-plans
   產物：docs/superpowers/plans/ 下的計畫，列出步驟與驗證方式
   |
   v
[實作與審查] test-driven-development
   |  每個行為依序走紅燈、綠燈、重構
   |
   +-- subagent-driven-development：逐項實作、規格審查、程式碼審查
   +-- executing-plans：在目前工作階段依序實作與驗證
   |
   產物：程式變更、測試結果與審查紀錄
   |
   v
[驗證完成條件] verification-before-completion
   產物：可重跑的驗證指令與最新執行結果
   |
   v
[分支收尾] finishing-a-development-branch
   產物：供開發者確認的整合與分支處置選項
```

| 階段 | 工作方式 | 主要產物或證據 |
| --- | --- | --- |
| 需求與設計 | `brainstorming` 釐清目標、範圍及取捨，請開發者確認設計 | 小變更可在聊天確認。需要保存的設計可寫入 `docs/superpowers/specs/` |
| 工作環境與計畫 | 確認設計後，視工作環境使用 `using-git-worktrees` 隔離變更並建立測試基準。由 `writing-plans` 拆成可驗證的工作項目 | `docs/superpowers/plans/` 下的實作計畫，列出檔案、步驟與驗證方式 |
| 實作與審查 | 選擇子代理分工或在目前工作階段執行計畫。以 `test-driven-development` 跑過紅燈、綠燈，再重構 | 程式變更、測試結果，以及按執行方式安排的審查 |
| 驗證與收尾 | `verification-before-completion` 要求用最新輸出佐證完成狀態。由 `finishing-a-development-branch` 整理整合選項 | 可重跑的驗證命令與結果，以及待確認的分支處置方式 |

工作流依任務類型調整。例如，既有缺陷可用 `systematic-debugging` 先收集證據、定位根因，再驗證修正。 [官方工作流程](https://github.com/obra/superpowers/blob/v7.0.1/README.md#the-basic-workflow) · [設計規則](https://github.com/obra/superpowers/blob/v7.0.1/skills/brainstorming/SKILL.md) · [計畫規則](https://github.com/obra/superpowers/blob/v7.0.1/skills/writing-plans/SKILL.md)

### 如何選擇執行方式

- **子代理分工** `subagent-driven-development` 需要宿主提供可用的子代理工具。每項工作由新的子代理實作，接著檢查是否符合規格、再審查程式碼品質，最後檢視整體變更。適合可按計畫逐項驗證、值得投入逐項審查成本的功能。 [子代理執行規則](https://github.com/obra/superpowers/blob/v7.0.1/skills/subagent-driven-development/SKILL.md)
- **目前工作階段執行** `executing-plans` 由目前的代理按順序完成工作，保留逐項驗證和整體審查。適合小範圍、步驟相互依賴，或宿主無法派遣子代理的情境。 [目前工作階段執行規則](https://github.com/obra/superpowers/blob/v7.0.1/skills/executing-plans/SKILL.md)

## 訂單 CSV 匯出的操作範例

以下用既有 ASP.NET Core 專案示範如何把需求寫進設計、計畫及驗收，內容依官方工作流推演。

1. **確認設計。** 檢查既有訂單查詢如何篩選及限制資料可見範圍。確認 CSV 匯出沿用相同規則，空結果仍輸出欄名。
2. **把驗收寫進計畫。** 準備符合條件且可讀、不符篩選，以及符合篩選但無權讀取的訂單。用 API 測試核對 CSV 只包含符合篩選且可讀的訂單，再用另一組無相符訂單的篩選確認只回傳欄名。
3. **按計畫實作與審查。** 先觀察新增行為測試按預期失敗，再實作直到通過。審查匯出是否重用既有查詢和授權邊界，收尾前重跑相關測試並保留輸出。

如果設計確認後又要求匯出角色，先更新設計與計畫，增加「已登入但無匯出角色時回傳 `403`」的 API 測試。再用具備匯出角色的呼叫者重驗篩選、訂單讀取權限和空結果欄名。

## 優點與常見卡點

設計與計畫有明確的確認時點。TDD 和審查讓接手者能同時核對需求、程式差異和實際測試結果。逐項使用子代理會增加上下文與審查成本，需求改動也需要同步更新相關設計、計畫及測試。Codex 上的分工能力取決於工作階段提供的工具，測試證據則取決於專案可執行的驗證方式。 [官方工作流程](https://github.com/obra/superpowers/blob/v7.0.1/README.md#the-basic-workflow) · [完成前驗證](https://github.com/obra/superpowers/blob/v7.0.1/skills/verification-before-completion/SKILL.md)

延伸閱讀 [四套工作流比較](04-workflow-comparison.md)。
