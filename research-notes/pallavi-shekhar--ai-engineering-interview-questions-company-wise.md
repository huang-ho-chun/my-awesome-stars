---
title: "AI Engineering Interview Questions"
repository: pallavi-shekhar/ai-engineering-interview-questions-company-wise
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: b66c25436adedc80de4dfa6cb6ff7c9f96137272
tested: false
item_count: 45
---

# AI Engineering Interview Questions｜45 項

[原始目錄](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

依原目錄介紹 10 組跨公司題庫和 35 組公司題庫。每個標題直接連到完整英文問題，部分題目附解答。內容由社群彙整，不能據此預測實際招募流程。

## Common Questions Asked Across Companies

### 01．[LLM Internals and Architecture](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#llm-internals-and-architecture)

這一組題目要求解釋縮放點積注意力中的分母為什麼與維度有關，再比較不同架構如何處理序列資訊。拿兩組維度不同的向量做紙筆推演，看看縮放之前與之後，分數相差多少，以及轉成機率時會如何影響模型把注意力放在哪些位置。

### 02．[Inference, Serving and GPU Performance](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#inference-serving-and-gpu-performance)

將收到長問題時的預先處理，和回答時逐字產生內容的解碼階段分開討論。可以試著解釋為何一個階段容易受運算能力限制，另一個階段更在意記憶體傳輸速度，再想想增加同時服務的人數時，首字等待時間和總吞吐量會如何變化。

### 03．[RAG and Retrieval](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#rag-and-retrieval)

把一套技術文件切成適合搜尋的段落，得決定是否保留標題、表格和跨段的定義。這組題目能用來練習選擇切分方式，並用實際問題測試取回的段落是否足以回答。遇到結果不佳時，先區分找不到文件和文件已找到卻解讀錯誤。

### 04．[Agents and Tool Use](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#agents-and-tool-use)

從 ReAct 模式說起，練習解釋模型為何需要看見實際操作的回應，才能決定下一步。以查詢訂單為例，可以把選擇工具、填入參數與確認回傳結果逐步列出，再補上訂單不存在或服務暫時無法使用時的處理方式，讓回答涵蓋例外情況。

### 05．[Fine-Tuning, Post-Training and Alignment](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#fine-tuning-post-training-and-alignment)

這一組面試練習題從人類回饋如何影響訓練開始，要求說明獎勵模型、策略更新和約束項各自的用途。可用同一個問題的兩份候選答案作例子，解釋偏好資料怎麼形成，以及只追求較高獎勵時，模型可能偏離原本期望的回答方式。

### 06．[Evaluation and Observability](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#evaluation-and-observability)

在這裡，讓模型評閱另外兩份回答時，位置、長度或措辭都可能左右判斷。這一組題目可以用來練習規劃評分流程，說明如何交換展示順序、設計人工對照樣本與保留每一次判定的依據，方便在評審意見分歧時釐清偏差來自哪個環節。

### 07．[Safety, Security and Responsible AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#safety-security-and-responsible-ai)

情境圍繞助理如何辨別使用者交代的工作和外部文件夾帶的要求。可以從文件讀取、操作授權與輸出查核三個時間點描述防護方式，並提出幾個無害的測試案例，確認正常文件仍然能處理，遇到超出原任務範圍的要求則會停止。

### 08．[Multimodal, Speech and Voice AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#multimodal-speech-and-voice-ai)

這組問題從影像如何進入語言模型談起，包含將視覺特徵映射到文字表示與使用交叉注意力等方法。可選一張附有數字的圖表，說明如何保留位置和文字之間的關係，再討論當圖像解析度下降時，辨讀錯誤可能從哪個步驟出現。

### 09．[AI System Design](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#ai-system-design)

設計容納千萬份文件的企業問答助理，還必須顧到每個人的閱讀權限。這組問題適合用流程圖說明文件匯入、建立索引、權限過濾和產生答案的關係。可以再問自己，若某位員工今天更換部門，舊的搜尋結果和快取應該如何處理。

### 10．[Coding and Data Structures](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#coding-and-data-structures)

面試過程中需要動手處理數值與資料結構的題目集中在此，例如從基本運算組出帶有因果遮罩的注意力。可以先用三個位置畫出允許看到的範圍，再算一個很小的例子，檢查遮罩方向是否正確，以及輸出陣列的維度是否符合預期。

## Frontier AI Labs

### 11．[Anthropic](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#anthropic)

模擬銀行系統的需求會隨題目進展逐步增加，適合練習一邊保留原本的帳戶行為，一邊加入新的操作。每次改動都可回頭核對已經完成的測試，說明哪些資料必須保持一致。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、推論服務與顯示卡效能、代理與工具運用、模型微調與對齊、系統設計、評估與可觀測性、安全與責任、客戶現場導入、團隊合作與行為。

### 12．[OpenAI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#openai)

從記憶體裡的鍵值儲存開始，逐步處理交易開始、提交和回復。可以畫出同一個鍵值連續被更新又取消時，內外層各自應讀到什麼，藉此解釋自己會保存哪些歷史資料。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、語言模型架構、代理與工具運用、系統設計、評估與可觀測性、安全與責任、客戶現場導入、團隊合作與行為。

### 13．[Google DeepMind and Google AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#google-deepmind-and-google-ai)

面對持續流入且沒有終點的事件識別碼，要能隨時列出最常出現的前幾名。可比較完整保留次數與有限空間估計的差異，舉出何時允許誤差，何時需要可重算的精確結果。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、模型微調與對齊、系統設計、評估與可觀測性、團隊合作與行為。

### 14．[Meta (Superintelligence Labs, FAIR, Llama)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#meta-superintelligence-labs-fair-llama)

陣列題要求取得每個位置以外其餘元素的乘積。可拿含有零與負數的例子，解釋左右兩側的累積結果如何合併，再說明如果不額外保留兩份陣列，如何調整計算順序。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、語言模型架構、推論服務與顯示卡效能、代理與工具運用、模型微調與對齊、系統設計、評估與可觀測性、安全與責任、多模態及語音、團隊合作與行為。

### 15．[xAI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#xai)

從讀寫和刪除鍵值一路延伸到交易處理。可以準備只刪除尚未提交資料、重複覆寫同一個鍵等例子，逐步解釋如何區分鍵不存在、值是空的，以及剛在交易裡被移除的狀態。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、模型微調與對齊、系統設計、團隊合作與行為。

### 16．[Mistral AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#mistral-ai)

配對實作題要求把使用者問題和其他來源補充的內容組合成服務。可以先畫出外部資料取得順序，再交代查詢過慢、回傳內容缺漏和多個來源彼此衝突時各自如何處理。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、推論服務與顯示卡效能、代理與工具運用、模型微調與對齊、系統設計。

### 17．[Cohere](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#cohere)

題目以多人共用語言模型服務時的用量限制為例。可以比較依請求次數和依文字單位扣除額度的差別，再思考回答尚未產生時如何估計消耗，以及完成後如何修正預留量。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、知識檢索、代理與工具運用、系統設計、評估與可觀測性、團隊合作與行為。

### 18．[DeepSeek](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#deepseek)

從 DeepSeekMoE 和傳統選取兩個專家的模型架構比較起步。可以用一張圖畫出不同輸入會分到哪些專家，說明總參數、實際啟用參數與跨裝置傳輸需求分別受到什麼影響。同一節還可按主題查找相關練習，涵蓋語言模型架構、推論服務與顯示卡效能、模型微調與對齊、團隊合作與行為。

### 19．[Moonshot AI (Kimi)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#moonshot-ai-kimi)

題目以模型上下文從數千延伸到數十萬單位為背景。除了估計運算與快取需求，也能準備把同一條線索分別放在文件開頭、中段和結尾的測試，看看長文理解能力是否穩定。同一節還可按主題查找相關練習，涵蓋語言模型架構、推論服務與顯示卡效能、知識檢索、模型微調與對齊、評估與可觀測性。

### 20．[Zhipu AI (GLM)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#zhipu-ai-glm)

從 GLM 的自回歸填空目標出發，說明模型看得見的上下文和必須預測的片段。可把同一段句子分別遮住中間與結尾，示範這兩種任務在可使用資訊和生成順序上的不同。同一節還可按主題查找相關練習，涵蓋語言模型架構、代理與工具運用、模型微調與對齊、系統設計、評估與可觀測性。

### 21．[Alibaba (Qwen)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#alibaba-qwen)

程式補全題談到如何利用檔案前後文與整個儲存庫的資訊。可拿函式名稱在另一個檔案裡定義的情況，討論模型應取回哪些片段，以及如何檢查補上的內容和原有介面相容。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、模型微調與對齊、評估與可觀測性、多模態及語音、團隊合作與行為。

### 22．[Sarvam AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#sarvam-ai)

用幾種語言的相同句意，計算文字切分後需要多少單位，藉此討論不同語言的服務成本。回答前要先說明比較基準採用字、詞或句子，避免把書寫方式的差異直接當成模型偏差。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、推論服務與顯示卡效能、知識檢索、模型微調與對齊、系統設計、評估與可觀測性、多模態及語音、客戶現場導入。

## Big Tech AI Organizations

### 23．[Microsoft](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#microsoft)

熱門查詢詞題從大型搜尋紀錄取出最常出現的項目。可先用單機完整統計說明基準做法，再延伸到多份紀錄如何彙整，特別留意各分區的熱門詞未必等於整體最常出現的詞。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、系統設計、評估與可觀測性、安全與責任、團隊合作與行為。

### 24．[Amazon (AWS)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#amazon-aws)

題目給定高流量的事件串流與固定記憶體上限。可以比較維護完整計數、抽樣和近似摘要的做法，解釋罕見項目突然大量出現時，如何知道排行榜更新是否跟得上實際變化。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、語言模型架構、推論服務與顯示卡效能、代理與工具運用、系統設計、評估與可觀測性、團隊合作與行為。

### 25．[Apple](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#apple)

讓約三十億參數的模型在手機上運作，必須同時考慮耗電、記憶體與等待時間。可先估算不同精度的模型檔案大小，再說明執行時需要額外保留哪些快取與暫存空間。同一節還可按主題查找相關練習，涵蓋推論服務與顯示卡效能、代理與工具運用、模型微調與對齊、系統設計、評估與可觀測性、團隊合作與行為。

### 26．[NVIDIA](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#nvidia)

題目給出比預期慢很多的 CUDA 運算，要求在還不能實測時提出合理推測。可分別說明記憶體存取、執行緒分工與同步等待會留下哪些跡象，之後應取得哪些數據確認。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、推論服務與顯示卡效能、系統設計、客戶現場導入、團隊合作與行為。

### 27．[Tesla](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#tesla)

從影像偵測結果中移除高度重疊的候選框，再思考如何一次處理多筆資料。可畫出兩個分數相近的重疊框，解釋交集與聯集的比例如何影響保留結果，並注意邊界條件。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、推論服務與顯示卡效能、系統設計、評估與可觀測性、多模態及語音、團隊合作與行為。

### 28．[Consumer-Scale ML Companies (Uber, Netflix, LinkedIn, Airbnb, Pinterest, Spotify)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#consumer-scale-ml-companies-uber-netflix-linkedin-airbnb-pinterest-spotify)

多家消費型產品的題目集中在同一節，包含有限記憶體下的熱門項目估計與滑動時間窗。可比較全部歷史紀錄和最近一小時的排行，說明過期事件應在什麼時候移出統計。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、系統設計、評估與可觀測性、團隊合作與行為。

## AI Infrastructure and Platform Companies

### 29．[Databricks](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#databricks)

多個工作執行緒同時送出日誌，再由背景程序成批寫入。可以先釐清每筆資料的排列要求與等待上限，再推演緩衝區已滿、系統準備關閉或寫入服務暫時離線的情況。同一節還可按主題查找相關練習，涵蓋程式與資料結構、模型微調與對齊、評估與可觀測性、客戶現場導入。

### 30．[Groq](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#groq)

從編譯器預先安排每條指令和晶片間資料傳輸的假設出發，練習說明工作如何依序完成。可用兩個同時需要相同資料的運算，畫出相依關係並指出可能等待的時間點。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、系統設計、客戶現場導入、團隊合作與行為。

### 31．[Together AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#together-ai)

串流文字生成服務需要邊運算邊送出內容。可以逐步描述用戶端提早關閉連線後，服務如何停止後續工作、釋放已分配資源，並讓系統知道該次回答只完成了一部分。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、模型微調與對齊、系統設計、客戶現場導入。

### 32．[Hugging Face](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#hugging-face)

題目討論不同模型各自保留完整實作和共用一套抽象層的取捨。可選兩個只有少量差異的模型，解釋重複維護的成本，以及新增特殊行為時共用介面可能遇到的限制。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、模型微調與對齊、系統設計、團隊合作與行為。

### 33．[Scale AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#scale-ai)

標註平台需要追蹤任務從建立、分派到完成的整個過程。可以先列出每個狀態允許哪些操作，再加入兩人同時領取、工作逾時或已提交內容被退回時的處理方式。同一節還可按主題查找相關練習，涵蓋程式與資料結構、模型微調與對齊、系統設計、評估與可觀測性、安全與責任、客戶現場導入。

### 34．[Perplexity](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#perplexity)

多個模型供應商之間需要切換服務。可以將連線失敗、等待逾時和已經收到部分文字分開討論，說明何時能換另一家繼續處理，以及如何避免使用者看到兩份互相衝突的回答。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、知識檢索、系統設計、評估與可觀測性、安全與責任、團隊合作與行為。

## AI-Native Product Companies

### 35．[Cursor (Anysphere)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#cursor-anysphere)

以雜湊樹整理儲存庫內容，讓系統能辨認哪些檔案發生變化。可畫出資料夾底下一個檔案更新後，哪些上層節點也需要重新計算，並延伸討論如何減少重新建立索引的範圍。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、知識檢索、代理與工具運用、系統設計、評估與可觀測性、團隊合作與行為。

### 36．[Cognition (Devin, Windsurf)](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#cognition-devin-windsurf)

在有限時間內從頭規劃一個程式設計代理，得先決定最小可交付範圍。可列出讀取專案、修改檔案、驗證結果和停止條件，說明剩下時間要先補足哪一類失敗處理。同一節還可按主題查找相關練習，涵蓋代理與工具運用、模型微調與對齊、系統設計、評估與可觀測性、安全與責任、客戶現場導入。

### 37．[Sierra](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#sierra)

從客服代理偶爾錯誤確認操作的案例著手，練習在陌生專案中追查問題。可先比對對話紀錄、後端真正執行的動作和回傳訊息，找出助理在哪一步把未完成的請求當成成功。同一節還可按主題查找相關練習，涵蓋程式與資料結構、知識檢索、代理與工具運用、評估與可觀測性、安全與責任、多模態及語音、團隊合作與行為。

### 38．[Harvey](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#harvey)

文件切分題要求保留完整條款及其上下文。可拿包含多層編號、交叉引用與長段附註的文件，討論如何讓每個片段都能指回原本章節，並處理單一條款超過長度限制的情況。同一節還可按主題查找相關練習，涵蓋程式與資料結構、知識檢索、代理與工具運用、系統設計、評估與可觀測性、安全與責任、客戶現場導入。

### 39．[Glean](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#glean)

多個資料來源各自交回排序結果，最後要整合成使用者可讀的清單。可討論權限過濾應放在哪一步，以及過濾後資料不足時如何補回其他候選，同時處理重複和排序分數差異。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、知識檢索、代理與工具運用、系統設計、評估與可觀測性。

### 40．[Character.AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#characterai)

在固定的文字長度限制下，替下一回合對話挑選要保留的記憶。可從人物設定、最近互動和較久以前的重要事件分配空間，說明刪減各類內容可能如何改變角色的一致性。同一節還可按主題查找相關練習，涵蓋程式與資料結構、語言模型架構、推論服務與顯示卡效能、系統設計、評估與可觀測性、安全與責任。

### 41．[ElevenLabs](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#elevenlabs)

瀏覽器正在播放串流合成語音，使用者卻中途停止收聽。這個情境可以練習分辨停止播放、取消上游生成和清除暫存音訊三件事，並想想怎麼確認舊聲音不會繼續出現。同一節還可按主題查找相關練習，涵蓋程式與資料結構、推論服務與顯示卡效能、安全與責任、多模態及語音、客戶現場導入。

### 42．[Abridge](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#abridge)

以對話轉成結構化紀錄的品質評估為場景。可從資料完整性、錯誤代價與人工複核角度，說明如何建立對照樣本，以及為什麼只看整體正確率可能漏掉少見但嚴重的錯誤。同一節還可按主題查找相關練習，涵蓋機器學習基礎、推論服務與顯示卡效能、知識檢索、代理與工具運用、系統設計、評估與可觀測性、安全與責任、多模態及語音。

### 43．[Figure AI](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#figure-ai)

利用人類遙控紀錄訓練機器人時，模型自行操作後可能遇到示範資料從未出現的狀態。可以畫出微小偏差逐步累積的過程，討論如何在模擬環境衡量失敗和恢復能力。同一節還可按主題查找相關練習，涵蓋機器學習基礎、推論服務與顯示卡效能、系統設計、評估與可觀測性、安全與責任、多模態及語音。

### 44．[Waymo](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#waymo)

多條可能的移動軌跡需要與實際觀測結果比較。可用短小的座標序列解釋平均偏移和終點偏移為何可能得到不同排名，並交代當每筆紀錄長度不一時，如何排除無效位置。同一節還可按主題查找相關練習，涵蓋程式與資料結構、機器學習基礎、推論服務與顯示卡效能、系統設計、評估與可觀測性、多模態及語音。

## Forward-Deployed and Enterprise AI

### 45．[Palantir](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise#palantir)

從計算不同形狀面積的小型設計題，延伸到需求增加時如何維持清楚的介面。可以先說明加入新形狀需要修改哪些部分，再用一組不完整輸入示範如何向使用者交代限制。同一節還可按主題查找相關練習，涵蓋程式與資料結構、知識檢索、代理與工具運用、系統設計、評估與可觀測性、客戶現場導入、團隊合作與行為。

查核於 2026-12-18 · [目錄版本](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise/tree/b66c25436adedc80de4dfa6cb6ff7c9f96137272) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
