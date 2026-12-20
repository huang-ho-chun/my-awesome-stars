---
title: "Codex Keysmith｜先預覽再套用本機工作指令"
repository: Jia-Ethan/codex-keysmith
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 5ca8ebe751fd74123547f37296c485839bd5ca0d
tested: false
feature_count: 5
score: 71
priority: P3
confidence: 中
---

# Codex Keysmith｜先預覽再套用本機工作指令

**71 / 100 · P3**　[官方專案](https://github.com/Jia-Ethan/codex-keysmith) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 5 項功能索引</summary>

- [版本與狀態查詢](#版本與狀態查詢)
- [部署預覽](#部署預覽)
- [確認與新對話](#確認與新對話)
- [復原與卸載](#復原與卸載)
- [再次啟用](#再次啟用)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/Jia-Ethan/codex-keysmith/blob/5ca8ebe751fd74123547f37296c485839bd5ca0d/README.md) · [版本快照](https://github.com/Jia-Ethan/codex-keysmith/tree/5ca8ebe751fd74123547f37296c485839bd5ca0d) |
| 類型 | 本機指令安裝器 |
| 平台 | 主要支援 macOS、Linux。Windows 新部署仍在測試 |
| 費用 | 腳本可下載，Codex 費用另計 |
| 中文 | 提供簡中提示，繁中未確認 |
| 離線 | 已備腳本後仍須確認指令來源是否可用 |
| 硬體 | Python 3.10 以上、已安裝 Codex |
| 維護 | [查核版本 5ca8ebe](https://github.com/Jia-Ethan/codex-keysmith/commit/5ca8ebe751fd74123547f37296c485839bd5ca0d) · [更新紀錄](https://github.com/Jia-Ethan/codex-keysmith/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

在不同專案重複交代相同工作方式時，可能會想讓新開的 Codex 對話都有一致的起點。Keysmith 把這件事拆成查看狀態、預覽目標、確認寫入和事後還原。它處理本機 Codex 的指令設定，套用後要開新對話觀察效果。

最適合拿來檢查的情況，是一台電腦上已經有自己的工作規則，現在又想採用作者提供的指令稿。先看工具會讀哪一份稿、寫往哪個設定目錄，以及拆除時會留下什麼。如果需求只限單一專案，直接在專案內保留工作說明通常比較清楚。

## 03. 功能詳細介紹

### 版本與狀態查詢

先用 `--version` 確認執行的腳本，再用 `--status` 了解目標設定現況。不同版本的單檔腳本和原始專案使用不同檔名，記錄版本及目標位置有助於之後重現預覽結果。

### 部署預覽

`--codex-dir` 指向要檢查的設定目錄，搭配 `--dry-run` 查看計畫。尤其有多份設定時，要核對指令來源、預定寫入位置與原有自訂內容，目標錯誤就停在預覽。

### 確認與新對話

預設只查看計畫，明確同意後才使用 `--yes`。新設定會影響該設定環境之後開啟的對話。可用同一段測試要求在新舊對話比較，避免把舊任務保留的背景誤當作設定結果。

### 復原與卸載

文件區分 `--restore-hooks` 與 `--uninstall`。只要回復掛鉤和要移除整份指令是兩個不同目的。先看卸載計畫，再核對原本的自訂項是否能保留，處理後重新讀取狀態。

### 再次啟用

自 v0.3.9 起可用 `--reactivate` 先看重新啟用計畫。適合暫停後希望找回原本設定的情況。先確認版本、目錄和預期恢復的內容，再決定是否執行，勿在錯誤的設定檔重複安裝。

## 04. 實際應用情境

1. 換機前記錄原指令來源和版本，對照新機預覽。
2. 要試一份指令稿時，先查看將影響哪些工作區。
3. 準備改回舊流程時，分開核對掛鉤與指令稿是否仍在。

## 05. 安裝與使用方式

1. 從[穩定發行頁](https://github.com/Jia-Ethan/codex-keysmith/releases/latest)取得同版腳本與 SHA256SUMS，Windows 可用 Get-FileHash 比對。README 舉例為 v0.6.0，另有未簽署桌面版。
2. 在測試目錄用 `python codex-instruct-v0.6.0.py --codex-dir .\test-config --dry-run --lang zh-CN`，依實際版本與既有測試設定路徑調整。
3. 對照[操作手冊](https://github.com/Jia-Ethan/codex-keysmith/blob/5ca8ebe751fd74123547f37296c485839bd5ca0d/docs/reference.md)確認狀態與預覽一致，本次建議停在這一步。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 單次提示|偶爾使用|每次重述 |
| 專案指令檔|規則僅限單一專案|分散維護 |
| Keysmith|需要統一部署與撤回|要核對設定範圍 |

## 07. 綜合評價

**Windows 使用者先看預覽即可。** 文件清楚列有回復途徑，但新部署仍在測試。沒有跨專案需求時，維持現有設定最省時間。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 21 | 30 |
| 功能實用 | 14 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 6 | 10 |
| 相對優勢 | 3 | 5 |
| **合計** | **71** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/Jia-Ethan/codex-keysmith/blob/5ca8ebe751fd74123547f37296c485839bd5ca0d/README.md) · [版本 5ca8ebe](https://github.com/Jia-Ethan/codex-keysmith/tree/5ca8ebe751fd74123547f37296c485839bd5ca0d) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
