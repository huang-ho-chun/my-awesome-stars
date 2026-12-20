---
title: "ljg-skills｜閱讀、思考、製圖與寫作"
repository: lijigang/ljg-skills
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 76b5fb9b657f420287a421737a3a9778c9e53379
tested: false
item_count: 26
---

# ljg-skills｜閱讀、思考、製圖與寫作｜26 項

[原始清單](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/README.md) · [分類導覽](../dashboard/ai.md)

依 README 技能表順序排列。預設 master 分支多用 Org-mode，若主要使用 Obsidian，選用 md 分支前先確認各技能的輸出格式。可先用 `bunx skills add lijigang/ljg-skills -l` 只看清單。以下情境為使用示例，未實際執行。

## 技能目錄

### 01．[ljg-analogy](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-analogy/SKILL.md)｜用熟悉的事物理解陌生關係

給它一個難懂的場景，或兩個很像卻容易混用的概念，請它找出兩邊真正對得上的關係。例如用圖書館借閱說明共用資源時，可以順便問數位檔案能同時讀取這件事會讓類比在哪裡失效。這樣的比喻比較適合放進教學筆記，讀者也知道何時應該換一種解釋。

### 02．[ljg-blind](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-blind/SKILL.md)｜回顧對話裡遺漏的問題

指定一天的助理對話，找出思考過程中反覆忽略的角度，再由可取得的微信讀書章節補充。例如多次比較工具都只問速度，便可回頭找是否漏了維護時間和搬移成本。需要先確認當天對話與書籍內容能讀取，沒有來源時不宜直接把推測當成閱讀結論。

### 03．[ljg-business-model](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-business-model/SKILL.md)｜把專案材料排成商業模式畫布

將產品簡介、使用者訪談和營運資訊整理到九個區塊，同時標出原文已知的事實、仍待驗證的推測，以及還缺哪些資料。想弄清楚免費服務由誰負擔成本時，可以把客戶、價值主張和收入來源並排。輸出含圖片、網頁和結構化資料，後續能繼續修訂。

### 04．[ljg-card](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-card/SKILL.md)｜把文章轉成不同形式的圖片

可將文字製成長圖、保留原稿的全文圖卡、漫畫或白板圖。整理訪談原文時，選全文模式可保留原有圖片，不額外生成插畫。想把同一概念解釋給孩子，再試漫畫版。截圖流程另需 Playwright 與 Chromium，安裝技能後還要依文件準備執行環境。

### 05．[ljg-classic](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-classic/SKILL.md)｜古文逐句精讀長圖

把原文、逐字注解、句子意思和整章解讀排進同一張能向下閱讀的圖片，並以圖示說明章節主旨。遇到同一個字在前後兩句意思不同，可以先看局部注解，再回到全章檢查語意。若要保留可搜尋的筆記，請一併保存文字原稿和出處。

### 06．[ljg-learn](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-learn/SKILL.md)｜從八個角度理解概念

把熟悉卻說不清楚的詞拆成歷史、語言、具體現象、形式等八個面向，最末再收斂成一句容易記住的理解。以「效率」為例，日常說法可能指速度，換成量測卻要指定產量和時間。把最後一句拿回兩個例子驗證，能看出是否壓縮掉了重要條件。

### 07．[ljg-paper](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-paper/SKILL.md)｜替沒有背景知識的人讀論文

從研究裡有哪些人、他們做了什麼開始，逐漸說明作者想解決的問題、採用的方法、得到的結果和能夠支持的結論。比較兩篇語音辨識研究時，可以另問它們測試的語言、錄音條件與錯誤算法是否相同，避免只看到一個分數就認定哪個模型較好。

### 08．[ljg-book](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-book/SKILL.md)｜保留一本書交錯的主線

閱讀有多位人物、數條時間線或反覆變化觀點的書時，可以請它把各條主線分開梳理，再說明哪些事件改變後面的判斷。讀完一部企業發展史後，試著將產品、人才和市場三條線擺在一起，就能看出同一次轉折分別影響哪些決策。

### 09．[ljg-qa](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-qa/SKILL.md)｜將長文改寫成連續問答

從文章、書或論文抽出值得追問的主張，將答案分成結論、較精確的表達、推導步驟與適用界線。讀完一篇談遠距工作的報告，可以先問作者如何定義績效，再追問比較對象和例外。複習時先遮住回答，檢查自己是否能說清楚主張成立的條件。

### 10．[ljg-explain](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-explain/SKILL.md)｜用例子解釋概念與公式

從看得見的現象一路解釋到背後的運作方式，再換一個情境讓讀者辨認同一個概念。例如解釋平均值時，可先從幾次通勤時間算起，再加入一次極端塞車，看看結論如何改變。預設直接在對話中展開，適合還沒決定要不要留長篇筆記的人。

### 11．[ljg-rank](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-rank/SKILL.md)｜找出理解一個領域的基本要素

輸入一個領域，請它嘗試找出幾個互相獨立、能共同解釋許多現象的基本要素。整理攝影入門筆記時，可以要求它說明移除其中一個概念後，哪些操作就很難再解釋。這種整理適合拿來檢查課綱缺口，提出的分類仍可再用反例調整。

### 12．[ljg-constraint](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-constraint/SKILL.md)｜辨認哪些限制可以重新討論

針對專案、職務或專業領域，把目前的限制分成硬性條件、可以協商的約定與自己預設的做法。例如每週報表必須交付，是否一定要做成簡報卻可以再問使用者。把理由和決定權分開寫下來，就能找出真正需要取得同意才可以調整的部分。

### 13．[ljg-is](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-is/SKILL.md)｜從名稱追到實際運作

先回答一個詞指的是什麼，再描述它在真實情境裡如何運作，最後把理解改寫成能採取的判斷。像是談到「備份」時，可以先分清副本和歷史版本，接著推演刪除後如何還原。若說不出找回檔案的步驟，就能看見自己仍欠缺哪些資訊。

### 14．[ljg-map](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-map/SKILL.md)｜依文章內容繪製知識地圖

讀入一份講義，提取主要概念、辨認依據與相互關係，再按材料本身的組織方式畫圖。每個節點會有白話說明、簡短表示和具體意義。整理一門課時，可以沿著圖上的連線檢查兩個概念究竟是先後、依賴還是因果關係，再回到原文查證。

### 15．[ljg-mechanism](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-mechanism/SKILL.md)｜比較同一現象的不同成因

從觀察到的結果反推中間發生了哪些事，並列可能的替代解釋，再透過網路資料確認各種推論的依據。若發現改版後等待時間變長，可以分別查詢資料量、網路狀況和後端處理的變化。適合保留已查證的原因與仍不能排除的可能性。

### 16．[ljg-think](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-think/SKILL.md)｜沿著一個觀點持續追問

從一句斷言開始，追問背後還需要哪些前提，直到找出需要先接受或驗證的基本假設。例如覺得會議太多時，可以一路追問為何要同步進度、誰需要即時做決定、哪些資料平時沒有留下。最後整理出的假設能幫助重新定義原本的困擾。

### 17．[ljg-word](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-word/SKILL.md)｜掌握英文單字的核心語意

挑一個在工作文件和日常對話都有不同意思的單字，請它說明這些用法可能共享的語意。例如看到 issue 同時表示議題與發行，可以讓它分開比較名詞、動詞及常見搭配。最後用自己讀過的句子測試，確認解釋沒有牽強地把不同意思硬湊在一起。

### 18．[ljg-writes](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-writes/SKILL.md)｜將觀點寫成能接受反例的文章

先給一句想傳達的主張，再提供所見的實例與可能的例外。技能會協助把抽象看法寫成可以讀懂、可以拿到別處比較的中文文章。例如想寫「自動化能省時間」，也可以請它交代設定和維護需要多久，讓讀者知道哪些工作值得投入。

### 19．[ljg-teach](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-teach/SKILL.md)｜透過選擇和反差帶出新概念

先設計一個讓學習者能根據現有資訊回答的情境，等對方作出選擇，再展示原本沒有想到的結果，最後才說明概念。教平均數與中位數時，可先讓人猜哪一組人收入較高，再換一組分布測試，觀察對方有沒有真正理解極端值的影響。

### 20．[ljg-invest](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-invest/SKILL.md)｜分析一個專案提供的長期價值

作者以能否持續將混亂整理成有用的服務作為分析角度。閱讀一份公司介紹時，可以請它追問誰原本需要花時間協調、產品減少了哪些摩擦，以及這些好處是否持續存在。這是整理商業假設的提問方法，公開數據與個人推論應分開記錄。

### 21．[ljg-read](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-read/SKILL.md)｜陪讀時從具體情境切入

面對一段讀了幾次仍然不懂的材料，可貼入段落和卡住的位置，讓它先講發生了什麼，再整理概念和辨識條件。讀系統設計文章時，可以先從一筆訂單如何流動說起，接著問何時需要佇列。預設直接在對話中呈現，方便邊讀邊追問。

### 22．[ljg-relationship](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-relationship/SKILL.md)｜整理人際互動的不同層次

透過對話把一段關係裡的事件、感受與可能解讀拆開，從不同層次回看反覆出現的互動。若兩人常在討論時間安排時爭執，可以先各自寫下說過的話，再標明哪些是自己的猜測。適合用來準備溝通問題，避免替另一方下定論或假定其動機。

### 23．[ljg-roundtable](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-roundtable/SKILL.md)｜模擬圓桌的多輪討論

把同一個問題交給不同人物視角輪流辯論，每輪用純文字結構圖記下爭點和關係，最後保留整場對話。像是要評估是否建立個人知識庫，可以讓不同立場分別追問維護、使用頻率與可攜性。產生的發言是模擬對話，引用人物真正的主張仍要回查來源。

### 24．[ljg-structure](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-structure/SKILL.md)｜找出反覆發生的問題結構

從一個表面問題辨認是否存在相同的互動模式，再用純文字圖畫出關係，最後設計可以撤回的小實驗。例如收藏愈多反而愈難找到資料，可以先挑一個小分類建立索引，對照查找時間是否縮短，再決定有沒有必要調整其他目錄。

### 25．[ljg-present](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-present/SKILL.md)｜把講稿排成離線簡報

可以要求保留原稿完整排版，也能在明確同意後精簡成講稿。它依內容選擇版面，把中文文字和連線圖形分層處理，產生能離線開啟的單一 HTML，另有講者提示與翻頁功能。交付前先切到投影解析度，檢查長標題、標點和圖線是否仍然對齊。

### 26．[ljg-push](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/skills/ljg-push/SKILL.md)｜同步個人修改過的技能

作者用來將本機技能目錄中的 ljg 系列同步回 GitHub，涵蓋預設的 Org-mode 和 Markdown 兩個分支。這一項適合有維護自己版本需求的人。只想使用現成技能時不用執行，若要同步則先核對遠端目標、兩邊差異與本機是否夾帶私人設定。

[官方使用說明](https://github.com/lijigang/ljg-skills/blob/76b5fb9b657f420287a421737a3a9778c9e53379/README.md) · [版本 76b5fb9](https://github.com/lijigang/ljg-skills/tree/76b5fb9b657f420287a421737a3a9778c9e53379) · [返回分類導覽](../dashboard/ai.md)

2026-12-20 依專案文件整理，未安裝、未執行範例。
