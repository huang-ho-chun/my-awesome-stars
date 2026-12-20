---
title: "Ruflo"
repository: ruvnet/ruflo
category: AI Agent & 大模型
tags: [多代理協作, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 9c032d260830b225d9c75e995d664b1a8cdfe625
tested: false
confidence: 中
feature_count: 10
score: 75
priority: P3
---

# Ruflo｜把可分工的任務交給多個代理並追蹤交付

**75 / 100 · P3 · ★★★**　[官方專案](https://github.com/ruvnet/ruflo) · [分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [建立專案工作環境](#建立專案工作環境)
- [代理團隊與分工](#代理團隊與分工)
- [主控台追蹤](#主控台追蹤)
- [回放與比較](#回放與比較)
- [操作權限](#操作權限)
- [記憶與學習](#記憶與學習)
- [模型分派與背景工作](#模型分派與背景工作)
- [手機查看](#手機查看)
- [跨團隊交換](#跨團隊交換)
- [外掛與其他用戶端](#外掛與其他用戶端)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/README.md) · [發行頁](https://github.com/ruvnet/ruflo/releases) |
| 類型 | 多代理協作 |
| 平台 | Node.js 與 npx，Windows 可用 PowerShell，另有 Claude Code 外掛與 MCP |
| 費用 | 不同模型與雲端服務各有費用，多個代理同時工作會增加用量 |
| 中文 | 中文任務依模型，主控台繁中介面未確認 |
| 離線 | 支援 Ollama 等供應端，整套離線工作方式待確認 |
| 硬體 | 執行代理數量與模型決定負載，手機連線另需網路 |
| 維護 | 查核版本提交於 2026-12-14，可查[變更紀錄](https://github.com/ruvnet/ruflo/commits/9c032d260830b225d9c75e995d664b1a8cdfe625/) |

## 02. 專案介紹

把一批教學材料整理成筆記時，可以請一位助理核對目錄，另一位逐篇寫介紹，最後再由第三位回查連結。Ruflo 把這種分工放進專案，讓使用者看到各代理的進度、輸出、失敗紀錄和費用，並能讓後續工作參考過去的經驗。

適合有多個相對獨立的任務、每份交付都能清楚驗收的情境。如果所有人都要同時修改同一份檔案，整理衝突可能比自己分批做更費時。試用前先選兩組不重疊的材料，清楚指定誰寫、誰檢查、何時停下，以及哪些行動需要先確認。

## 03. 功能詳細介紹

### 建立專案工作環境

`npx ruflo@latest init` 會加入代理、掛鉤、記憶與 MCP 設定。既有專案可先取一份副本，對照初始化前後有哪些檔案增加，確定宿主會讀到正確的那一份。

### 代理團隊與分工

[團隊外掛](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/plugins/ruflo-swarm/README.md)提供階層、網狀和自適應等協調方式。第一次先用一位負責統整、兩位分別檢查不同材料，並要求交付各自的來源和未完成項目。

### 主控台追蹤

Claude Code 中可透過 `/ruflo` 開啟 Mission Control，查看工作流程、代理、使用模型、文字用量與成本。遇到進度停住時，先確認卡在等人批准，還是某個代理已經出錯。

### 回放與比較

主控台可搜尋日誌和結果、回放一次工作並比較兩次結果。適合追查「第一次少了一份，第二次卻重複了」的情形。顯示方式也能用 [Theme Studio](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/plugins/ruflo-console/README.md)調整。

### 操作權限

預設為讀取與詢問，另有寫入、管理和完整控制層級。可在 Settings 的 Claude control 中調整。使用 Take back control 後，請再驗證助理不能繼續替你操作主控台。

### 記憶與學習

[記憶外掛](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/plugins/ruflo-rag-memory/README.md)提供向量檢索，[學習模組](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/plugins/ruflo-intelligence/README.md)能累積工作軌跡。可用先前訂下的命名規則測試第二輪是否能找回，同時檢查過期的要求會不會誤用。

### 模型分派與背景工作

可在多個模型供應端之間安排任務，並有自動觸發的背景工作，例如檢查測試缺口。初期固定使用一個模型並查看日誌，待成本與成果都穩定後再調整分派。

### 手機查看

選用的 phone-host 可以透過區域網路或 Tailscale 與 RuFlo 或 Orca 配對。預設唯讀適合確認進度，完整操作另需明確啟用。只在桌上使用時不用準備這個元件。

### 跨團隊交換

Federation 可以讓不同電腦或團隊交換委派與成果。文件另列伺服器連線、加入與狀態查詢。若所有工作都在同一個專案目錄，先用一般團隊分工即可。

### 外掛與其他用戶端

除了核心套件，主控台、擴充模組和團隊功能可按需要選用。其他 MCP 用戶端可依官方文件指定 `npx -y ruflo@latest mcp start`。不同用戶端能看到的命令與畫面不完全一致。

## 04. 實際應用情境

1. 兩組教材各自建表，最後由另一位代理核對總數和重複連結。
2. 一人重現錯誤，一人整理操作步驟，用同一組樣本核對兩份報告是否吻合。
3. 把今天的命名約定交給下一輪任務，檢查沿用的規則是否附有依據。

## 05. 安裝與使用方式

1. Windows 在測試專案副本確認 npx 可用，再依[首次任務指南](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/docs/ruflo-explained.md)執行 `npx ruflo@latest init wizard`。
2. 檢查設定差異後重開宿主。需要主控台時才依文件加入對應外掛，第一輪保留唯讀和逐次確認。
3. 指派兩份不同輸出，核對實際檔案、日誌、執行費用和遺漏數。若無法說明每一筆修改的來源，先縮小任務再重做。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 宿主內建多代理|只需偶爾分工|不用額外平台，跨輪次追蹤自行處理 |
| Markdown 進度表|任務規模小且交接簡單|人工更新，但每一步容易回查 |

## 07. 綜合評價

**大量重複分工才值得試。** 先比較原生分工和 Ruflo 整理同一批材料的總時間、費用及重複筆數。只有減少了交接與驗收成本，才有理由保留整套設定。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 5 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **75** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/ruvnet/ruflo/blob/9c032d260830b225d9c75e995d664b1a8cdfe625/README.md) · [專案快照 9c032d2](https://github.com/ruvnet/ruflo/tree/9c032d260830b225d9c75e995d664b1a8cdfe625) · [回收藏首頁](../README.md)
