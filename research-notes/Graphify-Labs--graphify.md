---
title: "Graphify"
repository: Graphify-Labs/graphify
category: 開發工具與效率
tags: [知識圖譜, 代碼理解]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 05849b4d4fca94a4cba8b70501346720246106ed
tested: false
confidence: 中
feature_count: 13
score: 91
priority: P1
---

# Graphify｜從文件和影音找出概念關聯並產生可查詢的知識圖

**91 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/Graphify-Labs/graphify) · [分類導覽](../dashboard/dev.md)

上手門檻 **中** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 13 項功能索引</summary>

- [建立文件與概念關係圖](#建立文件與概念關係圖)
- [加入論文與影音材料](#加入論文與影音材料)
- [只建立程式結構圖](#只建立程式結構圖)
- [指定模型與查詢紀錄](#指定模型與查詢紀錄)
- [縮小掃描範圍](#縮小掃描範圍)
- [調整群組大小與核心節點](#調整群組大小與核心節點)
- [命名與補齊未標示群組](#命名與補齊未標示群組)
- [查詢關係與最短路徑](#查詢關係與最短路徑)
- [定位定義與上下游](#定位定義與上下游)
- [匯出百科與可視化成果](#匯出百科與可視化成果)
- [更新與合併既有圖檔](#更新與合併既有圖檔)
- [比較待審變更](#比較待審變更)
- [讓助手查同一份圖](#讓助手查同一份圖)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/Graphify-Labs/graphify/blob/05849b4d4fca94a4cba8b70501346720246106ed/README.md) · [發行頁](https://github.com/Graphify-Labs/graphify/releases) |
| 類型 | 知識圖譜 |
| 平台 | Windows、macOS、Linux，Python 3.11.5 至 3.14 |
| 費用 | 本機結構分析無須模型，文件語意處理及託管平台另計 |
| 中文 | 文件以英文為主，中文概念辨識視模型 |
| 離線 | 可指定本機模型，加入遠端內容需要網路 |
| 硬體 | 未列最低規格，本機模型和語音轉錄需求另計 |
| 維護 | 2026-12-18，可查[變更紀錄](https://github.com/Graphify-Labs/graphify/commits/05849b4d4fca94a4cba8b70501346720246106ed/) |

## 02. 專案介紹

兩篇收藏筆記沒有互相連結，卻都提到「本機索引」和「文字向量化」，想找到它們的共通點，單看超連結圖可能看不出來。Graphify 可以把文件、PDF、圖片或影音內容整理成節點與關係，再按關聯密度分群，輸出可閱讀的報告和能重複查詢的圖檔。

它處理程式結構和自然語言資料的方式不同。只分析程式時可在本機完成，想從研究筆記推斷概念就需要語意處理。若準備拿來整理第二大腦，先挑公開資料，指定要用的模型，核對它為什麼把兩篇連在一起。圖中出現一條路徑，代表值得回去查證的線索，並不能直接證明兩項工具能互通。

## 03. 功能詳細介紹

### 建立文件與概念關係圖

對指定目錄執行 `/graphify ./docs`，先看 GRAPH_REPORT.md 的主要群組、關鍵節點與路徑，再從 graph.json 查明細。Markdown 筆記、PDF 和圖片會走語意處理，PDF 另有選用套件。先確認實際納入哪些檔案。

### 加入論文與影音材料

在助手中以 `/graphify add` 接論文或 YouTube 網址。影音可用 faster-whisper 本機轉錄，取得遠端內容和後續語意分析則需分開確認。若專有名詞辨識錯誤，應對照原片修正，避免同一工具被分成不同節點。

### 只建立程式結構圖

若目錄混有私人文件，可用 `graphify extract . --code-only` 略過一般文件和圖片。工具本機辨識約四十種語言的呼叫、匯入和繼承，亦能保留部分決策註記及文件參照。npm 專案清單仍可能形成相依節點。

### 指定模型與查詢紀錄

未明確指定時，工具會依已設定的環境變數選供應商。用 `--backend ollama` 指向本機服務，或設 `GRAPHIFY_BACKEND=none` 停用模型。查詢預設會把問題等資訊記到 `~/.cache/graphify-queries.log`，可用 `GRAPHIFY_QUERY_LOG_DISABLE=1` 關閉。

### 縮小掃描範圍

用 .graphifyignore、.gitignore 與 `--exclude` 排除附件和無關目錄。輸出會列出略過的路徑示例，整個目錄可能只算一次。可在 .graphifyrc 保存設定與指定容易混淆的副檔名，避免每次重選。

### 調整群組大小與核心節點

使用 `--cluster-only` 重新分群，無須重新抽取內容。加 `--resolution 1.5` 可嘗試切成較細的群組，`--exclude-hubs 99` 則能降低共用工具節點對排名的影響。未裝 Leiden 擴充會改用 Louvain，改換演算法後應重查群組。

### 命名與補齊未標示群組

使用 `graphify label --missing-only` 只處理缺少名稱的群組。若模型上下文較短，可降低 `--batch-size`；超出限制的批次不會自動拆小重試。當群組成員改變時，原有標籤可能無法沿用，應重看名稱和實際內容。

### 查詢關係與最短路徑

用 query 提問、path 指定兩個概念、explain 只查一項。遇到多個同名節點，工具會列出候選供選擇。自動化可依回傳碼區分成功、同名歧義和查無項目，詳見[查詢指南](https://docs.graphify.com/guides/querying)。

### 定位定義與上下游

維護人員可用 def、outline 查定位與檔案大綱，callers、callees、chain 查方向及路徑，importers 看使用者，tests 找相關測試。只需要知道改動會碰到哪些範圍時，保留精簡位置清單即可。

### 匯出百科與可視化成果

用 `--wiki` 產生 Markdown 百科，`--no-viz` 可只留下報告與 JSON。另有 SVG 擴充及 `graphify export callflow-html`。HTML 預設超過五千個節點時會改成群組總覽，可用 `--node-limit` 調整，避免誤判資料遺失。

### 更新與合併既有圖檔

用 `--update` 重新處理變動檔，或加裝 watch 監看。`graphify merge-graphs a.json b.json` 能合併兩份圖。若另外安裝 Git 掛鉤，可在提交和切換分支後重建；官方仍建議拉取變更後執行 `graphify update .`。

### 比較待審變更

`graphify prs` 彙整檢查狀態、審查與工作目錄，也能加編號看特定變更影響。`--conflicts` 找出涉及相同子系統的項目，`--triage` 則會叫用已配置的模型排序。個人筆記用不到這組功能。

### 讓助手查同一份圖

用本機 graphify-mcp 指向既有 graph.json，可查相鄰節點、群組、圖表統計、受影響範圍及最短路徑。官方代管 MCP 指向外部服務，跨專案常駐圖與 Jira 等連接器屬另列的平台功能。兩種資料去向請先區分。

## 04. 實際應用情境

1. 把十篇沒有互連的工具筆記分群，抽查「離線」群組是否混入只能離線看結果的工具。
2. 把講座轉錄與對應論文加入同一張圖，檢查同一專有名詞是否出現不同拼法。
3. 將某個分類匯出成 Markdown 百科，放在獨立資料夾抽查五條關聯，再決定是否納入 Obsidian。

## 05. 安裝與使用方式

1. Windows 可先確認 `uv --version`，官方建議 `uv tool install graphifyy`。套件名稱有兩個 y，安裝後的指令則是 `graphify`。需要 PDF 與 Ollama 時可在首次安裝選 `uv tool install "graphifyy[pdf,ollama]"`。
2. 在只放公開筆記的測試目錄執行。若要從助手操作，可用 `graphify install --project` 安裝到目前專案，再於助手執行 `/graphify .`。先確認助手目前選用的模型。
3. 若需求是本機語意處理，先準備 Ollama 和模型，再用 `graphify extract . --backend ollama`，從輸出確認供應商與略過檔案。依[指令參考](https://docs.graphify.com/reference/overview)查閱建圖和輸出選項。
4. 從圖上挑兩個已知相關和兩個無直接關連的項目，分別查路徑。核對原文後再修改一篇進行增量更新，確認舊關係是否保留或移除。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| CodeFlow|快速畫出 Markdown 已寫好的連結|不會自動補出未明寫的語意關係 |
| LEANN|依一句問題找回原始段落|若要瀏覽完整概念路徑，需另建圖形呈現 |

## 07. 綜合評價

**值得用公開筆記試做一張主題圖。** 先確認它能找出原本漏連的相關資料，又能讓人回到正確來源。若只想看已有連結，CodeFlow 成本較低。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **91** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/Graphify-Labs/graphify/blob/05849b4d4fca94a4cba8b70501346720246106ed/README.md) · [專案快照 05849b4](https://github.com/Graphify-Labs/graphify/tree/05849b4d4fca94a4cba8b70501346720246106ed) · [回收藏首頁](../README.md)
