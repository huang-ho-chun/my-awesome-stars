---
title: "Agentic AI 繁中學習地圖"
repository: WenyuChiou/awesome-agentic-ai-zh
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: d3439742a85cdb15ca2db57db8113f067e803a2e
tested: false
lesson_count: 19
---

# Agentic AI 繁中學習地圖｜19 單元

[原始目錄](https://github.com/WenyuChiou/awesome-agentic-ai-zh#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

沿用官方課程地圖，先列共用基礎與 CLI 路線，再列建構者路線。兩條路線共用的第 5、8 階段各介紹一次，另列五份角色練習及結業專題。

## [階段 00｜基礎準備](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/00-foundations.md)

從查詢一個 GitHub 帳號的追蹤者人數開始，練習讀取服務傳回的 JSON 資料、辨認欄位，再用 Git 保存自己的進度。這個小任務能幫你分辨取得資料、讀懂資料與保存修改三件事，之後串接模型或其他工具時，就比較容易找到問題出在哪一層。

## [階段 01｜語言模型基礎](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/01-llm-basics.md)

這一階段讓你從本機或雲端模型選擇一個入口，透過程式送出問題並讀取模型的回覆。可以拿同一句問題重複嘗試，觀察哪些內容保持一致、哪些會變動。進一步比較兩種使用方式需要的設備、網路與帳號條件，選出適合自己的練習環境。

## [階段 02｜提示設計](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/02-prompt-engineering.md)

拿同一個問題分別用直接提問、附上範例和要求分步處理等方式測試，觀察回答是否更符合需求。像是從一段會議紀錄找待辦事項，可以先示範負責人與期限該如何呈現，再檢查模型遇到原文沒提日期的情況，是否會自行填入不存在的時間。

## [階段 A1｜選一個命令列代理](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/tracks/cli/A1-cli-intro.md)

第一次讓助理接觸專案，可以從讀取指定檔案、描述內容開始，再讓它只改一行，最後查看變更與還原方式。這一單元讓人熟悉命令列代理的基本互動，理解看得到檔案和實際修改檔案之間的差別，也能學會核對工作範圍是否符合要求。

## [階段 A2｜建立可重複的流程](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/tracks/cli/A2-cli-workflow.md)

同樣的整理規則每次都重新交代，很容易漏掉其中一項。這一單元示範把常用規則寫在專案裡，再換一個任務確認助理能否繼續遵守。可以拿檔名格式或繁體中文用詞來試，檢查規則在哪些情況會被讀取，哪些要求仍然需要當次補充。

## [階段 05｜Claude Code 生態](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/05-claude-code-ecosystem.md)

把常用操作寫成可重複使用的技能，能讓助理在遇到相同類型的任務時遵循固定步驟。這一階段同時介紹如何透過 MCP 連接工具。可以拿資料整理流程來分辨，哪些要求屬於工作方法，哪些功能必須接上真正能取得資料的外部服務。

## [階段 A3｜接進真實工作](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/tracks/cli/A3-cli-production.md)

在正式專案試用代理前，先給它一個只能查看資料的任務，例如檢查文件是否都有來源連結。這一單元重視操作範圍與檢查紀錄，可以練習比對它實際查看的資料、提出的結論和原始要求，確認沒有改檔也能交出可供判斷的結果。

## [階段 08｜代理操作介面](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/08-agent-interfaces.md)

代理透過瀏覽器工作時，網址、頁面狀態和按鈕名稱都可能影響下一步。這一階段從開啟示範頁與核對網址開始，延伸到動作前的條件檢查。遇到兩個名稱相同的按鈕時，可以觀察代理是否會先確認所在區塊，避免把操作送往錯誤的位置。

## [階段 03｜工具使用與第一個代理迴圈](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/03-tool-use-and-hello-agent.md)

查詢台北現在的氣溫，需要取得最新觀測資料。這堂課從檢查城市名稱、呼叫天氣工具到讀回結果，帶你了解代理怎麼決定下一步。加入查詢次數限制後，還能觀察當服務沒有回覆時，系統如何結束工作並保留足夠資訊供人判斷。

## [階段 04｜流程圖與代理框架](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/04-agent-frameworks.md)

寫一份草稿之前是否需要先查資料，可以用兩條不同路徑來表達。這一階段先把條件、分支和共同的確認步驟畫出來，再透過框架安排實際執行。可比較兩條路線抵達人工確認時各自保留哪些內容，看看查詢結果是否確實進入草稿。

## [階段 06｜記憶與文件檢索](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/06-memory-rag.md)

想知道助理的回答根據哪一份文件，可以先看它搜尋到了哪些片段，再比對最後的引用。本階段介紹記憶和檢索增強生成，適合拿一份有新舊版本的說明書練習。若兩版規則不同，便能檢查問題發生在文件挑選、內容理解還是答案整理。

## [階段 07｜代理上線工程](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/07-multi-agent-production.md)

會議摘要寫完後，還有檢查完整性、請人核准和寄送等工作。這一階段談如何留下執行紀錄、評估輸出、安排暫停點和保存進度。可想像在核准後突然斷線，重新開始時應能確認哪些動作已經完成，避免漏寄或重複寄送同一封信。

## [階段 07.5｜進階設計](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/stages/07.5-advanced-agentic-concepts.zh-Hans.md)

增加一位檢查者或一輪修訂，到底改善哪些問題？這一階段讓你用相同的一批案例，比較新增步驟前後的結果。可將漏掉重要數字、誤判人名、錯引出處等錯誤分開記錄，同時觀察額外花費的時間，判斷新設計是否適合日常工作。

## [角色練習｜研究人員](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/branches/for-researcher.md)

從文獻回顧裡挑出一個帶有數字的句子，回到原始研究查看它在衡量什麼。這份練習協助讀者核對研究對象、計算方式和適用範圍，避免只看到相同數字就認為引用正確。若原文使用不同的分母，也能藉此練習調整敘述並留下可回查的依據。

## [角色練習｜開發者](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/branches/for-developer.md)

請助理修改專案說明中的一句話，並把允許修改的範圍說清楚。練習重點是看懂修改前後的差異，確認除了指定句子以外，其他文字、格式和檔案都維持原樣。這種小型任務也適合剛開始使用代理的人，熟悉如何審閱成果後再決定是否採用。

## [角色練習｜教師](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/branches/for-teacher.md)

利用十五分鐘的影子實驗，練習讓助理把科學概念轉成課堂活動。可以檢查材料是否容易準備、學生能否實際觀察差異，以及最後的解釋是否符合實驗條件。若助理把推測寫成確定結論，便需要回到觀察紀錄，重新區分現象與可能原因。

## [角色練習｜知識工作者](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/branches/for-knowledge-worker.md)

用一份會議紀錄整理工作清單，逐一找出負責人、完成期限和原文依據。這份練習尤其適合檢查助理是否把討論中的意見誤當成已確定的分工。遇到沒有指定人選或只提到大概時間的工作，可以先標記待確認，保留後續追問的空間。

## [角色練習｜日常使用者](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/branches/for-everyday-users.md)

從一段口語安排寫出提醒草稿，例如「下次出門記得帶書」。這份練習讓你注意原句有沒有提供確切日期和時間，以及助理是否自行補上沒有提過的細節。把草稿和原話放在一起看，就能知道還需要補問什麼，才適合建立真正的提醒。

## [專題｜結業專題](https://github.com/WenyuChiou/awesome-agentic-ai-zh/blob/d3439742a85cdb15ca2db57db8113f067e803a2e/CAPSTONE.md)

完成共用基礎和選擇的學習路線後，可以透過結業專題把零散練習串成一項完整工作。先界定要處理的問題、可使用的資料和預期成果，再留下能讓其他人核對的輸出。可挑自己常重複做的任務，記錄在哪些地方還需要人工判斷或修改。

查核於 2026-12-18 · [目錄版本](https://github.com/WenyuChiou/awesome-agentic-ai-zh/tree/d3439742a85cdb15ca2db57db8113f067e803a2e) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
