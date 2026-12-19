---
title: "Agentic Design Patterns 實作教材"
repository: evoiz/Agentic-Design-Patterns
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: e11e6fbd9d3d1d747edbf1f151d32f58480b55fc
tested: false
lesson_count: 21
---

# Agentic Design Patterns 實作教材｜21 單元

[原始目錄](https://github.com/evoiz/Agentic-Design-Patterns#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

這份教材提供全書 PDF 和各章 Notebook。與 [中文譯本](xindoo--agentic-design-patterns.md) 共用模式解說，另標出每章的練習版本，標題連至該章第一份練習。

## [第 01 章｜提示鏈](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_01_Prompt_Chaining_%28Code_Example%29.ipynb)

先要求助理從逐字稿擷取決議，再把每項決議對回原句，最後才整理成表格。如果姓名在第一步就錯了，後面再漂亮的表格也無法修復來源。這章說明如何讓前一步的結果成為下一步的輸入，並在交接時保留足以追查錯誤的資訊。兩份範例分別提供一般流程與 JSON 交接方式，可對照欄位如何傳遞。

## [第 02 章｜路由](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_02_Routing_%28Google_ADK%29.ipynb)

客服收到「帳單金額不對」和「無法登入」兩種問題，適合查詢的資料與後續處理人員都不同。本章介紹如何辨認請求類型，將問題交給合適的處理流程。若一句話裡同時出現兩個要求，也可以藉此思考何時先請對方釐清，避免漏掉其中一項。可以並排閱讀 Google ADK、LangGraph 和 OpenRouter 的路由練習。

## [第 03 章｜平行處理](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_03_Parallelization_%28Google_ADK%29.ipynb)

整理多份月報時，每份報告的數字可以分開擷取，但年度總計得等資料到齊。本章介紹如何找出彼此獨立的工作，讓它們同時進行，並在彙整時核對來源。若其中一個月失敗，報告應該能標出缺漏，避免把不完整的加總當成全年結果。此處有 ADK 和 LangChain 兩個版本，可比較如何彙整各支線結果。

## [第 04 章｜反思與修訂](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_04_Reflection_%28ADK%29.ipynb)

一份自動產生的摘要可能語句通順，卻把會議中尚未通過的提案寫成決議。這章把起草、檢查與修訂拆開，示範如何讓第二輪檢查針對具體問題提出回饋。可以逐版記錄修復了哪些錯誤、是否引入新資訊，也要事先訂好結束修訂的條件。可以從反覆修訂的練習開始，再對照 ADK 與 LangChain 版本。

## [第 05 章｜工具使用](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28CrewAI%29.ipynb)

遇到需要即時資訊、精確計算或外部資料的問題，模型要能選對工具、提供有效參數，再根據實際回應作答。本章解釋這些步驟。以搜尋活動時間為例，查不到官方日期和確認活動取消是兩種情況，報告結果時仍需保留這個差別。相關教材包含網頁搜尋、Vertex AI Search、程式執行及不同框架。

## [第 06 章｜任務規劃](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_06_Planning_%28Code_Example%29.ipynb)

若目標是完成一篇有出處的比較報告，先列出各自的比較對象、要查的欄位與交付格式，才能判斷進度。這章介紹如何把目標拆成可執行的步驟，遇到來源缺頁或資料格式不同時，再依已取得的證據修改計畫，保留仍能使用的部分。本章有一般規劃與 Deep Research API 兩份教材。

## [第 07 章｜多代理協作](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_AgentTool%29.ipynb)

由一個助理搜尋資料、一個比對證據、另一個寫稿，能讓每位成員專注處理不同需求。這章說明角色、訊息與交接順序如何影響結果。當兩位成員查到不同的活動日期時，負責整合的人需要看見原文和版本，才有辦法釐清差異。多份 ADK 與 CrewAI 教材涵蓋協調、依序執行、平行分工等做法。

## [第 08 章｜記憶管理](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28ADK_Explicit_State_Update%29.ipynb)

在同一次訂票對話中，助理需要記住乘客指定的出發地與日期，但日期通常不適合沿用到下一趟旅行。本章介紹工作狀態和跨次記憶的差異。可沿著資料被寫入、更新和讀出的時機，確認更改日期後舊資料是否還會干擾新的查詢結果。本章分別提供狀態更新、工作階段、記憶服務和 LangGraph 等範例。

## [第 09 章｜學習與調整](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_09_Adaptation_%28OpenEvolve%29.ipynb)

代理每次做完工作都可能收到分數、人工意見或失敗訊息。本章說明如何利用這些訊號來改變後續做法。假設報表常漏算退款，可以先保留有退款和沒有退款的兩套樣本，比較調整前後的正確率，確認修好一種情況時仍能處理另一種。配套練習以 OpenEvolve 為例，適合觀察候選解與評估結果之間的關係。

## [第 10 章｜模型上下文協定 MCP](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28ADK_FastMCP_Server%29.ipynb)

助理如果要讀取檔案、查詢服務或使用其他工具，需要知道工具能做什麼以及參數怎麼填。這章介紹 MCP 如何協助用戶端與伺服器交換這些資訊。可以用列出資料夾為例，分辨連線失敗、沒有提供該工具與查詢結果為空的差異。教材涵蓋 FastMCP 服務端、用戶端與檔案系統整合。

## [第 11 章｜目標設定與監控](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_11_Goal_Setting_%28Iteration%29.ipynb)

請助理「把資料整理好」很難判斷何時可以停下。把要求改成每個收藏條目都要有標題、日期和可追溯的來源，就能逐項檢查。本章討論如何訂出可觀察的完成條件，在反覆執行時記錄進度，碰到無法補齊的項目也能具體回報。迭代範例可以用來觀察每次執行後距離目標還有多遠。

## [第 12 章｜例外處理與復原](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_12_Exception_Handling_%28Fallback%29.ipynb)

一次網路逾時可能值得重試，但是請求已送出、回覆卻遺失時，直接重送可能造成重複紀錄。這章介紹如何辨認失敗狀態，考慮替代服務、回到先前進度或停止工作。可以拿寄送通知當例子，檢查系統能否先確認上次是否成功。配套練習聚焦主要做法失敗時的備援選擇。

## [第 13 章｜人工參與](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_13_Human_in_the_Loop_%28Customer_Support%29.ipynb)

客服助理可以先找出訂單和退款條件，再交由人員確認是否核准。本章介紹如何把人工判斷放在真正需要決策的地方，並保存接手所需的資訊。學習時可以寫出一份確認畫面應包含的欄位，想想使用者拒絕後，任務該退回哪一步。練習採用客服場景，可觀察人工確認與自動處理的交接。

## [第 14 章｜知識檢索](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_14_Knowledge_Retrieval_%28RAG_Google_Search%29.ipynb)

要依內部規章回答請假問題，助理得先找到適用對象、有效日期和相符條文，再根據這些材料整理答案。這章介紹檢索增強生成的基本流程。若答案引用了過期版本，可以分別查看索引、檢索結果和最後引用的段落來定位問題。範例涵蓋 Google 搜尋、LangChain 與 Vertex AI。

## [第 15 章｜代理間通訊](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_15_Inter_Agent_%28A2A%29.ipynb)

兩個分開運行的助理若要合作，先要知道對方能處理什麼、如何交付要求與回報結果。本章以 A2A 說明這類溝通需求。以天氣助理為例，城市、查詢日期和回傳單位都需要對齊，長時間任務還要能分清進度通知與正式結果。可搭配天氣機器人的能力卡片、同步請求與串流教材。

## [第 16 章｜資源配置](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_16_Resource_Optimization_%28Code_Snippets%29.ipynb)

處理一批長短不一的文章時，簡單的格式整理和需要多方查證的分析，值得投入的運算時間不同。本章討論如何在成本、等待時間和結果品質之間分配資源。可比較兩種處理做法的總花費、失敗重跑次數及需要人工補救的時間。教材提供資源最佳化片段與搜尋範例。

## [第 17 章｜推理技巧](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_17_Reasoning_%28CoT_Prompt%29.ipynb)

遇到需要整合條件或檢查數值的題目，可以先分出已知條件、待查資料和可直接驗算的部分。本章介紹多種解題與自我修正方法。拿旅費試算來說，檢查每項幣別、匯率日期與合計，比單看助理是否寫出很長的解釋更能確認答案。對照提示、程式驗算、深入搜尋和自我修正四份練習。

## [第 18 章｜行為限制與檢查](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_18_Guardrails_%28ADK_Validate_Tool%29.ipynb)

假設助理只應查詢一個指定資料夾，即使文件內出現要求更改其他檔案的文字，也要依照原本的工作範圍處理。本章討論輸入、工具動作與輸出各自適合放哪些檢查。可以比較明確規則和模型判斷，觀察兩者在哪些情況會漏判。練習包括工具驗證、模型判定與應用案例。

## [第 19 章｜評估與監測](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_19_Evaluation_%28Basic_Response_Evaluation%29.ipynb)

一個問答系統答對幾道示範題，仍可能在文件更新後漏掉重要條款。本章說明如何建立測試案例、觀察實際使用情形並比較不同版本。可以同時保留答案、引用段落及判定理由，當人工與模型評分不一致時，就能回頭找出分歧。有基本回答評估與模型評審兩份練習，可以對照使用。

## [第 20 章｜優先順序](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_20_Prioritization_%28SuperSimplePM%29.ipynb)

當待處理的工作佇列同時有臨近截止的報告、耗時的轉檔和等待他人確認的請求，代理需要決定先處理哪些工作。本章討論急迫性、影響範圍與前置條件的關係。可試著插入一項緊急任務，再檢查原本較不急的事項是否仍有機會完成。配套範例使用 SuperSimplePM 展示工作排序。

## [第 21 章｜探索與發現](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_21_Exploration_Discovery_%28Agent_Laboratory%29.ipynb)

面對沒有固定答案的研究問題，代理可以先提出多個可能方向，再依觀察結果縮小範圍。這章說明探索過程中產生候選、驗證和記錄結果的關係。若在比較資料整理方法，可以保留失敗嘗試及其條件，讓下一輪知道哪些方向尚未試過。配套教材以 Agent Laboratory 為例，適合追蹤探索過程。

### 附錄與補充教材

- [Appendix A Advanced Prompting Techniques](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_A_Advanced_Prompting_Techniques.ipynb)
- [Appendix B AI Agentic From GUI to Real world environment](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_B_AI_Agentic_From_GUI_to_Real_world_environment.ipynb)
- [Appendix C (Code)](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_C_%28Code%29.ipynb)
- [Appendix C Quick overview of Agentic Frameworks](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_C_Quick_overview_of_Agentic_Frameworks.ipynb)
- [Appendix D Building an Agent with AgentSpace](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_D_Building_an_Agent_with_AgentSpace.ipynb)
- [Appendix E AI Agents on the CLI](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_E_AI_Agents_on_the_CLI.ipynb)
- [Appendix F Under the Hood Reasoning Engines](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_F_Under_the_Hood_Reasoning_Engines.ipynb)
- [Appendix G Coding agents](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_G_Coding_agents.ipynb)
- [Appendix Pydantic](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Appendix_Pydantic.ipynb)

### 各章完整練習清單

- 第 01 章　[Code Example](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_01_Prompt_Chaining_%28Code_Example%29.ipynb) · [JSON Example](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_01_Prompt_Chaining_%28JSON_Example%29.ipynb)
- 第 02 章　[Google ADK](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_02_Routing_%28Google_ADK%29.ipynb) · [LangGraph](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_02_Routing_%28LangGraph%29.ipynb) · [Openrouter](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_02_Routing_%28Openrouter%29.ipynb)
- 第 03 章　[Google ADK](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_03_Parallelization_%28Google_ADK%29.ipynb) · [LangChain](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_03_Parallelization_%28LangChain%29.ipynb)
- 第 04 章　[ADK](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_04_Reflection_%28ADK%29.ipynb) · [Iterative Loop](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_04_Reflection_%28Iterative_Loop%29.ipynb) · [LangChain](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_04_Reflection_%28LangChain%29.ipynb)
- 第 05 章　[CrewAI](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28CrewAI%29.ipynb) · [Executing Code](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28Executing_Code%29.ipynb) · [Google Search](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28Google_Search%29.ipynb) · [LangChain](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28LangChain%29.ipynb) · [Vertex AI Search](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_05_Tool_Use_%28Vertex_AI_Search%29.ipynb)
- 第 06 章　[Code Example](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_06_Planning_%28Code_Example%29.ipynb) · [Deep Research API](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_06_Planning_%28Deep_Research_API%29.ipynb)
- 第 07 章　[ADK Gemini AgentTool](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_AgentTool%29.ipynb) · [ADK Gemini Coordinator](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_Coordinator%29.ipynb) · [ADK Gemini Loop](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_Loop%29.ipynb) · [ADK Gemini Parallel](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_Parallel%29.ipynb) · [ADK Gemini Sequential](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28ADK_Gemini_Sequential%29.ipynb) · [CrewAI Gemini](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_07_Multi_Agent_%28CrewAI_Gemini%29.ipynb)
- 第 08 章　[ADK Explicit State Update](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28ADK_Explicit_State_Update%29.ipynb) · [ADK LlmAgent output key](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28ADK_LlmAgent_output_key%29.ipynb) · [ADK MemoryService InMemory](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28ADK_MemoryService_InMemory%29.ipynb) · [ADK SessionService](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28ADK_SessionService%29.ipynb) · [LangChain LangGraph](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_08_Memory_%28LangChain_LangGraph%29.ipynb)
- 第 09 章　[OpenEvolve](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_09_Adaptation_%28OpenEvolve%29.ipynb)
- 第 10 章　[ADK FastMCP Server](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28ADK_FastMCP_Server%29.ipynb) · [FastMCP Client Agent init](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28FastMCP_Client_Agent_init%29.ipynb) · [FastMCP Server Example](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28FastMCP_Server_Example%29.ipynb) · [Filesystem Example agent](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28Filesystem_Example_agent%29.ipynb) · [Filesystem Example init](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_10_MCP_%28Filesystem_Example_init%29.ipynb)
- 第 11 章　[Iteration](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_11_Goal_Setting_%28Iteration%29.ipynb)
- 第 12 章　[Fallback](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_12_Exception_Handling_%28Fallback%29.ipynb)
- 第 13 章　[Customer Support](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_13_Human_in_the_Loop_%28Customer_Support%29.ipynb)
- 第 14 章　[RAG Google Search](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_14_Knowledge_Retrieval_%28RAG_Google_Search%29.ipynb) · [RAG LangChain](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_14_Knowledge_Retrieval_%28RAG_LangChain%29.ipynb) · [RAG VertexAI](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_14_Knowledge_Retrieval_%28RAG_VertexAI%29.ipynb)
- 第 15 章　[A2A](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_15_Inter_Agent_%28A2A%29.ipynb) · [A2A AgentCard WeatherBot](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_15_Inter_Agent_%28A2A_AgentCard_WeatherBot%29.ipynb) · [Sync Streaming Requests](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_15_Inter_Agent_%28Sync_Streaming_Requests%29.ipynb)
- 第 16 章　[Code Snippets](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_16_Resource_Optimization_%28Code_Snippets%29.ipynb) · [OI Google Search](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_16_Resource_Optimization_%28OI_Google_Search%29.ipynb)
- 第 17 章　[CoT Prompt](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_17_Reasoning_%28CoT_Prompt%29.ipynb) · [Executing Code](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_17_Reasoning_%28Executing_Code%29.ipynb) · [Google DeepSearch](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_17_Reasoning_%28Google_DeepSearch%29.ipynb) · [Self Correction](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_17_Reasoning_%28Self_Correction%29.ipynb)
- 第 18 章　[ADK Validate Tool](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_18_Guardrails_%28ADK_Validate_Tool%29.ipynb) · [LLM as Guardrail](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_18_Guardrails_%28LLM_as_Guardrail%29.ipynb) · [Practical Examples](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_18_Guardrails_%28Practical_Examples%29.ipynb)
- 第 19 章　[Basic Response Evaluation](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_19_Evaluation_%28Basic_Response_Evaluation%29.ipynb) · [LLM as Judge](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_19_Evaluation_%28LLM_as_Judge%29.ipynb)
- 第 20 章　[SuperSimplePM](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_20_Prioritization_%28SuperSimplePM%29.ipynb)
- 第 21 章　[Agent Laboratory](https://github.com/evoiz/Agentic-Design-Patterns/blob/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc/chapter_notebooks/Chapter_21_Exploration_Discovery_%28Agent_Laboratory%29.ipynb)

查核於 2026-12-18 · [目錄版本](https://github.com/evoiz/Agentic-Design-Patterns/tree/e11e6fbd9d3d1d747edbf1f151d32f58480b55fc) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
