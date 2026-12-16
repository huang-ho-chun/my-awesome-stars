---
title: AI Agents for Beginners
repository_id: 895508656
repository: microsoft/ai-agents-for-beginners
category: 學習資源與教程
tags:
- 入門課程
- 繁中教材
- 多代理協作
license: MIT
research_template_version: '1.0'
research_level: A
research_status: completed
last_reviewed: '2026-12-16'
reviewed_commit: 645f056ee3d15485211d1a0347d233931f35356b
tested: false
score: 89
priority: P2
confidence: 中
---

# AI Agents for Beginners｜用三堂課改善交給 Codex 的任務

**89 / 100　·　P2　·　★★★★☆**　 [官方專案](https://github.com/microsoft/ai-agents-for-beginners) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **免安裝**　｜　維護成本 **低**　｜　文件查核可信度 **中**　｜　未實測

> 想讓 AI 少漏資料、少做重工，先看第 4、8、12 課。讀繁中講義就能練習，暫時用不到 Azure 或 Python。

| 你目前遇到的問題 | 先讀哪一課 | 看完試著做一件事 |
|---|---|---|
| 指示「查一下」卻得到沒有根據的答案 | [04 工具使用](https://github.com/microsoft/ai-agents-for-beginners/blob/main/04-tool-use/README.md) | 指定要查的資料、證據格式和查不到時的處理方式 |
| 多個助理交出重複的結果 | [08 多 Agent](https://github.com/microsoft/ai-agents-for-beginners/blob/main/08-multi-agent/README.md) | 一人負責一個對象，交由同一人比較 |
| 對話很長，後面開始忘記限制 | [12 上下文管理](https://github.com/microsoft/ai-agents-for-beginners/blob/main/12-context-engineering/README.md) | 把下次接手需要的資訊整理成一段交接說明 |

<details>
<summary>展開文章目錄</summary>

- [01 專案概覽](#01-專案概覽)
- [02 為什麼值得讀](#02-為什麼值得讀)
- [03 除了前三堂，還能查什麼](#03-除了前三堂還能查什麼)
- [04 一個可以直接練習的情境](#04-一個可以直接練習的情境)
- [05 建議閱讀流程](#05-建議閱讀流程)
- [06 需要安裝或付費嗎](#06-需要安裝或付費嗎)
- [07 教材是否還有更新](#07-教材是否還有更新)
- [08 授權與注意事項](#08-授權與注意事項)
- [09 何時換一門課](#09-何時換一門課)
- [10 怎麼把它用在筆記整理](#10-怎麼把它用在筆記整理)
- [11 搭配 Codex 的方式](#11-搭配-codex-的方式)
- [12 研究結論](#12-研究結論)

</details>

## 01. 專案概覽

微軟把 AI Agent 入門課程分成 18 課。每個主題有獨立講義，許多課程附短片與實作範例。只想改善日常操作，就把目錄當作問題索引。看完一課，回到原本的工具修改一段指令，會比一次看完所有影片更容易判斷有沒有用。

## 02. 為什麼值得讀

當助理交出一張漏項的比較表，原因可能是沒有拿到文件、分工重疊，或把上一輪過時的資料沿用下來。教材把這些問題分成不同課題。先找出哪一步出了錯，才能決定該補資料、改分工，還是縮短任務。

## 03. 除了前三堂，還能查什麼

- 第 5、6 課適合處理「明明給了資料，回答卻找不到出處」。先看如何找回相關段落，再看怎樣檢查回答。
- 第 7、9 課討論規劃與反省。可拿來設計中途檢查點，讓錯誤別一路傳到最後。
- 第 11、13 課分別介紹 MCP、A2A、NLWeb 等協定及記憶。工具能存取哪些資料、哪些資訊值得留下，可以分開考慮。
- 真的想建立服務時，再讀框架、正式部署、瀏覽器操作、本機執行與安全等課題。

## 04. 一個可以直接練習的情境

假設要從三篇工具介紹選出一個離線筆記工具。先各自摘錄「哪一步可離線」的句子，再把查不到的項目標成未知。若一篇只說資料保存在本機，另一篇明說可斷網搜尋，兩者就不能放在同一格打勾。這比背熟協定名稱更能改善選工具的結果。

## 05. 建議閱讀流程

打開[台灣繁中目錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/README.md)，只選一個當前問題。先看講義的案例和結論，卡住再補影片。把學到的原則寫成一句可檢查的要求，例如「每筆結論都要能回到原文件」。技術名詞或課次對不上時，以英文目錄比對。

## 06. 需要安裝或付費嗎

瀏覽 GitHub 講義可直接使用 Windows 瀏覽器，不必安裝框架、準備顯示卡或申請雲端帳號。若要跟著操作，先讀第 00 課。主要 Python 練習涉及 Jupyter、Microsoft Agent Framework 與 Microsoft Foundry，雲端範例需要 Azure 訂閱，可能產生用量費。有些課也提供 .NET 範例。只看講義即可完成本文的練習。

## 07. 教材是否還有更新

官方變更紀錄在 2026-12-07 補充個人帳號登入 Azure 的說明，也調整第 2、11 課範例。舊影片的操作畫面若與現況不同，優先核對現行課程設定頁。繁中翻譯與英文修訂可能有時間差。

## 08. 授權與注意事項

倉庫附 MIT 授權。外連影片與雲端服務各有自己的使用條件。練習時可用公開說明文件，無需提供帳戶資訊或私人筆記。教材示範的框架用語也不代表其他助理具備完全相同的功能。

## 09. 何時換一門課

如果連提示詞、模型與文字生成的差異都還不清楚，先看微軟的 [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)。如果已經會用聊天工具，只想改善分工、引用與記憶，就從本課挑一章。只想知道某個產品的按鈕在哪裡，查該產品的操作文件更快。

## 10. 怎麼把它用在筆記整理

整理一批教學影片時，先讓每篇摘要保留來源和時間點，再由另一輪彙整共同主題。把「前一輪做過什麼、還缺什麼」寫進交接說明。數週後重開工作時，只需帶入目前要比較的摘要，以及最初訂好的判準。

## 11. 搭配 Codex 的方式

可以把下列要求交給 Codex，無須安裝課程範例。

> 請只根據我提供的三份文件，各找一段能證明離線能力的說明。逐項標明文件與段落，找不到就填未知。最後列出要親自測試才能回答的問題。

這是由教材延伸的任務設計，未驗證特定 Codex 外掛或自動串接。

## 12. 研究結論

**值得先讀一課。** 繁中入口、可自由選課和無須安裝是主要優點。扣分來自實作偏向微軟雲端環境，部分內容和一般工具使用者距離較遠。建議用同三份文件，比較修改要求前後的結果。若第二輪能逐項追到來源，且不把未知寫成支援，就把這段要求存成常用範本。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 10 | 10 |
| 使用成本 | 10 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **89** | **100** |

分數按本篇使用情境與公開文件估計，未做效能測試。

</details>

## 參考資料

[官方課程目錄](https://github.com/microsoft/ai-agents-for-beginners) · [課前設定](https://github.com/microsoft/ai-agents-for-beginners/blob/main/00-course-setup/README.md) · [更新紀錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md) · [MIT 授權](https://github.com/microsoft/ai-agents-for-beginners/blob/main/LICENSE)

查核於 2026-12-16 · [專案快照 645f056](https://github.com/microsoft/ai-agents-for-beginners/tree/645f056ee3d15485211d1a0347d233931f35356b) · [返回分類清單](../README.md)
