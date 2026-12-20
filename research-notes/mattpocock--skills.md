---
title: "Skills For Real Engineers｜Matt Pocock 工程與生產力技能"
repository: mattpocock/skills
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 349eb107553f051004ac8fb48323ba4e0e804193
tested: false
item_count: 27
---

# Skills For Real Engineers｜Matt Pocock 工程與生產力技能｜27 項

[原始清單](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/README.md) · [分類導覽](../dashboard/ai.md)

依原作者 Reference 排列。「使用者指定」需要主動提出，「助理也可主動使用」可依任務觸發。安裝時可依文件用 `npx skills@latest add mattpocock/skills` 選擇宿主和項目。需要工程流程設定時，包含 setup-matt-pocock-skills 並在目標專案執行一次。

## 工程 · 使用者指定

### 01．[ask-matt](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/ask-matt/SKILL.md)｜先判斷該使用哪項技能

當你知道工作卡在哪裡，卻搞不清楚應該先訪談、整理規格或拆成任務時，可描述現況和期望成果。這個入口會對照作者提供的使用者指令，挑出適合的下一步或組合。若手上已有規格卻沒有排定先後，便可直接詢問如何接到後續拆票流程。

### 02．[grill-with-docs](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/grill-with-docs/SKILL.md)｜邊追問邊更新專案用語

拿一段功能需求開始問答，助理會檢查專案已有的詞彙和設計決定，把確認過的用語寫進詞彙表，必要時同步更新架構決策紀錄。例如「完成」究竟指資料已收到還是已正式匯入，兩者牽涉不同的驗收方式，適合在製作功能以前先確認。

### 03．[triage](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/triage/SKILL.md)｜替待辦問題分類與分派

讓一批問題依目前狀態交給適當的處理角色，例如先補充資訊、判斷是否能重現，或交給後續負責人。大量回報夾雜改進建議時，可以先看哪幾筆缺少預期結果與操作環境，再決定要追問還是安排處理。使用前需確認追蹤系統與標籤設定。

### 04．[improve-codebase-architecture](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/improve-codebase-architecture/SKILL.md)｜用圖解報告討論架構調整

當相似修改總是牽涉許多檔案，可以讓助理整理可能需要重新劃分責任的位置，產生可在瀏覽器開啟的報告。讀者從中挑一處再深入討論，例如匯出功能是否應自己處理各種檔名規則。若只想使用現成工具，通常不用進入這類架構檢視。

### 05．[setup-matt-pocock-skills](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/setup-matt-pocock-skills/SKILL.md)｜替單一專案設定工作規則

第一次將這組工程技能用在現有專案時，先讓它確認任務追蹤位置、問題分類標籤及專案用語文件的安排。設定後再用一筆小任務確認助理會從正確位置讀取背景。不同專案可能使用不同的追蹤工具，因此作者建議按專案分開進行設定。

### 06．[to-spec](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/to-spec/SKILL.md)｜把已談妥的內容整理成規格

將目前對話已經確定的需求整理成規格並發布到專案的問題追蹤系統。適合目標、限制與驗收例子都談得差不多的時候。例如已決定匯出哪些欄位和如何命名，就能直接整理成後續工作的依據。未定事項要先標出來，這個步驟本身不會再進行訪談。

### 07．[to-tickets](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/to-tickets/SKILL.md)｜把規格拆成有依賴關係的任務

從計畫、規格或對話切出多項能各自驗收的工作，並註明哪些一定要先完成。可寫成本機文字，也能在追蹤系統建立阻擋關係。以匯出工具為例，先讓一種檔案能完整匯出與回讀，再增加其他格式，就能早一點知道整條流程是否行得通。

### 08．[implement](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/implement/SKILL.md)｜依規格或任務實作並檢查

已經知道要做哪些改動時，這項技能會依約定的測試範圍展開工作，在提交前接續程式審查。若要交給代理處理一項功能，先指定哪些輸入應該成功、哪些要清楚回報錯誤。完成後比較測試結果與原需求，確認工具使用者能看到預期的改變。

### 09．[implement-spec](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/implement-spec/SKILL.md)｜讓多項任務在同一分支整合

面對整份規格時，這個流程會整理任務之間的依賴關係，找出目前能獨立開始的部分交給不同助理，最後在同一整合分支彙整並審查。例如畫面和檔案格式可以分開處理，但匯出下載仍要一起驗收。任務彼此牽連太多時，平行執行可能反而增加協調工作。

### 10．[wayfinder](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/wayfinder/SKILL.md)｜規劃跨多次對話的大型工作

若一個計畫大到無法在同一輪對話完成，可把尚待決定的問題做成一張共用地圖，在追蹤系統逐項留下答案。像是搬移多年累積的筆記，得先釐清哪些資料要保留、哪些連結不能改，再討論轉換順序。下次接續時可以直接從還未解決的問題開始。

### 11．[retro](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/retro/SKILL.md)｜回顧助理工作環境的阻礙

一次工作結束後，回頭整理代理在哪些地方花最多時間找資料、重複確認規則或遇到缺少檢查工具的問題。它會依影響程度提出改善環境的建議。例如每次都要問測試方法，可以把已確認的指令寫進專案說明，下一輪再看相同問題是否減少。

## 工程 · 助理也可主動使用

### 12．[prototype](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/prototype/SKILL.md)｜用暫時原型確認設計方向

在正式投入開發前，先做一份可以操作的小樣品。若爭議是資料狀態如何切換，可用單一 HTML 模擬流程。若爭議在於畫面配置，可在同一入口切換不同設計。讓使用者實際找一次按鈕、改一筆資料，比只問喜不喜歡某個版面更容易看出問題。

### 13．[diagnosing-bugs](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/diagnosing-bugs/SKILL.md)｜有系統地追查錯誤

面對偶爾出現的故障或更新後變慢的功能，先建立能明確顯示失敗的檢查，再縮小觸發條件、提出可能原因並收集證據。修正後保留同一組測試，未來可以重跑。例如只有檔名含中文時才匯出失敗，應該保留一份最小樣本，避免其他功能掩蓋問題。

### 14．[research](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/research/SKILL.md)｜把調查結果寫成有來源的筆記

將具體問題交給背景助理，優先查閱可信度較高的第一手材料，最後在專案中留下含引用的 Markdown 文件。比較兩個轉檔工具時，可先指定只查作者對支援格式的說明，再把尚未實測的部分單列，日後需要追查版本差異時就能回到原始資料。

### 15．[tdd](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/tdd/SKILL.md)｜用測試帶著實作往前走

先寫出會失敗的測試，確認目前確實沒有該功能，再完成足以讓測試通過的改動，最後整理結構。每次只處理一小段能從輸入走到結果的行為。例如新增日期篩選時，先驗證起訖日期都算在內，接著再處理空白日期和跨月等例外情況。

### 16．[domain-modeling](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/domain-modeling/SKILL.md)｜用邊界案例確認共用詞彙

當同一個詞在不同文件裡有不同意思時，這項技能會用具體的例外情境追問並更新詞彙表與架構決策紀錄。例如已取消又重新建立的訂單，是同一張訂單還是兩筆紀錄？把這種判斷留下來，能讓後續的畫面、報表和測試採用一致的定義。

### 17．[codebase-design](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/codebase-design/SKILL.md)｜把複雜工作藏在簡單介面後面

為討論模組設計提供一組共同的判斷方法，重點是呼叫端只需要知道少量操作，就能使用背後較複雜的行為。以產生報表為例，呼叫者可以只指定期間和格式，細部排版交給負責輸出的模組。測試時也能直接從這個入口核對最後拿到的文件。

### 18．[code-review](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/code-review/SKILL.md)｜分開審查規格與程式品質

從指定版本開始檢視變動，分別看是否遵守專案標準，以及是否真的實現原始問題要求的行為。作者讓兩個檢視角度獨立進行，降低互相影響。若匯出檔案外觀正確卻少了一欄，檢查規格的那一輪便應明確指出缺漏並附上對應的需求。

### 19．[pr](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/pr/SKILL.md)｜整理可供審閱的變更說明

準備合併請求時，先用能說清楚差異的最小圖示或摘要呈現改動，再附上修改前後的證據及實際影響範圍。若只是介面調整，可放兩張相同尺寸的畫面。若改變資料格式，則要說明能否退回舊版，以及哪些已經產生的檔案會受到影響。

### 20．[wizard](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/engineering/wizard/SKILL.md)｜把必須親手完成的操作做成精靈

某些工作需要使用者在第三方後台設定服務或確認搬移時機，助理無法獨自完成。這項技能可以產生互動式 Bash 引導，逐步告訴操作者該看哪個畫面和如何確認成功。Windows 使用者先確認有相容的命令列環境，帳戶資料只在正確的服務入口輸入。

## 生產力 · 使用者指定

### 21．[grill-me](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/grill-me/SKILL.md)｜逐個釐清計畫中的選擇

把還有許多模糊之處的想法交給助理，請它沿著每個選擇的後果追問。例如想做收藏百科，第一步可以先確認讀者主要是要查工具、找教材，還是安排實測。不同答案會影響欄位和完成條件，適合在動手建立大量筆記以前把關鍵問題問清楚。

### 22．[handoff](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/handoff/SKILL.md)｜替下一次對話準備交接文件

將長對話中仍然有效的目標、已做決定和後續工作濃縮成一份能交給另一位助理的文件。若一批資料只處理了一半，可以先列已完成範圍、最後一個查核位置、剩餘清單與驗收方式。讀回時試著只看文件判斷下一步，便能發現還缺哪些背景。

### 23．[teach](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/teach/SKILL.md)｜讓課程跨多次對話接續

將目前目錄當作可累積進度的教學空間，讓助理依先前練習繼續教授同一項技能或概念。學習英文技術文件時，可以保存上次卡住的句子、已理解的詞彙與下一次練習目標。再次開始前先核對所在資料夾，避免把不同課程的進度混在一起。

### 24．[to-questionnaire](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/to-questionnaire/SKILL.md)｜為有決定權的人整理問卷

當一項選擇只有特定成員能回答，可以先請助理釐清問卷要給誰、需要取得哪些答案與適合的回覆方式，再整理成 Markdown。像是請使用部門確認報表欄位，就能把必填欄、選填欄和例外情況分開，讓對方自行填寫或在會議中逐題確認。

### 25．[wait-what](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/wait-what/SKILL.md)｜請助理換一種方式講清楚

當一段訊息用語太密、預設讀者知道太多背景，可以立即要求補上缺少的脈絡，並用專案詞彙表已有的名稱重新說明。例如看到「資料已同步」卻不知道是單向複製還是雙向更新，可以讓助理用一筆實際修改解釋兩端分別會發生什麼變化。

## 生產力 · 助理也可主動使用

### 26．[grilling](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/grilling/SKILL.md)｜供其他流程共用的追問方式

這是多項訪談型技能共用的提問方法，會沿著計畫中還沒有答案的分支繼續確認，直到重要條件都有明確決定。當助理正在整理需求卻發現「所有人」可能包含訪客與管理者時，就能先確認兩者有沒有不同權限，再把答案帶回原本的工作。

### 27．[writing-for-agents](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/skills/productivity/writing-for-agents/SKILL.md)｜把說明寫給下次接手的代理

整理技能文件、專案指令或被其他文件引用的說明時，會考慮代理從哪裡進入、需要知道什麼條件、何時應該改讀另一份文件。例如建立每月整理規則，可以明列輸入目錄、排除項與驗收範例，讓下一位助理即使沒有看過原始對話也能照著執行。

[官方使用說明](https://github.com/mattpocock/skills/blob/349eb107553f051004ac8fb48323ba4e0e804193/README.md) · [版本 349eb10](https://github.com/mattpocock/skills/tree/349eb107553f051004ac8fb48323ba4e0e804193) · [返回分類導覽](../dashboard/ai.md)

2026-12-20 依專案文件整理，未安裝、未執行範例。
