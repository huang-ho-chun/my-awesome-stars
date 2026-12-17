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
resource_type: course
research_template: course
research_template_version: '2.0'
template_updated: '2026-12-17'
research_level: A
research_status: completed
last_reviewed: '2026-12-17'
reviewed_commit: 645f056ee3d15485211d1a0347d233931f35356b
tested: false
score: 89
priority: P2
confidence: 中
---

# AI Agents for Beginners｜AI 助理怎麼從找資料走到可信的結論？

> 「筆記存在這台電腦」能證明「拔掉網路仍然能搜尋」嗎？如果助理直接說可以，它可能找到了真的資料，卻拿來回答另一個問題。

微軟的 [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) 用 18 課介紹 AI 代理如何做事。這份講義把其中八課連成一個例子，說明助理如何拆解問題、找證據、交接工作，以及為什麼做過一次的錯誤，下一次可能還會重演。

## 一個例子看懂 AI 代理

假設你要從三款筆記工具裡，找出搭飛機時能搜尋舊筆記的那一款。有三段虛構的產品說明。

| 工具 | 文件寫了什麼 | 目前能下的結論 |
|---|---|---|
| 甲 | 筆記會儲存在本機 | **未知**。資料存在本機，搜尋仍可能經過伺服器 |
| 乙 | 離線時可以全文搜尋已建立索引的筆記 | **符合，但有條件**。起飛前需先建好索引 |
| 丙 | 搜尋請求需要連到雲端 | **不符合**。斷網後無法搜尋 |

讀到這裡，最有價值的下一步是**只回頭查甲的搜尋功能**。乙已經有答案，丙也有明確限制。代理之所以能代辦這項工作，關鍵就在它能依據剛拿到的結果，決定要不要再查、改查什麼、何時停下來。

## 從這個例子理解四個觀念

### 1. 規劃就是先說清楚，什麼結果才算完成

「找一款好用的筆記工具」很容易得到一張長長的功能表。改成「登機前已同步的筆記，在飛航模式下能否用關鍵字找到內文？」就有了明確的判準。支援離線編輯、標題搜尋、內文搜尋是三種不同能力，不能合併成一個勾。

[第 1 課 · 何時使用代理](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/01-intro-to-ai-agents/README.md) · [第 7 課 · 規劃](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/07-planning-design/README.md)

### 2. 工具呼叫、查到資料、證明結論是三件事

助理可能已經發出查詢，但網頁打不開。也可能成功讀到說明，裡面只談儲存位置。前者要換個入口，後者要換問題。兩者都不能直接判成「不支援」。

這也是代理式檢索（Agentic RAG）的用途。第一輪查甲的「離線功能」只找到本機儲存，第二輪便改查「搜尋索引」或「離線全文搜尋」。若還是沒有證據，就保留未知，列出需要實際操作才能回答的問題。

[第 4 課 · 工具使用](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/04-tool-use/README.md) · [第 5 課 · 代理式檢索](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/05-agentic-rag/README.md)

### 3. 分工時，最容易遺失的是限制條件

若第一位助理只交出「乙支援」，下一位很可能把它寫成「任何筆記都能離線搜尋」。交接時保留一小句「僅限已建立索引的筆記」，就能改變最後的選擇。

同一個方法也能用在影片摘要。先逐支留下來源、時間碼和原話，再由另一輪整理共同主題。涉及重要數字或含糊語意時，保留原始段落讓人回看。單一助理分兩輪做也適用。

[第 8 課 · 多代理協作](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/08-multi-agent/README.md) · [第 6 課 · 人機協作](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/06-building-trustworthy-agents/README.md)

### 4. 這次需要的資料，和下次值得記住的事不同

「我搭機時需要離線搜尋」是可以沿用的偏好。「甲可能也支援」是待查的猜測。若把兩者一起寫入長期筆記，下次助理就可能拿自己的舊猜測當成證據。這種錯誤會隨著摘要和轉述累積。

整理筆記時，把穩定需求、已查證事實、待確認問題分開。版本可能改變的功能再附上日期與來源。下次開新對話，只帶入相關內容，舊決定就比較不容易干擾新任務。

[第 12 課 · 上下文管理](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/12-context-engineering/README.md) · [第 13 課 · 記憶](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/13-agent-memory/README.md)

## 可以直接套用的交接筆記

| 欄位 | 這次留下什麼 |
|---|---|
| 要做的決定 | 在無網路環境搜尋舊筆記內文 |
| 已確認 | 乙符合，須預先完成索引。丙需要網路 |
| 還缺什麼 | 甲只確認本機儲存，待查全文搜尋 |
| 下一步 | 只查甲的搜尋文件。若仍無答案，再用一篇標題不含目標字、只有內文含目標字的測試筆記驗證 |

**只記一件事的話，保留會改變決定的那個條件。** 一份好的交接筆記，應該讓下一位知道哪些已經有答案、哪一步值得繼續做。

## 教材與延伸閱讀

[台灣繁中目錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/README.md) 提供公開講義與影片入口。想補生成式 AI 基礎，可參考 [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)。想理解 MCP、A2A 與 NLWeb 的關係，可延伸閱讀第 11 課。

其餘課程也涵蓋框架、設計模式、自我檢查、正式環境、瀏覽器操作、部署、本機執行和安全。讀這份講義不必安裝軟體。想動手建立服務時，再查[環境設定](https://github.com/microsoft/ai-agents-for-beginners/blob/main/00-course-setup/README.md)。部分範例使用 Python、Jupyter 與 Microsoft Foundry，雲端練習需要 Azure 訂閱，可能產生費用。

**教材參考價值 89／100 · P2**　案例能用在日常工作，偏開發與部署的章節則可留到有需要時再讀。本文的筆記工具比較與交接範例為延伸說明，未執行課程程式。

<details>
<summary>查看學習價值的七項配分</summary>

| 項目 | 得分 | 判斷依據 |
|---|---:|---|
| 符合學習需求 | 26／30 | 能改善日常交辦，部分專題偏向開發者 |
| 觀念與案例 | 18／20 | 有案例、分工情境及課後問題 |
| 能否用回日常工作 | 12／15 | 可用來改寫交接指令，需自行轉換情境 |
| 閱讀門檻 | 10／10 | 有繁中講義，可跳讀且免安裝 |
| 閱讀成本 | 10／10 | 講義內容公開，雲端實作另計 |
| 教材時效 | 9／10 | 官方有更新紀錄，翻譯與影片可能有時間差 |
| 相較其他教材的優勢 | 4／5 | 從工具使用一路涵蓋分工與記憶，單一產品操作另查文件 |

</details>

[查核版本](https://github.com/microsoft/ai-agents-for-beginners/tree/645f056ee3d15485211d1a0347d233931f35356b) · [課程更新紀錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)
