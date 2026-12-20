---
title: "Headroom"
repository: headroomlabs-ai/headroom
category: AI Agent & 大模型
tags: [上下文壓縮, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: a24b62cb12cd0d7bc22460f0b660a4ae718f3ca0
tested: false
confidence: 中
feature_count: 10
score: 85
priority: P2
---

# Headroom｜縮短送進模型的工具輸出，必要時找回原文

**85 / 100 · P2 · ★★★★**　[官方專案](https://github.com/headroomlabs-ai/headroom) · [分類導覽](../dashboard/ai.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [應用內壓縮](#應用內壓縮)
- [本機代理服務](#本機代理服務)
- [包裝既有助理](#包裝既有助理)
- [按材料選方法](#按材料選方法)
- [暫存與回查](#暫存與回查)
- [MCP 按需使用](#mcp-按需使用)
- [跨助理記憶](#跨助理記憶)
- [整理失敗經驗](#整理失敗經驗)
- [調整回覆長度](#調整回覆長度)
- [效能與紀錄](#效能與紀錄)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/headroomlabs-ai/headroom/blob/a24b62cb12cd0d7bc22460f0b660a4ae718f3ca0/README.md) · [發行頁](https://github.com/headroomlabs-ai/headroom/releases) |
| 類型 | 上下文壓縮 |
| 平台 | Python 3.11 以上，另有 Docker 與 TypeScript 函式庫。Windows 需依代理確認接法 |
| 費用 | 本機壓縮可直接使用，模型服務與額外推論費用另計 |
| 中文 | 繁中長文壓縮的精確度需另做對照 |
| 離線 | 基本函式庫可本機處理，代理呼叫模型仍依實際供應端 |
| 硬體 | 機器學習與記憶延伸套件可引入 PyTorch，向量後端可能需要 C++ 工具鏈 |
| 維護 | 查核版本提交於 2026-12-19，可查[變更紀錄](https://github.com/headroomlabs-ai/headroom/commits/a24b62cb12cd0d7bc22460f0b660a4ae718f3ca0/) |

## 02. 專案介紹

一個測試任務可能把同一段環境資訊、數百筆成功紀錄和幾條關鍵錯誤一併交給助理。Headroom 可以在資料送往模型之前，依內容類型選擇縮減方式，並在本機暫存原始結果，讓後續提問還能找回缺少的細節。

要衡量它能不能幫到自己，最有用的是準備一份已知有例外的長輸出，先記下異常筆數和發生時間。開啟壓縮後重問同一個問題，再要求找回原始紀錄。有些工作只看摘要就能完成，但查錯與引用原文需要確認取回的內容是否一字不差。

## 03. 功能詳細介紹

### 應用內壓縮

Python 或 TypeScript 的 `compress` 可直接處理訊息清單。自己能控制送出哪些材料時，可先用一份重複的測試資料做前後比較，不必先改動所有助理的連線設定。

### 本機代理服務

`headroom proxy --port 8787` 提供轉送入口。依用戶端文件設定端點，再用 `headroom doctor` 確認實際走過代理。服務有啟動，仍可能有部分工具繼續直連模型。

### 包裝既有助理

`headroom wrap claude` 或 `headroom wrap codex` 可搭配既有代理使用，`headroom unwrap` 加工具名可撤回包裝。各宿主登入方式不同，先檢查[相容資訊](https://docs.headroomlabs.ai/docs/proxy)。

### 按材料選方法

ContentRouter 會區分 JSON、程式片段與一般文字，分別使用 SmartCrusher、CodeCompressor 和 Kompress 等處理方式。另有 CacheAligner 標記容易變動的內容，文字模型需另裝對應套件。

### 暫存與回查

CCR 在設定的有效期間保存原件。若代理回答只提到最後一筆失敗，就要求它找回先前省略的行。快取到期後仍要能回到自己的原檔，重要紀錄請獨立保存。

### MCP 按需使用

透過 `headroom_compress`、`headroom_retrieve` 和 `headroom_stats` 可分開操作壓縮、取回與統計。先用這條路測試一小份資料，比改變所有請求更容易釐清效果。

### 跨助理記憶

可讓不同助理使用同一份記憶庫，並自動去除重複項目。需留意 memory 延伸套件的相依環境。可用同名不同版本的兩份規格，測試新版條件有沒有蓋掉仍有效的舊版例外。

### 整理失敗經驗

`headroom learn` 能從失敗工作找出修正規則，預設寫入 CLAUDE.local.md，也能指定其他規範檔。依[操作說明](https://docs.headroomlabs.ai/docs/failure-learning)檢查建議，避免把單一專案的特殊情況擴大成共用要求。

### 調整回覆長度

輸出調整預設關閉，可用 `HEADROOM_OUTPUT_SHAPER=1` 啟用。`headroom learn --verbosity` 可先預覽，`--apply` 才會套用。需要完整逐項列舉的任務，要額外核對是否漏項。

### 效能與紀錄

`headroom perf`、`headroom dashboard` 與 `headroom output-savings` 可分別查效能、運行狀況和回覆端節省量。匿名統計預設開啟，若不需要可依文件設定 `HEADROOM_BEACON=off`。

## 04. 實際應用情境

1. 日誌中埋入一條罕見錯誤，請代理復述原文和前後時間。
2. 準備相似的兩筆 JSON，只有一個金額不同，檢查差異是否仍能取回。
3. 把同一份完整課表交給助理，分別開關回覆長度調整，比對項目總數。

## 05. 安裝與使用方式

1. 官方示例用 `uv tool install --python 3.13 "headroom-ai[all]"`。這個組合含 CLI 與代理服務，機器學習、記憶和部分框架要另選。
2. 先查 `headroom --version`，再選一個測試用助理使用 wrap。代理啟動後用 doctor 和 dashboard 確認有請求經過。
3. 把正確筆數、取回原件的結果和總耗時一起記下。測試結束依原工具名稱執行 unwrap，確認連線回到原有設定。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [Context Mode](mksglu--context-mode.md)|長檔案先索引再搜尋|查詢字詞和索引內容需要核對 |
| 先用文字篩選工具|已知要看哪幾行|省下額外代理服務，但臨時改問題要重跑 |

## 07. 綜合評價

**適合有大量重複輸出的工作。** 先以一份日誌驗收壓縮與回查兩條路。若主要是短問答或宿主已能處理，新增一層連線和快取的維護負擔可能大於收益。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **85** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/headroomlabs-ai/headroom/blob/a24b62cb12cd0d7bc22460f0b660a4ae718f3ca0/README.md) · [專案快照 a24b62c](https://github.com/headroomlabs-ai/headroom/tree/a24b62cb12cd0d7bc22460f0b660a4ae718f3ca0) · [回收藏首頁](../README.md)
