---
title: Knowledge Catalog
repository: GoogleCloudPlatform/knowledge-catalog
category: RAG & 知識管理
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 8b142270e64175dd4ba7b8e492c0c97f7c199681
tested: false
item_count: 18
---

# Knowledge Catalog｜18 份資料目錄工具、範例與導讀

[專案首頁](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/8b142270e64175dd4ba7b8e492c0c97f7c199681) · [分類導覽](../dashboard/rag.md)

依固定版本下各子目錄的 README 排列，含入口文件與測試資料說明。第 2 至 5 項為已凍結的 OKF 文件。雲端範例需要相應服務與權限，本次只查閱文件。

## 目錄連接器

### 01．[Knowledge Catalog connector](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/kc-connector/README.md)｜把外部資料來源登記到目錄

用一份設定描述要擷取的資料，讓連接器讀取資料庫等系統的結構說明，轉換成匯入檔，與目標項目群組核對後上傳到 Cloud Storage 並啟動匯入工作。想理解一個目錄如何持續跟著上游更新，可從欄位重新命名時的檢查方式讀起。

## 開放知識格式與三個資料集

### 02．[Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/okf/README.md)｜以開放格式整理資料的背景知識

這份文件保留參考代理如何把資料說明和公開文件編成可閱讀的知識包。可以用來研究哪些內容要放在首頁、哪些要獨立成頁，以及如何保留出處。此處副本已凍結，現行規格與範例請到[獨立專案](https://github.com/GoogleCloudPlatform/open-knowledge-format)查閱。比對時也可觀察不同範例如何標示各頁的來源。

### 03．[Bitcoin public dataset](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/okf/samples/crypto_bitcoin/README.md)｜分辨資料表各自記錄的事件

以 BigQuery 公開的區塊、交易、輸入與輸出等資料為例，搭配資料表結構說明與最初公告，示範如何替不同粒度的記錄補充定義。閱讀時可挑同一筆交易，追蹤哪些欄位屬於整筆交易、哪些屬於其中一筆輸出，理解跨表統計為何容易重複。

### 04．[GA4 Google Merchandise Store](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/okf/samples/ga4_merch_store/README.md)｜解讀巢狀的網站事件資料

用已模糊處理的商店事件資料與 GA4 匯出文件，示範如何解釋事件名稱、參數與商品欄位。可先挑一次購買事件，列出哪些數字描述訂單、哪些描述單項商品，再核對知識頁有沒有說明展開重複欄位後應如何計數。尤其要檢查一張訂單含多項商品的例子。

### 05．[Stack Overflow public dataset](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/okf/samples/stackoverflow/README.md)｜把問答、留言與標籤串起來

這個公開範例包含提問、回答、作者、投票、留言、標籤和編輯歷程，能拿來觀察複雜資料表之間的關係如何呈現。若想整理技術討論，可沿著一個問題回查被接受的回答與後續補充，檢查知識頁能否區分原始主張和後來的更正。

## 代理應用範例

### 06．[Samples](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/README.md)｜從工作需求找到對應代理範例

這份入口把工作分成四類，分別處理找資料、補說明、傳遞治理資訊，以及檢查政策。遇到資料查不到的狀況，可以先判斷是搜尋詞和正式名稱不同、根本沒有欄位說明，還是規則限制了使用方式，再進入對應的範例看輸入需求。

### 07．[Discovery Agent](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/discovery/README.md)｜將複雜問題拆為多次目錄搜尋

使用者常把多個條件塞在一句話裡，例如要找特定地區、特定期間而且已有定義的資料表。這個代理先拆解語意，建立數個相關查詢，再將候選結果重新排序。適合拿一個已知正確答案的問題，觀察哪個查詢找回了原來漏掉的項目。

### 08．[Enrichment Agent 範例](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/enrichment/README.md)｜利用其他文件補全資料項目的說明

把資料表當成待研究的對象，從其他資訊來源尋找能解釋其用途的材料，再產生目錄中的說明。可用一個看不出意義的縮寫欄位試讀，檢查代理提出的定義是否對應正確版本，以及原文件缺乏依據時有沒有留下待確認的部分。同一欄位若有兩種說法，先保留各自的依據。

### 09．[FilesKB MCP Server](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/enrichment/src/tools/fileskb/README.md)｜讓補充說明的代理讀取指定資料夾

這份範例展示如何將既有檔案加入資料來源。服務在指定的根目錄中提供檔案列表、搜尋與讀取能力，讓代理參考資料字典或操作手冊。若想了解自己的 Markdown 如何參與查詢，可先準備兩個名稱相似的檔案，觀察結果能否指回正確文件。

### 10．[Governance Agent](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/governance-agent/README.md)｜追蹤欄位說明與品質資訊如何傳遞

利用欄位之間的來源關係與資料集洞察，協助傳遞說明、詞彙表術語、政策標記和品質分數。可以先看一張來源表如何產生下游報表，再檢查哪些定義能沿用，哪些在彙總、換算單位或改變統計期間後需要另外說明。例如平均值和總量就需要分開標記。

### 11．[Policy-as-Code Agent](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/samples/policy-as-code-agent/README.md)｜將口語規則轉成可驗證的目錄檢查

使用自然語言描述資料管理規則，讓代理轉成能在 Knowledge Catalog 和 BigQuery 相關資訊上執行的檢查。閱讀時可設想「每一欄都要有說明」的案例，分別準備正常、空白與例外項目，核對規則是否找出真正需要處理的欄位。

## 目錄管理工具與示範

### 12．[Toolbox](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/README.md)｜辨別哪個工具負責保存或產生說明

這份工具入口同時介紹 Metadata as Code 和可自訂的 Enrichment Agent。前者處理目錄資訊如何以檔案保存與同步，後者協助產生和更新內容。對經營知識庫的人，適合藉此劃分哪些欄位由人維護、哪些允許模型提出修訂建議。

### 13．[Enrichment Agent 工具](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/enrichment/README.md)｜將補充背景資料的步驟做成可重跑流程

這個工具版提供 kcagent 命令列介面，並依賴 Metadata as Code 的工作方式。可以先讀現有目錄項目，設定要從哪些來源取得解釋，再檢查新增說明。若每次都有相同批次的資料要補齊，可觀察哪些設定可以共用，哪些必須依題材調整。

### 14．[Metadata as Code](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/mdcode/README.md)｜讓目錄欄位與長篇說明可以分開維護

將目錄項目保存成可追蹤變更的檔案，搭配 YAML 欄位、相鄰的 Markdown 說明與目錄快照。對個人收藏最容易借用的做法，是讓固定格式保存識別碼和出處，文章保留背景及例外情況，更新時就能分辨資料變動與文字校訂。

### 15．[Metadata as Code Demo](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/mdcode/demo/README.md)｜從一份 BigQuery 資料集走到知識頁

示範需要具備相應 API 權限的雲端專案和已設定的 gcloud。從 BigQuery 資料集開始，逐段看知識庫、OKF Wiki 和技能如何接續使用資料。若只想理解文件組織方式，可先比較各階段的輸入與輸出，再決定是否需要建置環境。

### 16．[Generate an Agent Skill](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/mdcode/demo/semantic-model/skill/README.md)｜把業務名詞和規則交給代理使用

將已定義的業務實體、允許的操作與限制，依選定的資料儲存設定產生一個 Markdown 技能資料夾。範例接著用客服需求檢查代理如何理解任務。可留意相同名詞在不同資料來源上的對應，避免把測試環境的表名誤用於另一個環境。

### 17．[Deploying a semantic model](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/mdcode/docs/semantic-model/README.md)｜把邏輯定義對應到實際資料位置

先描述業務實體、關係和計算指標，再由目錄管理這些定義，最後綁定到具體儲存系統。適合研究同一個指標如何跨資料庫維持一致。更新時可分開檢查公式是否改變，以及資料表搬移後需要重設哪些對應關係。這能幫助使用者區分定義變更和單純換位置。

### 18．[Apache Ossie reference examples](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/8b142270e64175dd4ba7b8e492c0c97f7c199681/toolbox/mdcode/tests/libts/semantic/fixtures/ossie/README.md)｜用既有規格範例核對相容性

這份測試資料保留 Apache Ossie 的 TPC-DS 語意模型範例及來源說明，並交代資料來源位置如何調整。閱讀時可比較原始規格、範例中的欄位和本地對應方式，理解匯入成功之後還需要核對哪些實體與關係，才能判斷定義有沒有遺失。
