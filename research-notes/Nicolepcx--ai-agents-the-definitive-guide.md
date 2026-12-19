---
title: "AI Agents · The Definitive Guide"
repository: Nicolepcx/ai-agents-the-definitive-guide
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: a1ff481c87cc3784c9c920c8e315b3341f57e563
tested: false
lesson_count: 12
---

# AI Agents · The Definitive Guide｜12 單元

[原始目錄](https://github.com/Nicolepcx/ai-agents-the-definitive-guide#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

全書有 12 章，連結開啟作者提供的配套 Notebook 資料夾。章名採繁中意譯，英文原名可在目錄對照。

## [第 01 章｜從語言模型到代理](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/CH01)

模型能產生回答，代理還得保留任務進度並依外界回饋決定下一步。第一章先交代這幾個部分之間的關係。以查找商品庫存為例，可以沿著問題、查詢動作與實際查到的數量往回看，辨認回答裡哪些文字來自模型，哪些資料需要外部服務證實。

## [第 02 章｜規劃與反應模式](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/CH02)

這章把逐步推理、樹狀探索、邊觀察邊行動與多人協作放在一起。配套教材涵蓋 ReAct、人工覆核、階層團隊和群體協作。拿規劃旅行來比較，若有一段交通停駛，先看原本的行程能否局部重排，再判斷是否需要重新分派整趟旅程的工作。

## [第 03 章｜進階規劃與推理](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/CH03)

當同一個問題有好幾種解法，可以保留多個候選，再用一致的標準比較。本章的教材包含 TreeQuest 與 RULER，還有用貓咪詩作示範評比的筆記本。可藉此觀察候選排序和最後採用的回答有何關聯，以及評分標準偏好哪一類內容。

## [第 04 章｜代理背後的模型](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/CH04)

模型選擇會改變代理理解指令、分派任務及處理結果的方式。這章搭配由主管代理帶領團隊的範例，能沿著分工觀察不同角色對模型能力的需求。例如主管要辨認該把問題交給誰，執行者則要讀懂指定資料，兩者出錯時留下的跡象也不同。

## [第 05 章｜從原型到穩定執行](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/CH05)

一個能示範的代理在接上其他系統時，常因欄位缺漏、型別不符或工具偶爾失敗而中斷。這章從介面約定與可靠性談起，搭配 Pydantic、MCP 與深度代理的筆記本。可用一筆缺少日期的預約，看看系統應在哪個步驟要求補齊資訊。

## [第 06 章｜工具治理與執行環境](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch06)

代理能叫用哪些服務、在哪裡執行工作、出錯時由誰接手，都是接上工具前要釐清的問題。這章的配套教材涉及 MCP、代理間通訊和隔離環境。可畫出一條文件查詢流程，區分接收請求、取得內容與保存結果的角色各自需要哪些能力。

## [第 07 章｜部署到實際產品](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch07)

當主要模型無法回應時，使用者可能只看到等待時間變長。這章搭配推論後端、備援模型與服務穩定性的範例，說明部署後有哪些變化值得追蹤。可以比較切換前後的回應速度、輸出格式與工具支援情況，判斷哪些任務仍然適合繼續執行。

## [第 08 章｜基礎評估與運作觀察](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch08)

本章介紹代理系統的評估環境和運作紀錄，配套教材包含測試框架與 OWASP 相關範例。以客服回覆為例，即使最後一句答案正確，中途也可能查了不相干的訂單。把預期動作與實際紀錄排列在一起，才能找到只看文字答案容易漏掉的差異。

## [第 09 章｜自訂進階評估](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch09)

若團隊特別在意引用是否精準，可以設計自己的評估項目。這章搭配 Langfuse、LangSmith 和 RULER 等教材，介紹外部評估流程與執行紀錄的比較。閱讀時可挑兩段結論相似的回答，比較其引用位置和中間步驟，再思考哪個結果更值得採用。

## [第 10 章｜長期記憶](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch10)

代理跨次工作時，需要知道哪些偏好值得留下、什麼資訊只對這次有效。這章用有無記憶的比較和不同記憶組織方式，說明持久保存如何影響之後的回答。可拿一次旅行的臨時地址當例子，觀察下一次訂房時是否錯把舊地點當成固定偏好。

## [第 11 章｜運算與成本](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch11)

同一個研究任務交給更多代理，可能增加模型呼叫次數，也可能重複處理相同材料。這章透過團隊結構、結果快取與記憶體需求的範例，拆解成本來源。適合拿批次摘要做比較，分別估計首次處理和第二次只處理新增文件所需的運算量。

## [第 12 章｜代理威脅建模](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563/ch12)

本章從代理可以接觸的資料與可採取的動作，辨識哪些環節需要額外檢查，配套資料夾提供 LlamaFirewall 筆記本。以閱讀外部文件為例，文件中的要求可能和原任務衝突。可以追查助理如何區分引用文字和操作指令，以及哪個步驟能暫停流程。

查核於 2026-12-18 · [目錄版本](https://github.com/Nicolepcx/ai-agents-the-definitive-guide/tree/a1ff481c87cc3784c9c920c8e315b3341f57e563) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
