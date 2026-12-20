---
title: Agentic RAG for Dummies
repository: GiovanniPasq/agentic-rag-for-dummies
category: AI Agent & 大模型
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: c1b339b54f0927bd0b469fcce70f3cd5de4e918d
tested: false
lesson_count: 11
supplement_count: 3
---

# Agentic RAG for Dummies｜11 堂文件問答實作課與 3 份補充教材

[原始目錄](https://github.com/GiovanniPasq/agentic-rag-for-dummies/tree/c1b339b54f0927bd0b469fcce70f3cd5de4e918d) · [回分類導覽](../dashboard/ai.md)

[主教材 Notebook](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/notebooks/agentic_rag.ipynb) · [完整應用說明](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/project/README.md) · 原文為英文。以下依 README 的 Implementation 順序整理。使用 Colab 時，作者提醒預設的 Ollama 設定需另換成可用的雲端模型。

## [第 01 課｜環境與模型設定](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-1-initial-setup-and-configuration)

一份 PDF 要變成能連續追問的教材，先得確定文件放在哪裡、誰負責回答、誰把段落轉成方便比對的表示方式。這堂課從檔案路徑和模型設定開始，讓你分辨連線失敗、找不到講義，以及模型可以回答卻沒有讀到講義這三種情況。

## [第 02 課｜建立查詢資料庫](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-2-configure-vector-database)

本課用 Qdrant 保存可以搜尋的小段落。若問題包含特定型號，直接對照字詞很有幫助。若只記得概念，便需要依語意找相近的文字。教材把兩種檢索方式放在一起，說明如何讓文字特徵和向量各自提供線索，並確認向量維度相符。

## [第 03 課｜將講義轉成文字](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-3-pdfs-to-markdown)

將 PDF 轉成 Markdown 後，先看原本的標題、段落和閱讀順序有沒有留下。可以挑一頁有跨欄文字或表格的講義，把轉換結果和原頁並排。如果欄位已經錯位，後面的問答即使引用了正確段落，也可能把數字配到錯誤的對象。

## [第 04 課｜分層索引](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-4-hierarchical-document-indexing)

這堂課示範將長文件切成大小不同的兩層。細小段落用來迅速找到相關字句，較大的上層段落則補充前因後果。例如查到「適用於第二版」時，還得知道上一段正在討論哪一項功能。保留上下層的關係，就能在命中後取回足夠的背景。

## [第 05 課｜設計查詢工具](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-5-define-agent-tools)

代理查資料時，搜尋關鍵段落和展開上下文是兩個不同的動作。本課把這些動作整理成可以分別呼叫的工具。你可以拿一份規格表來想像，先查詢某個型號，再展開該章節的共用條件，最後檢查回答裡的例外規定究竟來自哪一段。

## [第 06 課｜分配各步驟的指令](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-6-define-system-prompts)

使用者只問「那要怎麼更新」時，助理得先知道「那」代表什麼。這堂課介紹摘要、改寫、澄清與整合等角色各自收到的指令。若上一輪同時談到兩種產品，應該請使用者補充。若已能確定對象，才把問題改寫成能獨立搜尋的形式。

## [第 07 課｜保存對話狀態](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-7-define-state-and-data-models)

一個問題分成多個查詢後，每條支線會陸續收到不同結果。本課整理哪些資料屬於整段對話，哪些只屬於其中一個問題。以比較兩份手冊為例，應分別留下版本、查詢內容和找到的段落，避免合併答案時把甲版的限制套在乙版上。

## [第 08 課｜設定代理的工作上限](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-8-agent-configuration)

代理反覆搜尋卻沒有找到答案時，該在什麼時候停下來？本課說明工具呼叫次數、工作輪數和文字用量的限制。當搜尋結果逐漸變長，可以先壓縮已讀過的內容。達到上限仍缺少證據時，回應應留下未能回答的部分，方便下一次追查。

## [第 09 課｜決定下一步](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-9-build-graph-node-and-edge-functions)

本課把問答拆成幾個會改變狀態的步驟，再定義什麼情況要往哪裡走。第一次搜尋只找到相近詞彙時，可以換個問法再查。指涉仍然模糊時，則停下來等使用者補充。沿著同一題畫出不同分支，就能找出流程反覆打轉的原因，例如每次都用同樣的字詞搜尋。

## [第 10 課｜組合完整流程](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-10-build-the-langgraph-graphs)

前面準備的步驟會在這堂課接成完整的 LangGraph 流程。一次詢問兩種技術的差異時，各自查資料的代理可以平行工作，再把結果交給最後的整理步驟。閱讀時可特別留意其中一邊資料不齊的情況，觀察最後如何交代比較的限制。

## [第 11 課｜建立問答畫面](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/README.md#step-11-create-chat-interface)

最後用 Gradio 製作可以持續對話的介面，將補問與回答放進同一段操作。可先問一個能在講義找到答案的問題，接著只用代名詞追問，再故意換到模糊的對象。這三次回應可以分別檢查文件查詢、上下文延續與請求澄清是否正常。

## 補充教材

## [附錄一｜比較 PDF 轉換方法](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/notebooks/pdf_to_markdown.ipynb)

這份補充筆記專門比較 PDF 轉成可讀文字的方法。挑選標題層次明確、帶有表格和跨頁說明的樣本，檢查文字是否重複、註腳是否混入正文，以及數字是否仍在對應欄位。把差異記下來，就能釐清哪一類檔案需要先人工校對。

## [附錄二｜追蹤一次問答](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/notebooks/observability.ipynb)

這份筆記介紹如何用 Langfuse 觀察模型呼叫、工具使用與流程執行。遇到回答漏掉某一段時，可以回頭看問題是否被改寫錯誤、檢索是否曾找到原文，以及最後整理答案時是否捨棄了正確資料。這比只看最終文字更容易定位原因。

## [附錄三｜評估回答品質](https://github.com/GiovanniPasq/agentic-rag-for-dummies/blob/c1b339b54f0927bd0b469fcce70f3cd5de4e918d/notebooks/evaluation.ipynb)

這份筆記以 RAGAS 評估文件檢索與回答品質。先準備一組有已知答案的問題，再分別檢查檢索有沒有找到關鍵資料，以及最終回答是否受資料支持。若正確段落已經出現卻仍然答錯，接下來就應該把注意力放在閱讀和整合的步驟。

查核於 2026-12-20 · [固定版本 c1b339b](https://github.com/GiovanniPasq/agentic-rag-for-dummies/tree/c1b339b54f0927bd0b469fcce70f3cd5de4e918d) · 未執行範例。
