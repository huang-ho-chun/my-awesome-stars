---
title: "AI Agent 原理與實作"
repository: bojieli/ai-agent-book
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 2531d2b58129fb6d625ddcb6f924e068b8fcd076
tested: false
lesson_count: 10
---

# AI Agent 原理與實作｜10 單元

[原始目錄](https://github.com/bojieli/ai-agent-book#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

這本書沿著模型、上下文和工具三條線介紹代理系統。以下每章直接開啟繁中版書稿，實驗另列在原始目錄。

## [第 01 章｜AI Agent 入門](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter1.zhtw.md)

請助理「列出上週新增的資料夾」時，模型懂得這句話，卻未必看得到電腦。本章用模型、上下文與工具三個部分，解釋代理怎麼從理解要求走到完成工作。讀完可分辨究竟是缺少日期範圍、沒有檔案讀取能力，還是系統沒把結果傳回來。

## [第 02 章｜上下文工程](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter2.zhtw.md)

對話愈長，重要規則愈可能淹沒在歷史訊息裡。本章介紹提示設計、技能載入、壓縮與快取，說明哪些資訊需要一直保留，哪些適合用到才取出。可以拿長篇訪談做例子，檢查摘要後是否還能找到原始時間碼、說話者與尚未確認的句子。

## [第 03 章｜使用者記憶與知識庫](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter3.zhtw.md)

助理記得你偏好繁體中文，和它查到上週的會議結論，背後需要不同的資料來源。本章從跨對話記憶談到文件檢索、結構化索引和知識圖譜。遇到回答過時的情況，可以分開檢查保存的偏好、文件版本及查詢時實際取回的片段。

## [第 04 章｜工具](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter4.zhtw.md)

同樣是處理行事曆，查詢空檔、建立活動和邀請同事涉及不同操作。本章依感知、執行與協作來認識工具，介紹如何透過 MCP 取得可用能力，以及什麼時候需要主動尋找其他工具。閱讀時可逐項對照輸入、回傳內容與操作後可見的改變。

## [第 05 章｜程式設計代理與通用代理](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter5.zhtw.md)

整理一百份欄位名稱不一的試算表時，助理可以先寫一個轉換工具，再反覆使用。本章從程式設計代理的工作方式出發，說明讀取環境、產生程式與核對執行結果如何互相配合。即使平常不寫程式，也能看懂為何示範成功後仍須拿例外資料驗證。

## [第 06 章｜互動與觀察範圍](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter6.zhtw.md)

語音助理說到一半被打斷，原本準備執行的操作該怎麼辦？這章沿著訊息抵達的時間與資料形式，介紹非同步事件、語音、電腦畫面和實體操作。可以比較文字對話與畫面操作有哪些不同回饋，以及畫面還沒更新就再次點擊會造成什麼結果。

## [第 07 章｜評估代理](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter7.zhtw.md)

換了模型以後，偶爾看到一份漂亮摘要，很難判斷平均品質是否真的提升。本章說明如何固定評估環境、設定指標及理解結果差距。拿逐字稿整理來說，可以同時記錄遺漏決議的次數、錯認講者的比例與人工校對時間，再比較兩種設定的表現。

## [第 08 章｜模型後訓練](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter8.zhtw.md)

本章把預訓練、監督式微調與強化學習放回同一條時間線，解釋示範資料和結果回饋各能提供哪些訊號。以正確選用工具為例，逐步示範可以交代參數該怎麼填，結果評分則能反映任務是否完成。兩者需要的資料品質和成本也各有差別。

## [第 09 章｜代理的持續改進](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter9.zhtw.md)

一次失敗留下的查詢字串、工具回應與最終答案，都能協助定位問題。本章介紹如何從執行紀錄提取可用回饋，分別更新知識、指令、程式或模型。若助理總是拿舊文件作答，可以先找出它選錯版本的環節，再準備同類問題檢查修正是否有效。

## [第 10 章｜多代理協作](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/chapter10.zhtw.md)

一份研究報告分給搜尋、整理與核對三個角色後，各自要知道多少背景？本章介紹協作框架、資訊共享與隔離，也討論多個成員互動後出現的群體行為。可觀察核對者是否看得到原始資料，以及多人意見一致時，是否其實都引用同一個錯誤來源。

附錄與前後文　[導讀](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/introduction.zhtw.md) · [參考答案](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/reference-answers.zhtw.md) · [後記](https://github.com/bojieli/ai-agent-book/blob/2531d2b58129fb6d625ddcb6f924e068b8fcd076/book-zhtw/afterword.zhtw.md)

查核於 2026-12-18 · [目錄版本](https://github.com/bojieli/ai-agent-book/tree/2531d2b58129fb6d625ddcb6f924e068b8fcd076) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
