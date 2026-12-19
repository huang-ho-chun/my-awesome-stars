---
title: Build a Large Language Model (From Scratch)
repository: rasbt/LLMs-from-scratch
category: 學習資源與教程
tags: [課程教材, 語言模型]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 5c086406c49b09a1186f2a68c6db92d343b038ef
tested: false
lesson_count: 7
supplement_count: 6
---

# Build a Large Language Model (From Scratch)｜從零建立語言模型 7 章與 5 篇附錄

[官方目錄](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

Sebastian Raschka 的英文書籍配套教材。連結指向作者公開的章節筆記本或附錄資料夾，第 1 章只有書籍目錄。GitHub 提供配套材料，完整書籍需另行取得。

## [準備｜環境與閱讀方式](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/setup)

作者將主要章節的範例設計成一般筆電也能嘗試的規模，有支援的顯示卡時可加速運算。這份設定說明幫忙把套件環境和互動式筆記本準備好。若只想先讀範例，可以先在瀏覽器看筆記本的輸入、輸出與圖表，再判斷是否需要下載資料與權重。

## [第01章｜認識大型語言模型](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/README.md#table-of-contents)

這章先建立全書的工作順序，從大量文字學會預測下一個詞元，再把基礎模型調整成能完成特定任務的模型。拿同一封信來看，接續句子、判斷信件類別與依要求產生摘要，各自期待的輸出都不同。作者沒有為本章另附程式筆記本，標題連回全書目錄。

## [第02章｜把文字轉成模型輸入](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch02/01_main-chapter-code/ch02.ipynb)

一句話要先切成詞元，對應到數字編號，才能轉成模型可運算的向量。本章接著介紹如何利用滑動視窗建立上下文與預測目標，並加入位置資訊。拿一句重複出現同一個字的短句練習，便能看出詞元身分和它在句子裡的位置分別提供了哪些資訊。

## [第03章｜注意力機制](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch03/01_main-chapter-code/ch03.ipynb)

讀到代名詞時，怎麼知道應該參考前面的哪一個人名？這章從各詞元的關聯程度開始，逐步介紹查詢、鍵和值的作用，再到因果遮罩與多頭注意力。沿著矩陣的每一列看，可以理解目前位置能參考哪些資訊，以及為什麼訓練預測時必須遮住未來的文字。

## [第04章｜組裝GPT模型](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch04/01_main-chapter-code/ch04.ipynb)

前一章的注意力只是模型中的一個部分。這堂把詞向量、位置資訊、正規化、前饋網路和殘差連接組成可重複堆疊的區塊，再看模型如何產生下一個詞元的分數。即使架構正確，尚未訓練時產生的句子仍可能毫無意義，正好說明權重扮演的角色。

## [第05章｜利用未標註文字預訓練](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch05/01_main-chapter-code/ch05.ipynb)

把文章切成許多片段，讓每一個位置的下一個詞元成為現成答案，就能從一般文字建立訓練訊號。本章說明如何計算損失、比較訓練與驗證資料、觀察模型生成的樣本。也可以藉由載入既有權重，分辨從零開始學習和接續已有模型的差異。

## [第06章｜微調成文字分類器](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch06/01_main-chapter-code/ch06.ipynb)

這章把原來用於接續文字的模型改成分類器，以判斷訊息是否為垃圾簡訊為例，說明標記資料、輸出類別和訓練目標之間的關係。檢查結果時除了看整體正確率，也能回頭讀被誤判的正常訊息，思考漏掉廣告與錯擋重要通知各會付出什麼代價。

## [第07章｜讓模型遵循指令](https://github.com/rasbt/LLMs-from-scratch/blob/5c086406c49b09a1186f2a68c6db92d343b038ef/ch07/01_main-chapter-code/ch07.ipynb)

同一個基礎模型可能只會仿照問題繼續寫，無法依照要求完成改寫。本章用指令、補充輸入與理想回覆組成訓練樣本，讓模型學習如何回應不同需求。讀範例時可比較微調前後對未見過的指令如何作答，特別注意格式改善時資訊有沒有跟著遺漏。

## [附錄A｜PyTorch入門](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/appendix-A)

若讀到矩陣維度或梯度就容易迷失，這份附錄把張量、基本運算、自動微分和神經網路訓練放回較小的例子裡。可以從一批輸入資料的形狀開始，依序看模型給出的預測、答案與預測的差距，以及更新參數後的變化，再回頭閱讀正文的大型模型。

## [附錄B｜參考資料與延伸閱讀](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/appendix-B)

這部分提供追查概念來源的入口。讀到某個注意力設計或微調方法，若想知道原始研究解決什麼問題，可以先回到對應章節，再對照作者整理的參考資料。閱讀時分清教學用的小型示範與論文實驗所用的資料及規模，避免直接套用研究中的效能數字。

## [附錄C｜習題解答](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/appendix-C)

各章習題提供了從閱讀轉向操作的機會，附錄則把對應的解答整理成可回查的入口。當自己算出的詞元數量或張量形狀不一致，可以先找出第一個不同的中間結果，再檢查視窗長度、批次大小與索引範圍。這樣比直接比對最後一個數字容易找到誤解。

## [附錄D｜改善訓練流程](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/appendix-D)

模型訓練時每次要把權重調整多少，會影響學習是否穩定。這篇延伸主要章節的訓練流程，介紹學習率暖身、餘弦衰減與梯度裁剪。觀察曲線時可分開看剛開始、穩定訓練和即將結束的階段，理解為何不同時間點可能需要不同的更新幅度。

## [附錄E｜用LoRA節省微調參數](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef/appendix-E)

這篇介紹保留原模型權重，另外訓練少量低秩矩陣來表達調整方向的做法。假設同一個模型要分別服務兩種分類需求，便能思考哪些權重可共用、哪些需要分開保存。比較完整微調與 LoRA 時，還要把載入基礎模型所需的記憶體一起列入考量。

查核於 2026-12-18 · [專案快照 5c08640](https://github.com/rasbt/LLMs-from-scratch/tree/5c086406c49b09a1186f2a68c6db92d343b038ef) · 依教材目錄與公開說明整理，未執行範例。
