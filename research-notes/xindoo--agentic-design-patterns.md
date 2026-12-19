---
title: "Agentic Design Patterns 中文譯本"
repository: xindoo/agentic-design-patterns
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: bd9162fa015e1e57941b8fe679b1ecdd096d1a09
tested: false
lesson_count: 21
---

# Agentic Design Patterns 中文譯本｜21 單元

[原始目錄](https://github.com/xindoo/agentic-design-patterns#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

這是 xindoo 整理的中文譯本，章名改用台灣常用術語。以下依 21 種設計模式排列，可直接開啟單章譯文。

## [第 01 章｜提示鏈](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%201_%20Prompt%20Chaining.md)

先要求助理從逐字稿擷取決議，再把每項決議對回原句，最後才整理成表格。如果姓名在第一步就錯了，後面再漂亮的表格也無法修復來源。這章說明如何讓前一步的結果成為下一步的輸入，並在交接時保留足以追查錯誤的資訊。

## [第 02 章｜路由](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%202_%20Routing.md)

客服收到「帳單金額不對」和「無法登入」兩種問題，適合查詢的資料與後續處理人員都不同。本章介紹如何辨認請求類型，將問題交給合適的處理流程。若一句話裡同時出現兩個要求，也可以藉此思考何時先請對方釐清，避免漏掉其中一項。

## [第 03 章｜平行處理](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%203_%20Parallelization.md)

整理多份月報時，每份報告的數字可以分開擷取，但年度總計得等資料到齊。本章介紹如何找出彼此獨立的工作，讓它們同時進行，並在彙整時核對來源。若其中一個月失敗，報告應該能標出缺漏，避免把不完整的加總當成全年結果。

## [第 04 章｜反思與修訂](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%204_%20Reflection.md)

一份自動產生的摘要可能語句通順，卻把會議中尚未通過的提案寫成決議。這章把起草、檢查與修訂拆開，示範如何讓第二輪檢查針對具體問題提出回饋。可以逐版記錄修復了哪些錯誤、是否引入新資訊，也要事先訂好結束修訂的條件。

## [第 05 章｜工具使用](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%205_%20Tool%20Use.md)

遇到需要即時資訊、精確計算或外部資料的問題，模型要能選對工具、提供有效參數，再根據實際回應作答。本章解釋這些步驟。以搜尋活動時間為例，查不到官方日期和確認活動取消是兩種情況，報告結果時仍需保留這個差別。

## [第 06 章｜任務規劃](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%206_%20Planning.md)

若目標是完成一篇有出處的比較報告，先列出各自的比較對象、要查的欄位與交付格式，才能判斷進度。這章介紹如何把目標拆成可執行的步驟，遇到來源缺頁或資料格式不同時，再依已取得的證據修改計畫，保留仍能使用的部分。

## [第 07 章｜多代理協作](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%207_%20Multi-Agent%20Collaboration.md)

由一個助理搜尋資料、一個比對證據、另一個寫稿，能讓每位成員專注處理不同需求。這章說明角色、訊息與交接順序如何影響結果。當兩位成員查到不同的活動日期時，負責整合的人需要看見原文和版本，才有辦法釐清差異。

## [第 08 章｜記憶管理](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%208_%20Memory%20Management.md)

在同一次訂票對話中，助理需要記住乘客指定的出發地與日期，但日期通常不適合沿用到下一趟旅行。本章介紹工作狀態和跨次記憶的差異。可沿著資料被寫入、更新和讀出的時機，確認更改日期後舊資料是否還會干擾新的查詢結果。

## [第 09 章｜學習與調整](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%209_%20Learning%20and%20Adaptation.md)

代理每次做完工作都可能收到分數、人工意見或失敗訊息。本章說明如何利用這些訊號來改變後續做法。假設報表常漏算退款，可以先保留有退款和沒有退款的兩套樣本，比較調整前後的正確率，確認修好一種情況時仍能處理另一種。

## [第 10 章｜模型上下文協定 MCP](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2010_%20Model%20Context%20Protocol%20%28MCP%29.md)

助理如果要讀取檔案、查詢服務或使用其他工具，需要知道工具能做什麼以及參數怎麼填。這章介紹 MCP 如何協助用戶端與伺服器交換這些資訊。可以用列出資料夾為例，分辨連線失敗、沒有提供該工具與查詢結果為空的差異。

## [第 11 章｜目標設定與監控](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2011_%20Goal%20Setting%20and%20Monitoring.md)

請助理「把資料整理好」很難判斷何時可以停下。把要求改成每個收藏條目都要有標題、日期和可追溯的來源，就能逐項檢查。本章討論如何訂出可觀察的完成條件，在反覆執行時記錄進度，碰到無法補齊的項目也能具體回報。

## [第 12 章｜例外處理與復原](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2012_%20Exception%20Handling%20and%20Recovery.md)

一次網路逾時可能值得重試，但是請求已送出、回覆卻遺失時，直接重送可能造成重複紀錄。這章介紹如何辨認失敗狀態，考慮替代服務、回到先前進度或停止工作。可以拿寄送通知當例子，檢查系統能否先確認上次是否成功。

## [第 13 章｜人工參與](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2013_%20Human-in-the-Loop.md)

客服助理可以先找出訂單和退款條件，再交由人員確認是否核准。本章介紹如何把人工判斷放在真正需要決策的地方，並保存接手所需的資訊。學習時可以寫出一份確認畫面應包含的欄位，想想使用者拒絕後，任務該退回哪一步。

## [第 14 章｜知識檢索](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2014_%20Knowledge%20Retrieval%20%28RAG%29.md)

要依內部規章回答請假問題，助理得先找到適用對象、有效日期和相符條文，再根據這些材料整理答案。這章介紹檢索增強生成的基本流程。若答案引用了過期版本，可以分別查看索引、檢索結果和最後引用的段落來定位問題。

## [第 15 章｜代理間通訊](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2015_%20Inter-Agent%20Communication%20%28A2A%29.md)

兩個分開運行的助理若要合作，先要知道對方能處理什麼、如何交付要求與回報結果。本章以 A2A 說明這類溝通需求。以天氣助理為例，城市、查詢日期和回傳單位都需要對齊，長時間任務還要能分清進度通知與正式結果，避免把尚在處理的請求誤判為完成。

## [第 16 章｜資源配置](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2016_%20Resource-Aware%20Optimization.md)

處理一批長短不一的文章時，簡單的格式整理和需要多方查證的分析，值得投入的運算時間不同。本章討論如何在成本、等待時間和結果品質之間分配資源。可比較兩種處理做法的總花費、失敗重跑次數及需要人工補救的時間。

## [第 17 章｜推理技巧](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2017_%20Reasoning%20Techniques.md)

遇到需要整合條件或檢查數值的題目，可以先分出已知條件、待查資料和可直接驗算的部分。本章介紹多種解題與自我修正方法。拿旅費試算來說，檢查每項幣別、匯率日期與合計，比單看助理是否寫出很長的解釋更能確認答案。

## [第 18 章｜行為限制與檢查](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2018_%20Guardrails_Safety%20Patterns.md)

假設助理只應查詢一個指定資料夾，即使文件內出現要求更改其他檔案的文字，也要依照原本的工作範圍處理。本章討論輸入、工具動作與輸出各自適合放哪些檢查。可以比較明確規則和模型判斷，觀察兩者在哪些情況會漏判。

## [第 19 章｜評估與監測](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2019_%20Evaluation%20and%20Monitoring.md)

一個問答系統答對幾道示範題，仍可能在文件更新後漏掉重要條款。本章說明如何建立測試案例、觀察實際使用情形並比較不同版本。可以同時保留答案、引用段落及判定理由，當人工與模型評分不一致時，就能回頭找出分歧。

## [第 20 章｜優先順序](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2020_%20Prioritization.md)

當待處理的工作佇列同時有臨近截止的報告、耗時的轉檔和等待他人確認的請求，代理需要決定先處理哪些工作。本章討論急迫性、影響範圍與前置條件的關係。可試著插入一項緊急任務，再檢查原本較不急的事項是否仍有機會完成。

## [第 21 章｜探索與發現](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Chapter%2021_%20Exploration%20and%20Discovery.md)

面對沒有固定答案的研究問題，代理可以先提出多個可能方向，再依觀察結果縮小範圍。這章說明探索過程中產生候選、驗證和記錄結果的關係。若在比較資料整理方法，可以保留失敗嘗試及其條件，讓下一輪知道哪些方向尚未試過。

### 附錄與補充教材

- [Appendix A  Advanced Prompting Techniques](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20A_%20Advanced%20Prompting%20Techniques.md)
- [Appendix B - AI Agentic Interactions  From GUI to Real world environment](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20B%20-%20AI%20Agentic%20Interactions_%20From%20GUI%20to%20Real%20world%20environment.md)
- [Appendix C - Quick overview of Agentic Frameworks](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20C%20-%20Quick%20overview%20of%20Agentic%20Frameworks.md)
- [Appendix D - Building an Agent with AgentSpace (on-line only)](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20D%20-%20Building%20an%20Agent%20with%20AgentSpace%20%28on-line%20only%29.md)
- [Appendix E - AI Agents on the CLI](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20E%20-%20AI%20Agents%20on%20the%20CLI.md)
- [Appendix F  - Under the Hood  An Inside Look at the Agents' Reasoning Engines](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20F%20%20-%20Under%20the%20Hood_%20An%20Inside%20Look%20at%20the%20Agents%27%20Reasoning%20Engines.md)
- [Appendix G -  Coding agents](https://github.com/xindoo/agentic-design-patterns/blob/bd9162fa015e1e57941b8fe679b1ecdd096d1a09/chapters/Appendix%20G%20-%20%20Coding%20agents.md)

查核於 2026-12-18 · [目錄版本](https://github.com/xindoo/agentic-design-patterns/tree/bd9162fa015e1e57941b8fe679b1ecdd096d1a09) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
