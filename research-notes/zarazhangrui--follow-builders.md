---
title: "Follow Builders｜把公開貼文、播客和官方文章整理成定期摘要"
repository: zarazhangrui/follow-builders
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: bba9a041630e79ea3bb462a91ce9d721b2b92d48
tested: false
feature_count: 6
score: 85
priority: P2
confidence: 中
---

# Follow Builders｜把公開貼文、播客和官方文章整理成定期摘要

**85 / 100 · P2**　[官方專案](https://github.com/zarazhangrui/follow-builders) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [播客摘要](#播客摘要)
- [追蹤公開貼文](#追蹤公開貼文)
- [官方部落格](#官方部落格)
- [語言與篇幅](#語言與篇幅)
- [傳送與頻率](#傳送與頻率)
- [偏好與閱讀紀錄](#偏好與閱讀紀錄)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/zarazhangrui/follow-builders/blob/bba9a041630e79ea3bb462a91ce9d721b2b92d48/README.md) · [版本快照](https://github.com/zarazhangrui/follow-builders/tree/bba9a041630e79ea3bb462a91ce9d721b2b92d48) |
| 類型 | 訂閱摘要技能 |
| 平台 | OpenClaw、Claude Code 等，手動安裝需 npm |
| 費用 | 中央來源免自備擷取金鑰，模型與傳送另計 |
| 中文 | 英文、中文或雙語，繁中可另要求 |
| 離線 | 新內容需網路 |
| 硬體 | 未列 RAM 下限，需代理環境 |
| 維護 | [查核版本 bba9a04](https://github.com/zarazhangrui/follow-builders/commit/bba9a041630e79ea3bb462a91ce9d721b2b92d48) · [更新紀錄](https://github.com/zarazhangrui/follow-builders/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

想追蹤人工智慧產品的變化，常常得先看官方更新，再找作者在社群裡補充的限制，最後才聽到訪談裡的設計理由。Follow Builders 把這些來源放到同一份摘要裡，讓讀者先看到哪些話題值得打開原文，再決定要不要花時間聽完整集。

它的來源由中央服務維護，查核版列出六個播客、二十六個 X 帳號和兩個官方部落格。這種安排省去逐站設定的工作，同時也代表內容選擇受到中央清單影響。想追特定台灣創作者時，仍需另外保存自己的訂閱來源。

## 03. 功能詳細介紹

### 播客摘要

中央服務收集 YouTube 逐字內容，讓代理依偏好整理新集數。可以要求保留來賓姓名、實際展示和仍待確認的預測，從摘要選出值得完整收聽的片段。畫面細節仍要開原影片核對。

### 追蹤公開貼文

從清單中的研究者、工程師和產品負責人找出新貼文，附上原始連結。適合把產品發布時作者的自述和後續實際採用情況分開，引用前要確認貼文日期與上下文。

### 官方部落格

查核版列出 Anthropic Engineering 與 Claude Blog。中央資料提供文章內容，讀者可以要求摘要同時保留適用對象、設定條件與原文連結。若社群說法和文章不同，先確認是否在談不同版本。

### 語言與篇幅

可要求中英雙語，或只用中文並保留英文產品名稱。透過對話調整長短與語氣，也可在 prompts 目錄分別調整不同來源的摘要指引。技術訪談和一行短貼文不必採用相同格式。

### 傳送與頻率

支援每日或每週摘要，可選對話、電子郵件或 Telegram 等途徑。首次設定完成就會產生摘要。若只想看格式，先讀靜態範例，避開持續傳送或外部帳戶設定。

### 偏好與閱讀紀錄

可在對話查詢和更改目前設定。依文件，閱讀紀錄和偏好留在本機，傳送服務的設定另存。中央清單會自行變更，做長期比較時要同時留下當期來源，免得把換名單誤判為話題消失。

## 04. 實際應用情境

1. 用兩則官方文章查找本週產品變更和適用條件。
2. 對同一集訪談比較短版與雙語版是否保留專有名詞。
3. 從一週摘要選三則貼文回查作者和日期，再收進研究筆記。

## 05. 安裝與使用方式

1. 先看[摘要範例](https://github.com/zarazhangrui/follow-builders/blob/bba9a041630e79ea3bb462a91ce9d721b2b92d48/examples/sample-digest.md)，檢查連結和內容比例。
2. 要正式使用，再依說明把專案放到宿主的技能目錄，在 scripts 資料夾執行 `npm install`，確認可讀中央來源。
3. 有定期傳送需求時才使用 `/follow-builders` 選語言、時段與目的地。先選對話內查看，確認原文可開啟。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 直接訂閱|來源少且固定|自行整理 |
| Follow Builders|希望混讀訪談與社群|依賴中央名單 |
| 主題搜尋|需要追特定事件|每次設計搜尋條件 |

## 07. 綜合評價

**先對照一份範例與自己的訂閱。** 若來源正好重疊，值得測試每週能少花多少篩選時間。若主要閱讀在地媒體，維持自選清單會更合適。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **85** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/zarazhangrui/follow-builders/blob/bba9a041630e79ea3bb462a91ce9d721b2b92d48/README.md) · [版本 bba9a04](https://github.com/zarazhangrui/follow-builders/tree/bba9a041630e79ea3bb462a91ce9d721b2b92d48) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
