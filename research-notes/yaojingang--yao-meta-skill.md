---
title: "Yao Meta Skill｜把重複流程整理成可測試和更新的技能"
repository: yaojingang/yao-meta-skill
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 49ce5f23269a1ca14009cc1baac0b3cc6d5787ea
tested: false
feature_count: 6
score: 82
priority: P2
confidence: 中
---

# Yao Meta Skill｜把重複流程整理成可測試和更新的技能

**82 / 100 · P2**　[官方專案](https://github.com/yaojingang/yao-meta-skill) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [釐清目的](#釐清目的)
- [產生技能包](#產生技能包)
- [觸發與輸出測試](#觸發與輸出測試)
- [Review Studio](#review-studio)
- [證據與發布](#證據與發布)
- [安裝來源診斷](#安裝來源診斷)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/yaojingang/yao-meta-skill/blob/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea/README.md) · [版本快照](https://github.com/yaojingang/yao-meta-skill/tree/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea) |
| 類型 | 技能建立、評估與維護 |
| 平台 | Codex 等支援 Agent Skills 的工具，另有 WorkBuddy 說明 |
| 費用 | 模型與外部評估依環境計費 |
| 中文 | 中英文文件，繁中輸出另指定 |
| 離線 | 本機檢查可獨立進行，外部證據需連線 |
| 硬體 | npx 安裝，部分診斷需 Python |
| 維護 | [查核版本 49ce5f2](https://github.com/yaojingang/yao-meta-skill/commit/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea) · [更新紀錄](https://github.com/yaojingang/yao-meta-skill/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

同一件工作反覆交給代理，想把散落在幾次對話裡的要求整理成一份可以安裝的技能，最難的是說清楚哪些情況要啟動、哪些要停止，以及怎麼知道下一版沒有改壞結果。Yao 能從筆記、訪談、提示詞與作業手冊起步，整理使用入口、產物規格和檢查案例。

以文章整理為例，可以把保留來源、逐項核對與避免推測列為必要條件，再給一份只有標題的資料，檢查它是否會誤補正文。後續調整時保留相同測試，才能比較新舊結果。

## 03. 功能詳細介紹

### 釐清目的

依既有材料推斷可接受的預設，遇到核心任務、結果形式或方向不同的問題才追問。文件描述最多兩輪，並記錄關鍵假設。可先核對這些假設是否把偶爾的特例誤寫成永久規則。

### 產生技能包

整理簡潔的 SKILL.md、選用參考資料、腳本和測試案例，新建技能另有 HTML 概覽。拆解長文件時可把偶爾才用的規格放到參考資料，入口只交代如何判斷任務與選用文件。

### 觸發與輸出測試

用應該啟動與不該啟動的請求檢查範圍；輸出測試可記錄斷言、執行時間與用量。盲測包將答案另存，方便兩人先看結果再揭曉版本。請保留失敗樣本，評分才能反映實際差異。

### Review Studio

HTML 審查頁彙整意圖、測試、執行環境、採用差異和人工註記。可依警告逐項檢視修正行動，查核哪些結論已有資料，以及哪些項目仍需實際使用者或外部工具確認。

### 證據與發布

證據清單分開記錄已接受和待補資料，並檢查多份報告之間是否相符。要重現作者基準結果時，先確認方法、必要檔案、失敗說明與命令是否齊全。規劃中的測試不應算成通過。

### 安裝來源診斷

install-status 可辨識不同技能資料夾中的重複啟用。localized-doc-sync-check 對照語言版本的章節，pr-review-report 則整理變更資訊和檢查狀態，適合在採用新版前閱讀。

## 04. 實際應用情境

1. 把一份文章整理手冊轉成技能，核對輸出欄位。
2. 用容易混淆的兩種任務測試是否選對技能。
3. 改善舊技能時，盲看兩份相同材料的結果，記錄漏項。

## 05. 安裝與使用方式

1. 先讀[快速安裝](https://github.com/yaojingang/yao-meta-skill/blob/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea/README.md)確認使用者層與專案層範圍。作者全域示例使用 `npx skills add yaojingang/yao-meta-skill -a codex -g`。
2. 重啟宿主後，以一份沒有私人資料的操作表要求建立技能與驗收案例。
3. 先看產物概覽和失敗樣本，再用原本沒有參與設計的資料做第二輪檢查。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 手寫規則|步驟固定|自行設計測試 |
| Yao|需反覆調整觸發與成果|維護文件較多 |
| 倉頡|從長教材提取方法|須先確認原文條件 |

## 07. 綜合評價

**已有反覆使用的工作流程時值得測。** 可先拿現成規則建立反例，觀察它能否發現漏項。偶爾才用的一句指令，直接保留在筆記中更輕便。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **82** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/yaojingang/yao-meta-skill/blob/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea/README.md) · [版本 49ce5f2](https://github.com/yaojingang/yao-meta-skill/tree/49ce5f23269a1ca14009cc1baac0b3cc6d5787ea) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
