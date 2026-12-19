---
title: Generative AI for Beginners
repository: microsoft/generative-ai-for-beginners
category: 學習資源與教程
tags: [課程教材, 生成式AI]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 899f0de456385848e639b37ec639ad6ea097f97a
tested: false
lesson_count: 21
supplement_count: 1
---

# Generative AI for Beginners｜微軟生成式 AI 入門 21 課

[官方目錄](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/README.md) · [繁中目錄](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

依第 3 版課程編號排列，標題直達繁中講義。第 00 課只處理環境設定，正課從生成原理一路談到文字、圖片、搜尋和代理應用，再比較不同模型的使用方式。

## [第00課｜準備課程環境](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/00-course-setup/README.md)

這堂先釐清閱讀教材和執行練習各要準備什麼。跟著範例操作時，先選擇開發環境和使用的模型服務，再確認套件、連線設定與必要的金鑰已就緒。遇到第一個範例無法執行時，可依序區分本機環境、帳戶權限或服務額度問題，避免反覆修改提示詞。

## [第01課｜生成式AI與語言模型](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/01-introduction-to-genai/README.md)

輸入一段文字後，模型怎麼一步步產生看似完整的回答？這堂從生成式人工智慧的概念出發，介紹大型語言模型的工作方式與常見用途。拿整理訪談逐字稿為例，可以比較接續句子、摘要和改寫三種需求，理解文字讀來自然時仍有哪些事實需要回頭核對。

## [第02課｜探索與比較不同模型](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/02-exploring-and-comparing-different-llms/README.md)

模型的選擇會影響可處理的內容、回應速度與使用費用。這堂介紹如何從應用需求出發比較不同語言模型。若目標是把一批筆記整理成表格，可以固定輸入材料和欄位規格，分別觀察漏項、格式錯誤及處理時間，找出真正適合日常工作的選項。

## [第03課｜負責任地使用生成式AI](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/03-using-generative-ai-responsibly/README.md)

以自動產生教學內容為例，錯誤敘述、刻板印象或不恰當的語氣，都可能直接影響學習者。本課討論如何在規劃應用時辨認可能受到影響的人、衡量問題並改善結果。比較不同背景使用者收到的回答，可以發現只看單一成功案例時容易漏掉的問題。

## [第04課｜提示工程基礎](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/04-prompt-engineering-fundamentals/README.md)

同樣要求「整理一下」，模型可能交出一段摘要，也可能列成待辦事項。這堂把提示拆成工作指令、背景資料、範例與輸出格式，說明各部分如何影響結果。可以用一份會議記錄逐次補上負責人、期限及缺漏欄位的處理規則，觀察哪些說明最能減少返工。

## [第05課｜進階提示設計](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/05-advanced-prompts/README.md)

需要同時抽取資訊、分類和改寫時，一次要求全部完成往往難以追查錯誤。這堂介紹進階提示技巧，透過示範或拆分工作，讓複雜任務有可檢查的中間結果。以讀書筆記為例，先找原文依據，再按主題分組，最後才縮寫，較容易確認細節在哪一步消失。

## [第06課｜建立文字生成應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/06-text-generation-apps/README.md)

這堂從一次性的問答走向可重複使用的文字產生工具，說明如何接收使用者輸入、組合提示及處理模型傳回的內容。例如把食材清單整理成餐點建議時，應將份量、忌口和手邊材料分開收集，再觀察調整生成設定後，結果的變化程度是否符合預期。

## [第07課｜建立聊天應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/07-building-chat-applications/README.md)

使用者追問「那第二個呢」時，模型必須知道上一輪列過哪些選項。這堂介紹如何管理多輪訊息、區分不同角色及保留必要的對話背景。拿選購比較為例，當使用者中途更改預算，便能觀察系統是否採用最新條件，以及過長的對話需要如何整理。

## [第08課｜用向量資料庫建立搜尋應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/08-building-search-applications/README.md)

搜尋「工作交接」，也希望找到只寫著「離職前移轉事項」的筆記。這堂介紹將文字轉成向量，再依相似程度取回相關內容的方法。可以用同義詞、縮寫和專有名詞分別測試搜尋結果，了解哪些查詢適合用語意尋找，哪些仍需要保留精確字詞比對。

## [第09課｜建立圖片生成應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/09-building-image-applications/README.md)

一份視覺需求通常包含主體、背景、構圖和風格，模型卻可能只抓到其中幾項。這堂介紹如何把描述送進圖片生成服務並處理輸出。以課程封面為例，可以固定主體、逐次調整視角與留白，觀察哪些描述改善了版面，以及哪些文字細節仍需另外編輯。

## [第10課｜用低程式碼工具建立應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/10-building-low-code-ai-applications/README.md)

這堂介紹透過視覺化工具把輸入表單、生成模型和後續工作串在一起。假設每週都要從問卷整理意見，先確認表單提供哪些欄位，再把回覆送去分類並產生摘要。閱讀時留意每個連接步驟所需的帳戶、資料來源和服務條件，方便判斷能否沿用現有環境。

## [第11課｜透過函式呼叫連接外部應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/11-integrating-with-function-calling/README.md)

語言模型可以把「幫我查明天下午的空檔」轉成結構化的工具請求，真正查詢行事曆則由外部應用負責。本課介紹如何描述可用函式、接收參數並把結果交回模型。若日期含糊或缺少時區，可以在執行前先補問，避免把推測當成已確認的安排。

## [第12課｜設計AI應用的使用體驗](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/12-designing-ux-for-ai-applications/README.md)

生成答案需要等待，也可能不完全符合需求。這堂從使用者角度討論如何提示可用的功能、顯示處理狀態，以及讓人能修正或重新產生結果。以文章改寫為例，保留原稿、顯示修改前後差異並允許只採用其中一段，都能減少使用者重新整理的時間。

## [第13課｜保護生成式AI應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/13-securing-ai-applications/README.md)

這堂從應用接收的資料、模型能使用的工具及輸出去向辨認需要保護的環節。若文件助理同時服務多個團隊，搜尋資料前便要確認使用者能讀哪些文件，回覆時也要核對引用範圍。透過這個例子可理解，限制存取權限與調整提示各自能處理哪些問題。

## [第14課｜生成式AI應用的生命週期](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/14-the-generative-ai-application-lifecycle/README.md)

模型、資料和提示都會更新，今天滿意的回答下次可能不同。這堂介紹從原型、測試到上線後持續觀察的過程。可以把常見問題和曾經答錯的例子保留成固定評估集，每次改動都重新比較結果，並記下當時採用的版本，方便發現退步時回查原因。

## [第15課｜檢索增強生成與向量資料庫](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/15-rag-and-vector-databases/README.md)

第八課著重找回文件，這堂進一步說明如何讓模型依據取回的段落回答。從文件切分、建立索引到組合查詢背景，每一步都會影響最後結果。若提問某項規定的生效日，可以先檢查取回段落是否包含日期，再核對回答和引用是否來自同一個版本。

## [第16課｜開放模型與Hugging](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/16-open-source-models/README.md)

Face 面對模型平台上一長串不同版本，這堂介紹如何找到符合任務的模型，閱讀模型卡、理解支援的輸入輸出並探索使用方式。想處理繁體中文摘要時，可以先查看訓練語言、任務範例與模型規模，再用相同文章比較人名保留和重點涵蓋情況。

## [第17課｜建立AI代理](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/17-ai-agents/README.md)

一個需要跨步驟處理的請求，可能先查詢資料、根據結果選工具，再整理成使用者能採用的答案。本課介紹代理如何在目標、可用工具和執行結果之間做決定。以行程規劃為例，當交通資訊查不到時，應該能回報缺少的資料，並在完成計畫後停止。

## [第18課｜微調大型語言模型](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/18-fine-tuning/README.md)

如果輸出格式固定、已有大量正確範例，微調可能讓模型更穩定地遵循需求。這堂說明如何判斷是否適合微調、準備訓練資料及評估改動。拿信件分類來看，應保留一批未參與訓練的信件，並與原本只用提示詞的結果比較，確認改善能否延伸到新資料。

## [第19課｜建立小型語言模型應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/19-slm/README.md)

資源有限或需要在裝置上快速回應時，小型語言模型提供另一種選擇。這堂介紹小型模型的特性與實際使用情境。可從固定欄位擷取、簡短分類等明確任務開始，記錄需要的記憶體、處理時間及錯誤類型，再看看較複雜的長文推理是否需要其他方案。

## [第20課｜使用Mistral模型建構應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/20-mistral/README.md)

這堂聚焦 Mistral 模型家族，從可取得的模型和使用方式出發，了解如何將模型放進既有應用。若手上已有文字生成流程，可以保留同一組輸入和評估標準，比對訊息格式、回應內容及部署需求，找出更換模型時真正需要修改的部分。

## [第21課｜使用Meta模型建構應用](https://github.com/microsoft/generative-ai-for-beginners/blob/899f0de456385848e639b37ec639ad6ea097f97a/translations/zh-TW/21-meta/README.md)

最後一課介紹 Meta 的模型與建構應用的方式，讓讀者把前面學到的模型選擇、提示和評估方法套到另一個家族。以繁中問答為例，先確認選用的版本適合對話，再檢查長文理解、專有名詞與輸出結構，判斷換用新模型能否維持既有工作品質。

查核於 2026-12-18 · [專案快照 899f0de](https://github.com/microsoft/generative-ai-for-beginners/tree/899f0de456385848e639b37ec639ad6ea097f97a) · 依教材目錄與公開說明整理，未執行範例。
