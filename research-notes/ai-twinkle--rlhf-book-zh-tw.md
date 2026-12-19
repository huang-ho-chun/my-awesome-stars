---
title: 從人類回饋中強化學習
repository: ai-twinkle/rlhf-book-zh-tw
category: 學習資源與教程
tags: [課程教材, 強化學習]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 41834be9275d000a864e275a7347e7e13941536e
tested: false
lesson_count: 17
supplement_count: 3
---

# 從人類回饋中強化學習｜17 章與 3 篇附錄

[官方目錄](https://github.com/ai-twinkle/rlhf-book-zh-tw/blob/41834be9275d000a864e275a7347e7e13941536e/README.md) · [互動版與參考文獻](https://apps.twinkleai.tw/rlhf-book-zh-tw/) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

Twinkle AI Community 依 Nathan Lambert 2026 年 7 月 1 日版教材製作的非官方繁中翻譯。各標題開啟互動版，包含章節文字與操作實驗。

## [第01章｜導論](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch01.html)

為什麼只靠預測下一個詞，還不足以讓模型成為好用的助理？本章用互動流程串起示範、比較回答和調整模型三個步驟。拿一則改寫要求來看，可以分別觀察人要提供什麼資料、哪些偏好會變成分數，以及模型如何根據這些分數改變後續回答。

## [第02章｜RLHF簡史](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch02.html)

時間軸從偏好式強化學習的發展開始，延伸到語言模型與聊天助理普及後的研究。這章適合用來區分一個方法何時提出、何時被帶進文字生成，以及何時開始大規模應用。沿著不同年份看，可以理解研究者為何從直接設計分數轉向請人比較兩個結果。

## [第03章｜訓練總覽](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch03.html)

用恆溫器模擬器觀察狀態、動作與獎勵的關係，再把它們對應回語言模型生成回答的過程。這章也比較 InstructGPT、Tülu 3 和 DeepSeek R1 等訓練安排，讓讀者能拆解一份模型報告，找出各階段採用什麼資料，以及回饋從何而來。

## [第04章｜指令微調](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch04.html)

聊天介面上的使用者和助理對話，進到訓練資料時會變成一串帶有角色標記的文字。用範本建構器切換不同格式，觀察分隔符號及結束標記如何變動，再開啟損失遮罩，看看哪些位置真正參與學習。這能解釋同一份對話換模型時為何需要重新整理。

## [第05章｜獎勵模型](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch05.html)

如果甲回答比乙回答高兩分，代表大家一定會選甲嗎？這章介紹 Bradley–Terry 模型，讓讀者調整兩個回答的分數差，觀察偏好機率如何改變。接著比較只評最終結果、逐步檢查過程及交由語言模型評審的做法，了解每種分數能支持的判斷。

## [第06章｜強化學習](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch06.html)

模型偶然產生一次好答案，下一次應該多鼓勵這種回答？這章從策略梯度談起，用 PPO 實驗觀察裁剪範圍如何限制更新誘因，再用 GRPO 比較同組答案的相對表現。特別留意一組答案都得高分時，分數彼此的差距還能提供多少學習訊號。

## [第07章｜推理與推論時擴展](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch07.html)

讓模型多答幾次可能提高找到正解的機會，但實際使用時還要能挑出正確的一份。互動模擬將多次嘗試中至少一次答對的機率，與把最多人選的答案當成結果的表現放在一起看。這章也討論有客觀驗證方式的任務如何提供訓練推理能力的回饋。

## [第08章｜直接對齊演算法](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch08.html)

同一個問題已有一份較受偏好的回答和一份落選回答，能否直接拿這組比較來訓練？本章介紹 DPO 的推導與假設，透過損失曲面觀察模型對兩個回答的相對偏好如何改變。也說明固定資料與持續重新取樣的差別，幫助判讀實驗所用的訓練條件。

## [第09章｜拒絕採樣](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch09.html)

模型先提出多個候選答案，再由評審挑選較好的結果，可以當場交付，也能留下來當下一輪訓練資料。這章用模擬器比較拒絕採樣與多選一的做法。改變候選數量時，可同時觀察挑中好答案的機會和需要評閱的數量，估算多生成幾次是否划算。

## [第10章｜偏好的本質](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch10.html)

三個人各自都有清楚的排序，合在一起卻可能出現甲勝乙、乙勝丙、丙又勝甲的循環。這章用孔多塞悖論解釋個人偏好與群體選擇的差異，再從不同學科理解效用。看到「人類偏好」這個說法時，就能進一步追問受訪者是誰、分歧如何處理。

## [第11章｜偏好資料](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch11.html)

這次換讀者扮演標註員，從幾個回答中挑出較符合需求的一份。比較時可留意答案出現的順序、篇幅和語氣是否悄悄影響判斷。章節把這些體驗連回資料收集過程，說明為何任務說明、評選標準與標註者的一致性都會影響最後學到的行為。

## [第12章｜合成資料與蒸餾](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch12.html)

教師模型除了提供一個答案，也能提供其他候選答案各有多大可能。透過軟標籤實驗調整分布，可以看出第二名和第三名的相對差距還保留了哪些資訊。這章將知識蒸餾連回合成資料的用途，幫助理解學生模型可能同時學到教師的能力和偏誤。

## [第13章｜工具使用](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch13.html)

查詢明天行程時，模型要先選對工具、提供日期，等結果回來再整理成文字。這章用流程模擬器拆解每一輪對話，讓讀者看見工具呼叫與一般回答的不同。若最後報錯時間，便能分段確認是日期參數有誤、外部資料過期，還是模型讀錯了回傳內容。

## [第14章｜過度最佳化](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch14.html)

把篇幅當成解說完整度的替代指標，一開始可能有用，持續追求字數卻容易得到冗長答案。本章透過模擬呈現古德哈特定律，觀察代理分數提高時真正重視的品質如何變動。兩條曲線開始分離的地方，有助理解為何訓練之外還需要獨立評估。

## [第15章｜正則化](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch15.html)

模型在追求偏好分數之餘，通常也希望保留原有能力。這章介紹用 KL 散度衡量分布差異的想法，讓讀者比較交換兩個分布的順序後，最佳化行為如何改變。當參考答案有多種合理寫法時，可以觀察模型是努力涵蓋多種選擇，還是集中在其中一種。

## [第16章｜評估](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch16.html)

兩個模型在同一份測驗只差一分，值得因此更換模型嗎？本章用評估雜訊模擬器呈現分數可能出現的波動。調整條件後反覆比較結果，可以分清單次領先和持續優勢。閱讀排行榜時，也能據此檢查題目數量、評分方式及重複測量的結果是否足以支持結論。

## [第17章｜模型性格](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/ch17.html)

同樣是提醒期限，助理可能表現得熱情、謹慎或非常直接。本章用性格向量調音台展示調整行為傾向時，文字風格可能如何變化。可以拿同一個問題比較不同輸出，分別檢查語氣、資訊量與事實是否改變，避免把更有自信的表達當成更可靠的答案。

## [附錄A｜詞彙抽認卡](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/appa.html)

閱讀訓練流程時，策略、獎勵與參考模型等名詞常在同一段出現。這份附錄提供詞彙抽認卡，方便在碰到陌生縮寫時回查定義。可以先想像它在回答生成或評分時負責哪個環節，再翻面核對，將原本孤立的名稱放回整體流程裡理解。

## [附錄B｜回答長度與偏好](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/appb.html)

兩份資訊相同的答案，其中一份多加例子與修飾，評閱時可能就顯得更用心。這篇附錄用互動體驗說明長度偏誤，讓讀者重新檢視自己喜歡的是額外資訊還是較長的篇幅。對照需要簡答與需要教學的兩種問題，更能理解不同任務為什麼要分開評量。

## [附錄C｜評測變異查核](https://apps.twinkleai.tw/rlhf-book-zh-tw/chapters/appc.html)

當別人的模型評測很難重現，這份附錄提供查核評測變異的入口。可以把兩次評估所用的題目、提示格式、生成設定與評分條件逐一對照，找出可能影響結果的差異。先弄清楚實驗改動了哪些因素，再判讀分數升降，能避免把設定差異歸因於模型本身。

查核於 2026-12-18 · [專案快照 41834be](https://github.com/ai-twinkle/rlhf-book-zh-tw/tree/41834be9275d000a864e275a7347e7e13941536e) · 依教材目錄與公開說明整理，未執行範例。
