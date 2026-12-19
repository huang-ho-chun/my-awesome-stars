---
title: AI Engineering from Scratch · Phase 11
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 11
lesson_count: 17
---

# AI Engineering from Scratch｜階段 11．大型語言模型工程（17 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜提示設計模式 · Prompt Engineering: Techniques & Patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/01-prompt-engineering/docs/en.md)

從「整理會議」改成列出已決事項、負責人和截止日期，並指定缺失資料的標示方式，就能減少猜測。這堂介紹如何分開撰寫任務、背景與輸出條件，方便比較每個改動的效果。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-prompt-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/01-prompt-engineering/outputs/prompt-prompt-optimizer.md)、[skill-prompt-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/01-prompt-engineering/outputs/skill-prompt-patterns.md)。

## [第 02 課｜示範與分步解題 · Few-Shot, CoT, Tree-of-Thought](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/02-few-shot-cot/docs/en.md)

給一組完整範例、把任務拆成可核對的小步驟，或同時比較幾種可能方案，分別適合不同難度的問題。這堂用少樣本及多路徑方法說明如何衡量額外工作換來的品質改善。已知正確答案的測試題尤其適合做對照。這堂的程式示例採用 Python，延伸材料有[prompt-reasoning-chain](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/02-few-shot-cot/outputs/prompt-reasoning-chain.md)、[skill-cot-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/02-few-shot-cot/outputs/skill-cot-patterns.md)。

## [第 03 課｜結構化輸出 · Structured Outputs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/03-structured-outputs/docs/en.md)

下游程式需要固定欄位、資料型別與可接受的值。這堂介紹如何讓模型依照預定結構回覆，並用日期或金額為例，分辨格式合法、欄位齊全及與原文一致三個不同的要求。依官方目錄，本課使用 Python、TypeScript，隨課附上[prompt-structured-extractor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/03-structured-outputs/outputs/prompt-structured-extractor.md)、[skill-structured-outputs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/03-structured-outputs/outputs/skill-structured-outputs.md)。

## [第 04 課｜嵌入向量 · Embeddings & Vector Representations](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/04-embeddings/docs/en.md)

把文字轉成向量，就可以用相似程度排序搜尋結果。拿同義詞、縮寫和只差一個否定詞的句子比較，能看出語意表示在哪些情況有幫助，又有哪些條件需要額外精確比對。教材列出的練習語言包括 Python、TypeScript，另附[prompt-embedding-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/04-embeddings/outputs/prompt-embedding-advisor.md)、[skill-embedding-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/04-embeddings/outputs/skill-embedding-patterns.md)。

## [第 05 課｜上下文設計 · Context Engineering](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/05-context-engineering/docs/en.md)

模型收到的資訊可能同時包含規則、對話紀錄、搜尋結果與工具回傳。這堂說明如何安排順序、移除過期內容並保留必要證據，避免很長的背景資料擠掉當前任務真正需要的資訊。官方範例使用 Python、TypeScript，搭配[prompt-context-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/05-context-engineering/outputs/prompt-context-optimizer.md)、[skill-context-engineering](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/05-context-engineering/outputs/skill-context-engineering.md)。

## [第 06 課｜檢索增強生成 · RAG: Retrieval-Augmented Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/06-rag/docs/en.md)

文件問答系統先從資料庫找出可能有答案的段落，再交給模型依據內容回答。沿著查詢、取回和引用逐步檢查，可以分辨是目標文件沒被找到，還是模型引用了錯誤段落。本課可參考的語言有 Python、TypeScript，另可查閱[prompt-rag-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/06-rag/outputs/prompt-rag-architect.md)、[skill-rag-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/06-rag/outputs/skill-rag-pipeline.md)。

## [第 07 課｜進階檢索與重新排序 · Advanced RAG: Chunking, Reranking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/07-advanced-rag/docs/en.md)

文件切分決定一個候選包含多少上下文，重新排序則在初次搜尋後挑出最符合問題的段落。用附帶例外條件的條文做比較，可以看出只保存命中的單句可能遺漏哪些資訊。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-advanced-rag-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/07-advanced-rag/outputs/prompt-advanced-rag-debugger.md)、[skill-advanced-rag](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/07-advanced-rag/outputs/skill-advanced-rag.md)。

## [第 08 課｜低秩微調 · Fine-Tuning with LoRA & QLoRA](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md)

LoRA 保留基礎模型並學習小型調整矩陣，QLoRA 再搭配量化的基礎權重。這堂可用來比較訓練時所需的記憶體、額外檔案大小與部署時仍要載入的模型資源。相同訓練資料下也要記錄最後的驗證成績。這堂的程式示例採用 Python，延伸材料有[prompt-lora-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/08-fine-tuning-lora/outputs/prompt-lora-advisor.md)、[skill-fine-tuning-guide](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/08-fine-tuning-lora/outputs/skill-fine-tuning-guide.md)。

## [第 09 課｜函式與工具呼叫 · Function Calling & Tool Use](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/09-function-calling/docs/en.md)

使用者說「查明天的行程」時，模型可以提出工具名稱與日期參數，由應用程式負責查詢並回傳結果。這堂說明參數驗證、實際執行與組織回答各自應處理哪些錯誤。依官方目錄，本課使用 Python、TypeScript，隨課附上[prompt-tool-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/09-function-calling/outputs/prompt-tool-designer.md)、[skill-function-calling-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/09-function-calling/outputs/skill-function-calling-patterns.md)。

## [第 10 課｜評估與測試 · Evaluation & Testing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/10-evaluation/docs/en.md)

改過提示詞後，原本答對的案例可能開始出錯。將常見需求、邊界情況和歷史失敗樣本整理成固定資料集，分別檢查內容與格式，能判斷新版本改善了哪些問題又造成哪些退步。教材列出的練習語言包括 Python、TypeScript，另附[prompt-eval-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/10-evaluation/outputs/prompt-eval-designer.md)、[skill-eval-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/10-evaluation/outputs/skill-eval-patterns.md)。

## [第 11 課｜快取、限流與成本 · Caching, Rate Limiting & Cost](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/11-caching-cost/docs/en.md)

同樣問題反覆出現時可以評估重用答案，短時間大量請求則需要安排等待和重試。這堂把輸入輸出用量、快取有效期及併發數放在一起，估算實際服務成本與使用者等待時間。官方範例使用 Python、TypeScript，搭配[prompt-cost-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/11-caching-cost/outputs/prompt-cost-optimizer.md)、[skill-cost-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/11-caching-cost/outputs/skill-cost-patterns.md)。

## [第 12 課｜輸入與輸出防護 · Guardrails & Safety](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/12-guardrails/docs/en.md)

文件助理要分清楚使用者交付的工作和待閱讀資料裡的文字。這堂從輸入檢查、工具權限與輸出驗證分別思考，哪些要求可以自動完成，哪些操作需要停下來請人確認。本課可參考的語言有 Python、TypeScript，另可查閱[prompt-safety-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/12-guardrails/outputs/prompt-safety-auditor.md)、[skill-guardrail-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/12-guardrails/outputs/skill-guardrail-patterns.md)。

## [第 13 課｜正式環境的模型應用 · Building a Production LLM App](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/13-production-app/docs/en.md)

將原型提供多人使用時，還要處理連線失敗、模型逾時、用量增加和版本更新。這堂適合沿著單次請求觀察每個環節留下的紀錄，判斷如何定位錯誤並維持可用的回應。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-architecture-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/13-production-app/outputs/prompt-architecture-reviewer.md)、[skill-production-checklist](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/13-production-app/outputs/skill-production-checklist.md)。

## [第 14 課｜模型上下文協定 · Model Context Protocol (MCP)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/14-model-context-protocol/docs/en.md)

MCP 讓不同應用能透過共同方式發現和使用工具及資源。以連接筆記查詢服務為例，這堂可幫助區分主程式、用戶端和伺服器的角色，以及哪些資料需要被提供給模型。這堂的程式示例採用 Python、TypeScript、Go，延伸材料有[skill-mcp-server-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/14-model-context-protocol/outputs/skill-mcp-server-designer.md)。

## [第 15 課｜提示快取與上下文快取 · Prompt Caching & Context Caching](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/15-prompt-caching/docs/en.md)

一系列問題都使用同一份長文件時，可以評估重用已處理的共同內容。這堂比較保留提示前綴與直接重用最終答案的不同，幫助理解查詢改變時哪些運算仍可能省下。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-prompt-caching-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/15-prompt-caching/outputs/skill-prompt-caching-planner.md)。

## [第 16 課｜代理狀態機 · Agent State Machines — Graphs, Nodes, Checkpoints](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md)

把讀取資料、產生草稿、等待確認與完成工作畫成節點，再以條件連接各步驟，可以看出代理何時應停止。這堂也介紹保存檢查點的用途，讓中斷後能從適當位置繼續工作。恢復工作前仍應檢查哪些外部操作已經完成。教材列出的練習語言包括 Python，另附[skill-stategraph-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/16-langgraph-state-machines/outputs/skill-stategraph-designer.md)。

## [第 17 課｜代理框架選擇 · Agent Framework Tradeoffs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/17-agent-framework-tradeoffs/docs/en.md)

同一個任務可以用簡單的工具呼叫、明確的流程圖或較自由的代理完成。這堂比較控制程度、狀態保存與除錯需求，適合判斷既有工作是否值得引進完整框架及額外維護成本。官方範例使用 Python、TypeScript，搭配[skill-framework-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/11-llm-engineering/17-agent-framework-tradeoffs/outputs/skill-framework-picker.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
