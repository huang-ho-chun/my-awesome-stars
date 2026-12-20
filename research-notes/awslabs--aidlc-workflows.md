---
title: "AI-DLC Workflows｜把需求、核准與交付紀錄連在一起"
repository: awslabs/aidlc-workflows
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 4bb4942fb34486ad2b4c9218f606e51db69eab44
tested: false
feature_count: 5
score: 71
priority: P3
confidence: 中
---

# AI-DLC Workflows｜把需求、核准與交付紀錄連在一起

**71 / 100 · P3**　[官方專案](https://github.com/awslabs/aidlc-workflows) · [分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 5 項功能索引</summary>

- [選擇工作流程](#選擇工作流程)
- [分工與核准](#分工與核准)
- [跨宿主設定](#跨宿主設定)
- [工作紀錄與證據](#工作紀錄與證據)
- [診斷與版本維護](#診斷與版本維護)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/awslabs/aidlc-workflows/blob/4bb4942fb34486ad2b4c9218f606e51db69eab44/README.md) · [版本快照](https://github.com/awslabs/aidlc-workflows/tree/4bb4942fb34486ad2b4c9218f606e51db69eab44) |
| 類型 | 軟體交付流程工具 |
| 平台 | Windows、macOS、Linux、WSL，支援多種代理 |
| 費用 | 模型及執行環境另計 |
| 中文 | 英文文件，繁中輸出依代理 |
| 離線 | 本機保留流程，推理依宿主 |
| 硬體 | 原生執行檔，手動複製版另需 Bun |
| 維護 | [查核版本 4bb4942](https://github.com/awslabs/aidlc-workflows/commit/4bb4942fb34486ad2b4c9218f606e51db69eab44) · [更新紀錄](https://github.com/awslabs/aidlc-workflows/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

一項需求跨越好幾輪討論，常常很難從最後成品看出哪個決定由誰確認，哪項驗收還沒完成。AI-DLC 把初始化、需求、交付和運作期間的紀錄接在一起，保留過程中的假設、核准和檢查結果，讓接手者能從上次停下來的地方繼續。

例如團隊準備改一份報告格式，可以先說清楚資料來源、不能改的欄位與驗收樣本，讓工具判斷適用流程。若只是改一個字，自行處理會更快。多人合作、需要留存證據或跨多個工作階段的任務，才容易看出流程的價值。

## 03. 功能詳細介紹

### 選擇工作流程

查核版 2.12.0 列有 11 種流程設定，涵蓋功能開發、修正、基礎設施與概念驗證等。先讀[流程對照](https://github.com/awslabs/aidlc-workflows/blob/4bb4942fb34486ad2b4c9218f606e51db69eab44/docs/guide/workflow-profiles.md)，比較 Classic 和 Express 需要的文件與核准步驟。

### 分工與核准

五個階段、33 個步驟和 14 個代理角色組成共用流程。角色包含十一位領域專家、兩位審查者與一位負責組合的角色。當需求仍有缺口時先回答待決事項，到核准點核對範圍再繼續。

### 跨宿主設定

同一套方法可配合 Claude Code、Kiro CLI、Kiro IDE、Codex CLI、Cursor、opencode 和 GitHub Copilot。不同工具開啟方式有差異，切換時先核對設定參數和呼叫名稱。

### 工作紀錄與證據

文件列有 145 種稽核事件、持久狀態、團隊知識與累積規則。適合檢查某項變更是根據哪個需求通過，以及修改後是否仍有對應測試。可以在中途另開對話確認狀態是否可接續。

### 診斷與版本維護

設定後用 aidlc doctor 檢查。Windows 安裝可能調整使用者 PATH，可依文件選擇略過。手動複製版升級應依新版設定程序保留既有回答與外掛選項，避免直接覆蓋。

## 04. 實際應用情境

1. 新增報表前確認欄位與樣本。
2. 修正問題時留下重現方式和驗收紀錄。
3. 跨組交接時回查最後核准的需求版本。

## 05. 安裝與使用方式

1. 從[發行頁](https://github.com/awslabs/aidlc-workflows/releases/latest)與[安裝文件](https://github.com/awslabs/aidlc-workflows/blob/4bb4942fb34486ad2b4c9218f606e51db69eab44/docs/guide/18-install-and-lifecycle.md)選平台，Windows 使用一般 PowerShell。
2. 在隔離的測試專案根目錄使用 `aidlc config --harness codex` 與 `aidlc doctor`。
3. 於 Codex CLI 用 `$aidlc` 描述一項小需求。確認選定流程、待決問題與核准紀錄都可追查。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 工作清單|短期個人任務|自行追蹤 |
| AI-DLC|需要多階段審核|配置和模型消耗較高 |
| 議題追蹤器|已有固定交付流程|需要人工串聯驗收 |

## 07. 綜合評價

**等跨人交接頻繁時再試。** 檢查點與追溯紀錄是主要價值。只在單一專案做少數修改時，一份簡單的驗收表就很夠用。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 19 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **71** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/awslabs/aidlc-workflows/blob/4bb4942fb34486ad2b4c9218f606e51db69eab44/README.md) · [版本 4bb4942](https://github.com/awslabs/aidlc-workflows/tree/4bb4942fb34486ad2b4c9218f606e51db69eab44) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
