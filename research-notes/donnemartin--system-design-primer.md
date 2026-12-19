---
title: "The System Design Primer｜設計指南、15 道練習與主題導讀"
repository: donnemartin/system-design-primer
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
last_reviewed: '2026-12-18'
reviewed_commit: ae9bbd7b02d90b9866215de185217d33f39ab733
reviewed_readme_blob: 9e2cdb88dec86c34c9b49b657f5629a1866c6976
tested: false
research_level: A
research_status: completed
lesson_count: 34
---

# The System Design Primer｜設計指南、15 道練習與主題導讀

[原始目錄](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/README.md) · [回學習資源導覽](../dashboard/learning.md)

[繁體中文教材](https://github.com/donnemartin/system-design-primer/blob/master/README-zh-TW.md) · 共 34 節，依英文主目錄展開兩組面試題。題目連至講義或筆記本，延伸問題為自擬，未執行程式。

## [01｜讀書計畫](https://github.com/donnemartin/system-design-primer#study-guide)

依準備時間和已有經驗調整閱讀安排，從基礎觀念進到設計題與口頭演練，適合用一個熟悉的服務貫穿各主題。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看哪一段最難向同事解釋，據此決定先補資料庫、快取或網路知識。把不熟的元件標在同一張圖上，下次複習就能看出彼此的依賴關係。

## [02｜系統設計面試四步驟](https://github.com/donnemartin/system-design-primer#how-to-approach-a-system-design-interview-question)

由釐清使用情境與限制開始，先畫整體架構，再深入關鍵元件，最後用估算與故障情境檢查可擴充性。可以從這個問題開始推演，如果只能多問面試官一項需求，哪個答案會讓你改變整套架構？例如讀取可以落後幾分鐘和必須隨時精確，會影響快取與資料庫副本的安排，這就是值得先問清楚的條件。

## [03｜短文分享與短網址](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/pastebin/README.md)

把短文內容與對外的短代碼分開保存。這題適合練習估計每日新增資料量，以及如何加速讀取熱門內容。練習時先假設某一篇貼文突然被大量轉傳，同時間原作者要求刪除該篇內容。試著從主要資料庫一路追到各地快取，確認刪除請求如何傳遞，以及轉址和直接讀取有沒有相同的到期規則。

## [04｜動態牆與搜尋](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/twitter/README.md)

同一篇貼文需要出現在追蹤者的動態牆，也要能依關鍵字查到。比較依時間排序的清單與搜尋索引如何更新。設計時要回答一個具體問題，作者修改貼文時，哪些地方需要跟著調整才不會讓讀者看見舊內容？可分別估算同步更新索引需要等多久，與背景處理時讀者可能看到多久的舊版本，再依內容的時效要求選擇。

## [05｜網頁索引蒐集](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/web_crawler/README.md)

從待處理網址出發，區分抓取頁面、解析連結和儲存結果。排程時還需要控制對每個站點的請求頻率。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看某個站點回應變慢時，其他網站的待辦工作能不能繼續進行。可以比較共用佇列與按站點分組兩種排程，檢查等待時間的差異。

## [06｜個人財務彙整](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/mint/README.md)

從多個來源匯入交易紀錄，整理成使用者能查詢的分類與趨勢。這題特別適合練習處理資料來源更新時間不一致。可以從這個問題開始推演，同一筆交易先顯示為待處理，隔天才正式入帳，彙總金額如何避免重算？可先觀察交易識別碼是否固定，再決定更新舊紀錄或新增一筆。最後用帳戶總額反推彙整結果是否正確。

## [07｜社群關係資料結構](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/social_graph/README.md)

把人當作節點、關係當作連線，觀察尋找共同朋友與找出兩人之間最短路徑需要走訪多少資料。練習時先假設一個擁有大量朋友的節點被反覆查詢，導致某台儲存主機負載異常。先比較讀取一位朋友的清單和一次展開兩層關係會多出多少查詢，再討論分批讀取與快取熱門節點的代價。

## [08｜搜尋引擎的鍵值儲存](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/query_cache/README.md)

以查詢字串作為索引，重用已算好的結果。這題把儲存成本、查詢延遲與搜尋內容的新鮮度放在一起比較。設計時要回答一個具體問題，同一組關鍵字在不同地區可能有不同結果，快取鍵該納入哪些條件？試著把語言和地區分別加入索引，比較錯誤命中的機率與需要保留的快取數量，找出可以合併的情況。

## [09｜商品分類銷售排行](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/sales_rank/README.md)

把訂單事件依商品分類與時間彙總，練習在大量即時寫入的同時，讓熱門榜單仍能快速讀取。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看一張訂單取消後，商品本身和所屬類別的銷量名次各要怎麼修正。核對明細、分類小計與榜單的時間範圍，能發現重複扣減的問題。

## [10｜AWS 百萬使用者架構](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/system_design/scaling_aws/README.md)

從少量伺服器逐步擴充到多個可用區，理解分流、靜態資源分發和資料庫讀取副本各自解決的問題。可以從這個問題開始推演，流量突然集中在讀取圖片，應該先增加應用主機，還是把圖片移到更靠近使用者的位置？先查看請求內容的大小和使用者所在地，再看原站的處理時間，便能分辨傳輸距離與運算負載各占多少。

## [11｜雜湊映射表](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/hash_table/hash_map.ipynb)

物件設計從鍵值的新增、查詢和刪除開始，練習定義碰撞時的處理方式，並考慮容量不足時何時擴充。練習時先假設兩把不同的鍵落到同一個位置，其中一筆資料被刪除後另一筆也查不到了。試著在紙上放入三組會碰撞的鍵，再分別畫出查找與刪除走過的位置，看是哪一步截斷了後面的搜尋路徑。

## [12｜近期最少使用快取](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/lru_cache/lru_cache.ipynb)

把快速尋找指定項目與維護使用順序拆開，理解為什麼常把雜湊表與可快速移動節點的串列放在一起。設計時要回答一個具體問題，容量只有三筆時，依序讀入甲乙丙、再讀甲、最後新增丁，應該淘汰哪一筆？把每次操作後的順序寫出來，記得命中既有資料也會改變順序。這能說明只靠新增時間淘汰的做法有何不同。

## [13｜客服中心](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/call_center/call_center.ipynb)

用來電、接線人員與轉接規則練習分配物件責任。區分判斷誰能接聽、更新忙碌狀態與保留通話歷史的職責。先列出設計時必須維持的條件，試著用一個常見情境檢驗。再看沒有合適人員空閒時，等候和轉交上層的決定由哪一個物件負責。再試著讓同一位客服同時收到兩筆指派，觀察哪個物件須先變更狀態。

## [14｜一副撲克牌](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/deck_of_cards/deck_of_cards.ipynb)

從花色、點數、牌堆與玩家手牌設計物件，將共用的洗牌發牌行為和各種遊戲自己的計分方式分離。可以從這個問題開始推演，增加一款點數算法不同的遊戲時，哪些物件能保留，哪些規則必須重新提供？先寫下牌堆需要提供的最少操作，再看洗牌是否需要知道遊戲種類，這能幫助判斷規則是否放在適當的位置。

## [15｜停車場](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/parking_lot/parking_lot.ipynb)

從車種、車位尺寸與樓層區分不同物件，練習把尋找空位、占用車位和離場釋放安排在合適的地方。練習時先假設同一格車位被兩個入口同時選中，其中一名駕駛抵達後才發現車位已被使用。用兩張請求單依時間排列查詢、保留和入場三個動作，檢查在哪一步更新狀態，才能讓另一個入口及時改派。

## [16｜聊天伺服器](https://github.com/donnemartin/system-design-primer/blob/ae9bbd7b02d90b9866215de185217d33f39ab733/solutions/object_oriented_design/online_chat/online_chat.ipynb)

這裡聚焦單一程式中的使用者、會話和訊息物件。比較私人對話與群組聊天如何共用發送和儲存行為。設計時要回答一個具體問題，成員離開群組後，應由誰決定他能否讀取離開前的歷史訊息？可以把每則訊息的建立時間和加入、離開時間並排，逐一驗證重新加入後應該看到的範圍，避免權限含糊。

## [17｜環狀陣列｜待補解答](https://github.com/donnemartin/system-design-primer#object-oriented-design-interview-questions-with-solutions)

原目錄列出題目並開放投稿，目前只適合自行推演。可把邏輯起點和實際儲存位置分開，用環狀索引描述輪替。先列出設計時必須維持的條件，試著用一個常見情境檢驗。再看最後一個位置再往後一步時，索引如何回到開頭而不搬移整個陣列。再試一次反向移動和整圈平移，檢查起點與陣列長度的換算。

## [18｜基礎主題入口](https://github.com/donnemartin/system-design-primer#system-design-topics-start-here)

作者把擴充服務的影片和文章放在技術主題之前，方便先建立整體印象，再回來查詢各個元件。可以從這個問題開始推演，如果原本只有一台主機，增加第二台時第一個必須處理的共用狀態是什麼？可以把登入狀態、上傳檔案和資料表分開看，試想同一位使用者的下一次操作若換了機器會發生什麼事。

## [19｜效能與擴充性](https://github.com/donnemartin/system-design-primer#performance-vs-scalability)

單一請求現在能跑多快，與提高負載並增加資源後能否維持服務品質，是兩個需要分別量測的問題。練習時先假設應用主機數量翻倍，整體處理量卻只提高一成，資料庫連線仍長時間等待。先分別量測排隊時間、執行時間與資料庫連線占用率，再推算只增加應用主機，還有多少改善空間。

## [20｜延遲與吞吐量](https://github.com/donnemartin/system-design-primer#latency-vs-throughput)

把單筆作業完成需要的時間，與整個服務每秒能完成多少工作分開觀察，理解批次處理可能帶來的取捨。設計時要回答一個具體問題，將每一百份報告合併一次寫入時，最早抵達的使用者要多等多久？替第一份和最後一份報告分別畫出時間線，便能理解為何整體處理量提高時，個別需求的等待時間仍可能變長。

## [21｜可用性與一致性](https://github.com/donnemartin/system-design-primer#availability-vs-consistency)

從網路分割時的行為理解 CAP。當兩組節點無法聯繫，系統可能需要暫停某些操作，才能維持一致的讀取結果。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看跨機房連線中斷後，哪些查詢還能使用稍早的資料，哪些更新必須暫停。可用商品介紹和庫存扣減做對照，分別列出讀到舊資料的後果。

## [22｜一致性模式](https://github.com/donnemartin/system-design-primer#consistency-patterns)

比較弱一致、最終一致和強一致，重點在於資料寫入完成後，不同讀者何時可以觀察到同一份結果。可以從這個問題開始推演，剛改完個人資料就重新整理頁面，短暫出現舊名字對這個服務有多大影響？對照同一位使用者剛完成修改和其他人讀取公開頁面兩種情境，想想兩者是否都需要同樣嚴格的讀取保證。

## [23｜可用性模式](https://github.com/donnemartin/system-design-primer#availability-patterns)

從故障切換、資料複寫與可用率估算，理解備援系統怎麼接手工作，以及共用依賴可能造成的單點故障。練習時先假設主要機器停止回應，備援機器已經啟動，但有部分使用者仍連到舊位址。沿著名稱解析、流量入口和應用主機逐層查找，分開計算偵測故障、切換服務與舊連線失效需要的時間。

## [24｜網域名稱系統](https://github.com/donnemartin/system-design-primer#domain-name-system)

沿著名稱解析過程，了解快取與有效時間如何影響連線速度，以及更換服務位址後的生效時間。設計時要回答一個具體問題，需要在短時間內搬遷服務時，應該提前多久調整名稱紀錄的快取時間？將切換前已取得的快取納入推算。若只更動權威伺服器上的紀錄，客戶端仍可能沿用上次拿到的舊位址。

## [25｜內容傳遞網路](https://github.com/donnemartin/system-design-primer#content-delivery-network)

比較事先把檔案推到邊緣節點，以及有人要求時才從原站載入兩種做法，考慮檔案熱度和更新頻率。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看一張首頁圖片換版後，哪些節點可能仍有舊圖，改用帶版本的檔名會如何影響讀取。把新舊網址對應到實際檔案，再檢查引用圖片的頁面是否也被快取。

## [26｜負載平衡器](https://github.com/donnemartin/system-design-primer#load-balancer)

把流量分送到多台後端並排除失效主機，比較依網路連線或應用內容選擇目的地的差別。可以從這個問題開始推演，某台主機仍能接受連線卻無法處理訂單時，健康檢查需要測到哪一層？可在測試環境分別模擬資料庫逾時和程序中止，觀察哪一種探測方式能把無法服務的節點及時移出。

## [27｜反向代理](https://github.com/donnemartin/system-design-primer#reverse-proxy-web-server)

由同一入口代替後端接收請求，理解終止加密連線、壓縮回應和提供靜態內容時，哪些工作可以集中處理。練習時先假設新版本上線後直接連後端正常，經過代理卻一直回傳舊頁面。比較兩條路徑的快取標頭、目的主機與回應時間，就能分辨是代理仍保留副本，還是請求送到了舊版服務。

## [28｜應用層](https://github.com/donnemartin/system-design-primer#application-layer)

把使用者請求的處理邏輯從資料保存與背景工作分開，思考服務邊界如何影響獨立部署和故障範圍。設計時要回答一個具體問題，若排程產生報表拖慢登入流程，優先把哪一段工作移到獨立程序？先標出兩者共用的處理程序與連線資源，再檢查隔離工作後還有哪些資料庫或磁碟瓶頸會同時影響兩者。

## [29｜資料庫](https://github.com/donnemartin/system-design-primer#database)

從關聯式資料庫的複寫、分片與索引讀到不同非關聯儲存模型，練習依查詢形態與更新方式選擇儲存方案。先畫出一次正常請求的完整路徑，標出每一步讀取與寫入的資料。再看依客戶編號分片後，跨所有客戶查詢同一日期的報告需要訪問幾個節點。同一份資料再試一次按日期分片，對照日常查詢與月報各自的代價。

## [30｜快取](https://github.com/donnemartin/system-design-primer#cache)

討論資料放在哪一層、讀取失敗時誰回填，以及更新時由應用程式或快取服務負責維持資料可用。可以從這個問題開始推演，同一批熱門資料同時到期時，怎樣避免大量讀取一起回到原始資料庫？比較錯開到期時間、預先補入資料及同一時間只讓一筆查詢回填的差別，並標明各自會保留多久的舊值。

## [31｜非同步處理](https://github.com/donnemartin/system-design-primer#asynchronism)

用工作佇列延後不必立即完成的任務，區分成功接收工作和真正完成工作，並考慮消費速度落後的情況。練習時先假設前端持續顯示提交成功，後端等待處理的報告卻累積到數個小時。可以同時觀察最舊任務的等待時間與每分鐘進出佇列的筆數，用來判斷擴充工作程序後多久能消化積壓。

## [32｜通訊方式](https://github.com/donnemartin/system-design-primer#communication)

從傳輸協定到遠端程序呼叫與資源導向介面，了解可靠傳輸、介面約定和來回次數如何影響服務互動。設計時要回答一個具體問題，兩個服務交換大量細小訊息時，該保留逐筆呼叫還是改為批次傳遞？除了比較總傳輸量，也要試想其中一筆失敗時需要重送多少資料，以及使用者能否先取得已完成的部分。

## [33｜安全性](https://github.com/donnemartin/system-design-primer#security)

這一節提供延伸閱讀入口。設計時可以先界定登入身份、可讀取的資源和不同服務之間需要信任的範圍。先列出設計時必須維持的條件，試著用一個常見情境檢驗。再看一般成員和管理者開啟同一份報告時，各層是否只傳回該角色可以閱讀的欄位。把可見欄位逐項列出來，並檢查下載版本是否使用相同的權限判斷。

## [34｜附錄｜估算參考](https://github.com/donnemartin/system-design-primer#appendix)

利用常見延遲量級、數量換算和其他架構案例，快速檢查自己的容量假設。歷史資料適合當作估算的起點。可以從這個問題開始推演，每天產生十萬份報告時，保存一年需要多少容量，加入副本和備份又會增加多少？把每份檔案的平均大小、保存天數與份數列成算式，最後拿一小批真實輸出核對單位與壓縮比是否合理。


查核於 2026-12-18 · [查核版本 ae9bbd7](https://github.com/donnemartin/system-design-primer/tree/ae9bbd7b02d90b9866215de185217d33f39ab733) · 依專案文件整理，未執行範例。
