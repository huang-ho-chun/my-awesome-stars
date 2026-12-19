---
title: 動手學大模型
repository: Lordog/dive-into-llms
category: 學習資源與教程
tags: [課程教材, 大模型實作]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: f84c04268794ef94f8949808bbc14ab8636763a0
tested: false
lesson_count: 11
supplement_count: 0
---

# 動手學大模型｜11 堂專題實作

[官方目錄](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

依原版教程目錄排列，每個標題直達投影片。搭配的實驗說明與影片可從官方目錄開啟。另行連出的[昇騰系列](https://www.hiascend.com/edu/growth/lm-development#classification-floor-1)屬另一套教材。

## [第01課｜微調與部署](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter1/dive-into-llm.pdf)

以一個已經能理解文字的模型為起點，這堂說明如何挑選預訓練模型、準備特定任務的資料，再把調整後的模型提供給應用程式使用。假設要整理客服信件，可以先看它能否區分退貨與換貨，再確認實際提供服務時仍能接受相同格式的輸入。

## [第02課｜提示學習與思維鏈](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter2/dive-into-prompting.pdf)

同一道推理題換個問法，答案就可能改變。本課從呼叫語言模型服務談起，說明指令、示範和分步解題提示如何影響輸出。閱讀範例時可以固定題目和模型，只改一個提示條件，再用已知答案比對正確率，分清文字更有條理與答案真的改善有何差異。

## [第03課｜知識編輯](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter3/dive_edit_0410.pdf)

模型一直把某人的職稱說錯，除了重新訓練，還有哪些局部修改方法？這堂介紹知識編輯的工具、做法和評估方式。改完一個事實後，可用原句、換句話說的問題與無關事實分別檢查，觀察修正是否只對特定問法有效，或意外影響到其他原本正確的資訊。

## [第04課｜數學推理](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter4/math.pdf)

本課用小型推理模型的蒸餾案例，說明如何利用較強模型提供的解題示範，讓較小模型學習數學推理。可以留意訓練資料裡有哪些題型，以及評估題目是否足夠不同。若只背熟一種算式，換個數字或變更條件便答錯，就需要重新檢查示範的多樣性。

## [第05課｜文字浮水印](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter5/watermark.pdf)

一段文字看起來完全自然，仍可能含有可由統計方法辨認的訊號。本課介紹語言模型產生文字時加入浮水印的概念，以及判讀結果時會遇到的限制。以很短的訊息和完整長文為例，兩者能提供的證據量不同，單一偵測分數不足以斷定文章的實際作者。

## [第06課｜模型越獄與安全評估](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter6/dive-Jailbreak.pdf)

這堂從模型可能偏離原有回覆規範的現象，討論安全評估為什麼需要多種情境。閱讀時可以把模型應遵守的規則、使用者想完成的任務與實際回覆分開記錄。除了看能否拒絕不當要求，也要留意是否連正常的教學或求助內容都遭到誤判。

## [第07課｜大型語言模型與隱寫](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter7/stega.pdf)

同一句意思可以有多種自然的說法，這個選擇空間也讓文字有可能承載字面以外的訊息。本課介紹語言模型隱寫的研究問題，適合與上一個浮水印主題對讀。前者關心訊息如何被承載，後者關心來源能否辨識，兩者評估時所需要的證據有所不同。

## [第08課｜多模態模型](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter8/mllms.pdf)

當使用者附上一張圖表再詢問趨勢，模型要把圖像中的座標、顏色和文字問題對應起來。這堂介紹多模態模型如何結合不同形式的資料，涵蓋理解與生成兩類需求。可把辨識圖例、描述走勢和根據描述畫圖分開觀察，理解一種任務表現好能說明哪些能力。

## [第09課｜圖形介面代理](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter9/GUIagent.pdf)

從購物比價或回覆訊息等日常操作出發，本課介紹代理如何讀取螢幕、找出需要操作的元件，再根據畫面變化決定下一步。假設只想比較兩種方案，應先釐清完成條件是列出價格與運費，讓代理知道何時該停下來交由使用者做最後的購買決定。

## [第10課｜代理安全](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter10/dive-into-safety.pdf)

能讀取網頁與操作工具的代理，可能同時接觸使用者指令和外部文件中的文字。這堂討論開放環境裡代理能否辨別不同來源，以及錯誤決策會帶來哪些後果。以整理郵件為例，信件內文是待閱讀的材料，是否能新增收件人或轉寄附件仍要依使用者授權判斷。

## [第11課｜用人類回饋改善模型行為](https://github.com/Lordog/dive-into-llms/blob/f84c04268794ef94f8949808bbc14ab8636763a0/documents/chapter11/RLHF.pdf)

本課以 PPO 為例，說明如何將人對回答的偏好轉成訓練訊號，再逐步調整模型的回覆傾向。假設評閱者偏愛詳細回答，模型有可能只是寫得更長。把事實正確性、回答長度與偏好分數放在一起看，可以判斷模型是否確實改善了原先想解決的問題。

查核於 2026-12-18 · [專案快照 f84c042](https://github.com/Lordog/dive-into-llms/tree/f84c04268794ef94f8949808bbc14ab8636763a0) · 依教材目錄與公開說明整理，未執行範例。
