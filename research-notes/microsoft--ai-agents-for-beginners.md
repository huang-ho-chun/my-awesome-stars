---
title: AI Agents for Beginners
repository_id: 895508656
repository: microsoft/ai-agents-for-beginners
category: 學習資源與教程
tags:
- 入門課程
- 繁中教材
- 多代理協作
license: MIT
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-17'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: f0de570ad689264df1af32b379bc1c1fce498363
tested: false
score: 89
priority: P2
confidence: 中
lesson_count: 18
supplement_count: 1
---

# AI Agents for Beginners｜微軟 AI 代理入門 18 課

[台灣繁中目錄](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/README.md) · [英文課程與影片](https://github.com/microsoft/ai-agents-for-beginners) · [返回九篇導覽](../dashboard/pilot-2026-12-16.md) · [回學習資源導覽](../dashboard/learning.md)

微軟這門課從 AI 助理怎麼做決定談起，接著介紹工具、搜尋、分工與記憶，最後談到瀏覽器操作、雲端部署和本機執行。每個標題都能直接開啟繁中講義。課前準備另列，不計入 18 堂正課。

## [課前準備｜跟著範例操作前要準備什麼](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/00-course-setup/README.md)

只想閱讀講義和看影片，可以直接從第一課開始。想跟著實作，這一節會帶你取得教材、準備執行範例的環境，並確認能否連上微軟的模型服務。部分練習需要 Azure 訂閱，可能產生費用。教材也列出各課額外需要的服務，方便你等到真的要做那項練習時再設定。

## [第 01 課｜什麼工作適合交給 AI 代理？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/01-intro-to-ai-agents/README.md)

以規劃旅行為例，推薦景點只需要回答問題，安排住宿卻得先查空房、比對預算，再根據結果調整選擇。這堂課從兩者的差別介紹 AI 代理如何觀察現況、選擇行動並檢查結果。你也會認識幾種代理，學會分辨哪些工作可以照固定步驟完成，哪些需要中途做判斷。

## [第 02 課｜認識代理框架與代管服務](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/02-explore-agentic-frameworks/README.md)

同樣是做一個旅遊助理，有人只想快速試用，有人需要讓整個團隊隨時使用。這堂課比較微軟的代理框架與雲端代管服務，說明模型、工具和對話紀錄如何搭配。讀完就能看懂產品介紹裡的「自行執行」與「交給平台代管」各自需要準備什麼，以及後續由誰負責維護。

## [第 03 課｜怎麼設計一個好用的 AI 助理？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/03-agentic-design-patterns/README.md)

旅遊助理記得你上次偏好早班機，這次就該自動替你選早班機嗎？課程從使用者的角度討論助理應在什麼時機出現、怎麼運用過去的經驗，以及何時該讓人做決定。這些原則也能用來挑工具，觀察它能否說明推薦理由、接受修正，並讓你在需求改變時輕鬆換方向。

## [第 04 課｜AI 如何呼叫工具取得答案？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/04-tool-use/README.md)

問助理「舊金山現在幾點」，它需要知道該查哪個城市、用什麼工具取得時間，以及怎麼解讀回傳結果。這堂課把一次工具呼叫拆成幾個步驟，帶你分清楚助理提出了查詢、工具成功執行、答案有資料支持這三件事。下次遇到查詢失敗，就比較容易找出問題出在哪一步。

## [第 05 課｜代理式檢索｜找不到答案時，如何換個方式查？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/05-agentic-rag/README.md)

檢索增強生成（RAG）讓模型先找資料再回答。代理式檢索更進一步，會判斷找到的內容夠不夠。例如你想知道筆記能否離線搜尋，第一次只查到「檔案存在本機」，就得改查搜尋索引或斷網操作說明。課程也會談到反覆查詢的限制，以及找不到可靠證據時該怎麼處理。

## [第 06 課｜如何讓 AI 的行動值得信任？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/06-building-trustworthy-agents/README.md)

當助理能讀文件、連接服務或修改資料，一次誤解就可能影響後續工作。這堂課介紹如何界定助理的任務與權限，辨認外部內容裡不該照做的指令，並安排人工確認。例如請助理整理郵件時，可以先讓它分類和擬稿，等你核對收件人與內容後，再決定哪幾封要寄出。

## [第 07 課｜把大任務拆成可以完成的小步驟](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/07-planning-design/README.md)

要安排一趟旅行，通常得先確定日期和預算，才能比較交通與住宿。課程示範如何從最終目標往回拆，找出哪些事情可以同時做、哪些需要等前一步完成。遇到航班變動時，助理也要判斷哪些安排受影響。這種規劃方式很適合用來整理一整批資料，避免其中一項失敗就全部重做。

## [第 08 課｜多個 AI 助理如何分工與交接？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/08-multi-agent/README.md)

一筆退款可能需要有人查訂單、有人確認商品狀態，再交給負責退款的人處理。這堂課用退款流程解釋群組討論、任務交接與協同篩選等合作方式。你會看到分工的好處和額外負擔，尤其是前一位只留下結論、漏掉適用條件時，下一位很容易把正確的資料用在錯誤的地方。

## [第 09 課｜後設認知｜讓助理檢查自己的做法](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/09-metacognition/README.md)

如果助理挑了最便宜的機票，卻忘記你只搭直飛航班，問題可能出在比較標準。這堂課介紹後設認知，也就是讓助理回頭檢視自己採用的策略。它可以核對最初的要求、找出遺漏的條件，再決定是否需要補查資料。你也能把這個方法用在報告校對，要求助理逐條檢查結論。

## [第 10 課｜怎麼知道 AI 助理真的有進步？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/10-ai-agents-production/README.md)

同一個問題偶爾答得漂亮，很難判斷助理長期是否可靠。這堂課介紹如何追蹤每一步花了多久、呼叫了哪些工具，以及整體成本。你會認識兩種評估方式，一種是用固定題目比較新舊版本，另一種是觀察實際使用時常出現的問題。兩者合起來，才能看出改動究竟改善了哪一環。

## [第 11 課｜MCP、A2A 和 NLWeb 各自做什麼？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/11-agentic-protocols/README.md)

這三個名稱都和 AI 對外溝通有關。MCP 讓助理取得工具與資料，A2A 讓不同代理交換任務與結果，NLWeb 則讓人或代理用自然語言查詢網站內容。用旅遊規劃來想，查自己的行事曆、請另一個助理安排交通、向旅遊網站詢問景點，分別代表三種不同的連接需求。先弄清楚要連接的是誰，就容易選對方式。

## [第 12 課｜上下文管理｜為什麼對話愈長愈容易答錯？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/12-context-engineering/README.md)

對話裡同時留著舊決定、新要求和大量參考資料，助理可能抓錯重點。課程整理出污染、分心、混淆與衝突四種常見問題。假設你已把「免費優先」改成「離線優先」，卻總收到免費雲端工具推薦，就可以先檢查舊指令是否仍被當成有效條件，再重新整理這次真正需要的資訊。

## [第 13 課｜短期與長期記憶｜哪些事值得留到下次？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/13-agent-memory/README.md)

這次出差的日期、平常偏好的交通方式、上次訂票遇到的問題，值得保存的時間各不相同。這堂課帶你了解代理如何保留當前任務的進度，並從長期紀錄中找回相關經驗。也會說明記憶需要整理與更新，避免只適用一次的要求，在往後每次安排旅行時都被當成固定偏好。

## [第 14 課｜用 Microsoft Agent Framework 串起工作流程](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/14-microsoft-agent-framework/README.md)

一個助理可以自行判斷下一步，整套工作卻常有固定順序。例如先整理資料、再交給第二位檢查，最後等人核准。這堂課用微軟的代理框架說明如何安排這些步驟，以及工作暫停後如何接續。即使沒有打算自己開發，也能從中了解挑選自動化工具時，哪些環節需要保留人工控制。

## [第 15 課｜讓 AI 操作瀏覽器與電腦](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/15-browser-use/README.md)

有些網頁每次都在同一個位置顯示下載按鈕，有些則會依帳號、彈出視窗或版面調整而改變。這堂課比較照固定步驟操作、讓代理看畫面判斷，以及兩者搭配的做法。以整理網頁資料為例，助理找到內容後，還要核對日期、金額等欄位是否正確，才能交給下一步使用。

## [第 16 課｜從個人試用到多人使用的雲端服務](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/16-deploying-scalable-agents/README.md)

自己測試時一次處理一個問題，正式開放給許多人使用後，還得面對同時湧入的請求、服務中斷與費用增加。課程以 Microsoft Foundry 為例，比較由使用端執行、交給平台代管和安排多步驟流程的差別。透過客服案例，你會看到團隊如何追蹤回應速度，決定何時需要增加處理能力。

## [第 17 課｜讓 AI 在自己的電腦上工作](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/17-creating-local-ai-agents/README.md)

這堂課用 Microsoft Foundry Local 和 Qwen 示範如何讓小型模型在電腦上查文件、呼叫工具與回答問題。它也介紹本機搜尋和雲端模型搭配的方式。評估離線工具時，可以把文件存放、搜尋和產生回答分開檢查，找出哪些步驟能在斷網時照常運作，哪些仍需要連線。這也能幫你判斷外出時要先準備好哪些資料。

## [第 18 課｜如何確認 AI 做過的事有紀錄可查？](https://github.com/microsoft/ai-agents-for-beginners/blob/f0de570ad689264df1af32b379bc1c1fce498363/translations/zh-TW/18-securing-ai-agents/README.md)

如果助理說某個動作已獲核准，事後怎麼知道核准的是哪一份內容？這堂課介紹數位簽章與可驗證的操作紀錄，說明如何將多個步驟依序串起來，檢查內容有沒有被改動。課程也提醒，紀錄完整只能回答當時留下了什麼，至於當初的判斷是否正確，仍要回頭核對原始證據。

---

[教材查核版本](https://github.com/microsoft/ai-agents-for-beginners/tree/f0de570ad689264df1af32b379bc1c1fce498363) · 依官方講義整理，部分生活情境為延伸例子，未執行課程範例。
