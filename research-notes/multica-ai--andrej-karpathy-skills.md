---
title: "Karpathy Guidelines｜給程式助理的四條工作原則"
repository: multica-ai/andrej-karpathy-skills
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 2c606141936f1eeef17fa3043a72095b4765b9c2
tested: false
feature_count: 5
score: 85
priority: P2
confidence: 中
---

# Karpathy Guidelines｜給程式助理的四條工作原則

**85 / 100 · P2**　[官方專案](https://github.com/multica-ai/andrej-karpathy-skills) · [分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 5 項功能索引</summary>

- [先列假設](#先列假設)
- [維持簡單](#維持簡單)
- [限制改動範圍](#限制改動範圍)
- [以可驗證結果收尾](#以可驗證結果收尾)
- [作用範圍與例外](#作用範圍與例外)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md) · [版本快照](https://github.com/multica-ai/andrej-karpathy-skills/tree/2c606141936f1eeef17fa3043a72095b4765b9c2) |
| 類型 | 工作指引 |
| 平台 | Claude Code、Cursor 等讀取專案規則的工具 |
| 費用 | 文字可直接閱讀，模型依環境計費 |
| 中文 | 英文原文，可指定繁中說明 |
| 離線 | 規則可離線讀，推論依宿主 |
| 硬體 | 無額外運算需求 |
| 維護 | [查核版本 2c60614](https://github.com/multica-ai/andrej-karpathy-skills/commit/2c606141936f1eeef17fa3043a72095b4765b9c2) · [更新紀錄](https://github.com/multica-ai/andrej-karpathy-skills/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

請助理修正日期格式，回來卻看到整頁重新排版，原本幾分鐘能驗完的工作突然需要檢視整份差異。這份規則從這類常見情況切入，讓助理先釐清目標，選擇簡單的做法，限制改動範圍，最後用可以重現的方式交代成果。

即使只使用現成軟體，也能把這四條寫成委派工作時的要求。例如請助理整理一批講義，先說明如何辨識重複項、保留原檔、列出預計新增的連結與可接受的遺漏數。任務愈簡單，愈適合只採用其中一條，避免每件小事都變成長篇規劃。

## 03. 功能詳細介紹

### 先列假設

同一個「整理」可能代表改名稱、分類或濃縮。遇到會影響成果的歧義，要求助理列出可行解釋與選擇依據，必要時先確認。可用一份同名不同版本的文件測試它會不會直接捨棄舊版。

### 維持簡單

只需要把一份表格改成 Markdown 時，先看是否有現成匯出方式。指引提醒助理避免為假想需求增加選單、設定或共用層。檢查交付時，可以逐一追問每個新增步驟究竟回應了哪項要求。

### 限制改動範圍

要求每一處修改都能對應到原始需求，沿用既有格式，只清理本次變更造成的多餘內容。若助理順便發現其他錯字，讓它另列清單，方便自行決定是否另開一批處理。

### 以可驗證結果收尾

把「改善」改寫成可判斷成功的條件。例如修好一個失效的目錄連結，就先保留原本找不到檔案的例子，再確認新路徑可讀、旁邊連結沒有變動。多步工作可將每一步的檢查方式一起列出。

### 作用範圍與例外

可選單一專案的 CLAUDE.md、跨專案外掛或 Cursor 專案規則。團隊已有固定測試方式時，將專案特例放在共通原則附近。簡單拼字修正可直接指明只回報差異，降低問答成本。

## 04. 實際應用情境

1. 整理筆記時，先請助理列出哪些段落會移動，再核對前後數量。
2. 調整報表時，要求只改顯示格式，比對原始數值。
3. 遇到錯誤時，提供一份可重現樣本，讓助理交代如何確認已修復。

## 05. 安裝與使用方式

1. 先讀[四項原則](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md)，選一個小任務做對照。
2. Claude Code 可把選定段落合併至測試專案的 [CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/CLAUDE.md)，已有規則時避免覆寫。Cursor 另見 [CURSOR.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/CURSOR.md)。
3. 開新對話，提供同樣需求，比對改動檔案數、確認次數和驗收結果，再考慮擴大範圍。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 單次交代|任務偶發|每次重述 |
| 專案規則|同一批資料持續維護|需處理既有規則衝突 |
| 全域外掛|多個工作區都有相同問題|小任務可能多出確認成本 |

## 07. 綜合評價

**值得先在一個資料夾試用。** 看重的是能不能減少無關改動、保留驗證依據。若現有助理已經穩定遵守這些原則，直接保留既有設定即可。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 10 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 3 | 5 |
| **合計** | **85** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md) · [版本 2c60614](https://github.com/multica-ai/andrej-karpathy-skills/tree/2c606141936f1eeef17fa3043a72095b4765b9c2) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
