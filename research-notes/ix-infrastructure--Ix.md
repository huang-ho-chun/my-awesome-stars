---
title: "Ix"
repository: ix-infrastructure/Ix
category: 開發工具與效率
tags: [專案索引, 代碼理解]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: be6ac9cf706b7e336cbe81901fe755bcfadc32d3
tested: false
confidence: 中
feature_count: 10
score: 76
priority: P3
---

# Ix｜保存本機專案關係圖並反覆查詢修改影響

**76 / 100 · P3 · ★★★**　[官方專案](https://github.com/ix-infrastructure/Ix) · [分類導覽](../dashboard/dev.md)

上手門檻 **高** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [建立可跨工作階段的地圖](#建立可跨工作階段的地圖)
- [確認檔案涵蓋範圍](#確認檔案涵蓋範圍)
- [用視覺化總覽找方向](#用視覺化總覽找方向)
- [依名稱或片語查找](#依名稱或片語查找)
- [追蹤呼叫與使用關係](#追蹤呼叫與使用關係)
- [排定影響範圍與測試順序](#排定影響範圍與測試順序)
- [比較版本和持續更新](#比較版本和持續更新)
- [輸出適合不同讀者的結果](#輸出適合不同讀者的結果)
- [預覽助手連接設定](#預覽助手連接設定)
- [檢查服務和維護資料](#檢查服務和維護資料)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/ix-infrastructure/Ix/blob/be6ac9cf706b7e336cbe81901fe755bcfadc32d3/README.md) · [發行頁](https://github.com/ix-infrastructure/Ix/releases) |
| 類型 | 專案索引 |
| 平台 | Windows x64、macOS、Linux，需 Node.js 22 以上和 Docker |
| 費用 | 命令列可下載，外部助手另計 |
| 中文 | 英文說明，中文查詢效果待驗 |
| 離線 | 圖保存在本機，需要後端容器運作 |
| 硬體 | 需能執行 Docker，未列最低記憶體 |
| 維護 | 2026-12-18，可查[變更紀錄](https://github.com/ix-infrastructure/Ix/commits/be6ac9cf706b7e336cbe81901fe755bcfadc32d3/) |

## 02. 專案介紹

同一個專案常要反覆詢問「這個功能被誰使用」「改掉後要重測哪些流程」，如果每次都重新整理整份專案，等待和模型用量會一直累積。Ix 會將元件、呼叫與引用關係保存在本機資料庫，讓不同工作階段能查同一張圖。可以從 Compass 視圖瀏覽，也能請助手只查一條具體路徑。

這套工具主要服務持續維護專案的人。對只想理解工具用途的使用者，長期保留一個資料庫服務的成本可能偏高。官方提到的用量節省幅度來自內部任務，最實際的驗證方式是拿同一個問題比較首次建圖和後續查詢的時間與成果。

## 03. 功能詳細介紹

### 建立可跨工作階段的地圖

在指定專案執行 `ix map .`，將結構保存在 Docker 中的 ArangoDB 與記憶服務。之後可關閉助手再重開查詢，不必為每一輪對話重新建立。切換資料夾前先確認目前是哪個專案，以免引用錯誤版本。

### 確認檔案涵蓋範圍

文件列出二十七種語言，包含 Python、PowerShell、Bash 和 TypeScript，另可解析 YAML、JSON、TOML、SQL、Markdown 等資料結構，例如設定鍵、標題和資料表。適合核對專案結構，不能據此當成全文語意檢索。

### 用視覺化總覽找方向

`ix view` 開啟 Compass，`ix subsystems` 查已保存的子系統，`ix stats` 查看圖的統計。第一次開圖可先挑一個熟悉的模組比對是否存在，再決定要往上游或下游追查，避免被整張圖淹沒。

### 依名稱或片語查找

記得元件名時用 search，只有一段精確用詞時用 text，後者依靠 ripgrep。locate 可以找定義位置，explain 說明元件直接相連的部分，overview 提供特定範圍總覽。若只需定位可停在這一步。

### 追蹤呼叫與使用關係

`ix trace` 可看一條流程往前和往後連到哪裡。用 callers 看哪些地方會呼叫目標，callees 看它接著會用到什麼。depends 另提供相依樹，imports 與 imported-by 適合檢查匯入方向。

### 排定影響範圍與測試順序

用 impact 看提議變更可能波及的部分，再用 `ix rank --by dependents --top 10` 找出被依賴最多的元件。inventory 可限定類型列清單，smells 提醒可能的結構問題。先把高關聯功能列入驗收，不能直接當成故障判定。

### 比較版本和持續更新

history 用來看某個元件怎麼改變，diff 可比對兩個版本。經常更動時可啟用 `ix watch`，讓工具在檔案變更後重建相關地圖。做前後比較時先記下基準版本，避免兩次結果來自不同的工作目錄狀態。

### 輸出適合不同讀者的結果

查詢可加 `--format text` 給人閱讀、json 交給下游工具、llm 提供助手精簡結果。需要少量上下文時 read 可依指定位置取出片段。圖保存在本機，送進外部助手的結果仍受該助手資料處理方式影響。

### 預覽助手連接設定

先以 `ix mcp install --dry-run` 列出會變更的用戶端，再用 `--host` 限定對象，完成後執行 `ix mcp doctor`。另有技能安裝選單與原生外掛，技能安裝與 MCP 註冊是兩個動作。只使用 Compass 時不需要全部設定。

### 檢查服務和維護資料

用 `ix status` 查服務是否可達，必要時由 `ix docker start` 啟動，再用 `ix doctor` 檢查資料庫和圖。升級前可用 `ix upgrade --check`。重設有單專案和全後端兩種範圍；解除安裝預設也會移除資料，要保留圖資料卷需先設定 IX_KEEP_DATA。

## 04. 實際應用情境

1. 對常維護的同步工具建立索引，從畫面找出資料匯出相關元件，留下可重複追問的入口。
2. 規劃修改一個共用步驟前，將上下游結果整理為要重測的功能清單。
3. 比較兩個版本，先看核心元件的歷史差異，再核對使用者能看到的功能是否受影響。

## 05. 安裝與使用方式

1. Windows 先查[環境需求](https://github.com/ix-infrastructure/Ix/blob/be6ac9cf706b7e336cbe81901fe755bcfadc32d3/docs/prerequisites.md)，確認 x64、Node.js 至少 22 版、Git、ripgrep、Docker Desktop 和 Compose。官方另提供 macOS 與 Linux 途徑。
2. 依 README 的 Windows 安裝段落核對安裝器要建立的目錄與下載項目。完成後用 `ix status` 及 `ix doctor` 驗證後端。
3. 在小型測試專案執行 `ix map .`、`ix stats` 和 `ix view`。選一個已知元件，記下首次載入時間及相關項目數。
4. 重開工作階段再查同一個元件。若需讓助手共用，另依[MCP 說明](https://github.com/ix-infrastructure/Ix/blob/be6ac9cf706b7e336cbe81901fe755bcfadc32d3/docs/mcp.md)預覽要修改的設定，避免一次改到所有用戶端。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| CodeFlow|一次開啟地圖後就結束|不會保留相同的本機查詢服務 |
| Trail-code|希望地圖與決策經驗一起管理|初始化涉及助手設定和歷史紀錄，需額外檢查 |

## 07. 綜合評價

**先保留給長期維護的專案。** 它的優勢在多次查詢能沿用同一張圖。若只想偶爾了解收藏用途，直接看使用文件或瀏覽器地圖比較合適。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 20 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **76** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/ix-infrastructure/Ix/blob/be6ac9cf706b7e336cbe81901fe755bcfadc32d3/README.md) · [專案快照 be6ac9c](https://github.com/ix-infrastructure/Ix/tree/be6ac9cf706b7e336cbe81901fe755bcfadc32d3) · [回收藏首頁](../README.md)
