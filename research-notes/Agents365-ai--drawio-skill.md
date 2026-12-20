---
title: "drawio-skill"
repository: Agents365-ai/drawio-skill
category: 設計與可視化工具
tags: [流程圖, 圖表和圖形]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: bb6b351ea78e1ec8d97590050b3cd31cf2718df4
tested: false
confidence: 中
feature_count: 14
score: 88
priority: P2
---

# drawio-skill｜將文字、白板照片和既有流程轉成能逐項修改的圖

**88 / 100 · P2 · ★★★★**　[官方專案](https://github.com/Agents365-ai/drawio-skill) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 14 項功能索引</summary>

- [描述圖型與產出初稿](#描述圖型與產出初稿)
- [重建相片與截圖](#重建相片與截圖)
- [轉換 Mermaid](#轉換-mermaid)
- [校正版面與回饋](#校正版面與回饋)
- [查找官方圖示](#查找官方圖示)
- [補上模型品牌標誌](#補上模型品牌標誌)
- [套用風格與雙語標籤](#套用風格與雙語標籤)
- [將資料規格轉成圖](#將資料規格轉成圖)
- [整理部署與相依快照](#整理部署與相依快照)
- [從同一模型切換視角](#從同一模型切換視角)
- [同步更新與比較歷史](#同步更新與比較歷史)
- [查詢與模擬影響範圍](#查詢與模擬影響範圍)
- [檢查圖面與架構規則](#檢查圖面與架構規則)
- [分享互動版與靜態版](#分享互動版與靜態版)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/Agents365-ai/drawio-skill/blob/bb6b351ea78e1ec8d97590050b3cd31cf2718df4/README.md) · [發行頁](https://github.com/Agents365-ai/drawio-skill/releases) |
| 類型 | 流程圖 |
| 平台 | Windows、macOS、Linux 的 draw.io 桌面版與技能助手 |
| 費用 | 專案可下載，助手費用另計 |
| 中文 | 附中文說明，繁中標籤待測 |
| 離線 | 核心工具可離線，模型與遠端圖示另計 |
| 硬體 | 未列最低規格 |
| 維護 | 2026-12-18，可查[變更紀錄](https://github.com/Agents365-ai/drawio-skill/commits/bb6b351ea78e1ec8d97590050b3cd31cf2718df4/) |

## 02. 專案介紹

把白板上的流程拍成照片，當下看得懂，隔週想多加一個判斷就得重新畫。drawio-skill 能從文字、圖片或既有規格整理出節點和連線，交付可以繼續用 draw.io 調整的圖檔。第一次整理時可讓助手先排版、預覽、修掉文字被切掉的地方，後續則能保留自己調過的座標和備註。

個人使用最有價值的情境，是把散落在舊筆記裡的截圖逐張變成可維護的流程圖。只看結果可以匯出 PNG 或 PDF，需要改動時就回到原始圖檔。轉成 PowerPoint 的版本採每頁點陣圖片，若交接對象也要修改方塊，記得一起附上 .drawio。

## 03. 功能詳細介紹

### 描述圖型與產出初稿

列出參與者、起點、分支條件與例外，指定流程圖、跨部門泳道、BPMN、網路拓撲或 SysML。資料關係可用 ERD，軟體結構可選 UML 類別、時序、C4 或架構圖。深度學習模型另能在連線加上張量大小。

### 重建相片與截圖

先用能看圖的助手辨認白板或舊 PNG，確認讀出的文字和箭頭，再請它重建成原生元件並盡量沿用位置。若兩條線在相片上交叉，請逐條核對起訖點，最後在編輯器拖動一個方塊驗收。

### 轉換 Mermaid

桌面版達 30 版後可走原生轉換，涵蓋心智圖、甘特圖、時間軸、使用旅程、圓餅、桑基和看板等二十八種。先提供 Mermaid 文字，再開輸出檔調整位置，適合從筆記快速起稿。

### 校正版面與回饋

生成後會先輸出 PNG 檢查重疊、截字及多條線疊在一起的問題，文件描述最多兩輪自動修正，另有最多五輪使用者回饋。可要求局部移動標籤，再用最終輸出尺寸查看是否仍能閱讀。

### 查找官方圖示

可直接要求 AWS、Azure、GCP、Cisco、Kubernetes、UML 或 BPMN 圖示。若需精確挑選，可在技能目錄用 `python scripts/shapesearch.py "aws lambda" --limit 5` 列出候選，核對服務名稱再套用。

### 補上模型品牌標誌

另有三百多個 AI 品牌標誌與資料儲存圖示。預設可能參照遠端網址；離線交付時可用 `python scripts/aiicons.py "openai" --embed` 將圖示內嵌，斷網重開再查看。

### 套用風格與雙語標籤

可選 default、corporate、handdrawn、colorblind-safe、dark，或從舊圖及圖片擷取配色、字型和連線樣式，預覽確認後存檔。另能產生雙語版、按數據上熱度色或套地鐵路線圖風格，仍需檢查長字串是否溢出。

### 將資料規格轉成圖

SQL DDL 可轉 ER 圖，OpenAPI 或 Swagger 可按 HTTP 方法著色，AsyncAPI 畫事件關係，Protocol Buffers 與 GraphQL SDL 分別看訊息服務與實體型別。GitHub Actions 或 GitLab CI 設定則能轉成工作相依圖。

### 整理部署與相依快照

可給 Terraform、Kubernetes 或 Compose 設定，也能提供已匯出的部署快照對照實況。若已有 Python、JS、TS、Go、Rust 專案相依需求，工具另支援匯入關係圖與 Python 類別層級，可折疊模組並簡化間接連線。

### 從同一模型切換視角

用 `diagramctl views` 依同一份模型輸出主管摘要、系統、部署、資料流和安全視圖。多頁 C4 可以點進下層，時序圖能計算生命線與啟用區段。適合把總覽和細節交給不同讀者。

### 同步更新與比較歷史

先保留一份手動調整過的圖，再用 `diagramctl sync` 更新節點和關聯。預設保留可審查的移除項目。可用色彩差異比對兩張圖或兩份快照，也能用歷史播放查看架構從何時開始分叉。

### 查詢與模擬影響範圍

用 query 找元件、負責人和路徑，用 review 找關鍵連接點與高度相依區，再用 whatif 看某個節點停用會影響哪些下游。這類結果依賴圖中已知連線，未畫入的備援路徑也應一併核查。

### 檢查圖面與架構規則

將循環依賴、孤立節點或顏色對比要求寫成 YAML 或 JSON，透過 test 檢查。共同維護時可在 GitHub Action 讓每次變更附圖面差異與規則結果；個人筆記先檢查是否有遺漏的節點就夠。

### 分享互動版與靜態版

保留原始檔後可匯出 PNG、SVG、PDF、動畫資料流 SVG、Mermaid 與 Markdown，或產生支援平移、搜尋、縮放的 HTML。口頭導覽可用 Story 或可點選的操作手冊。沒有桌面版時可詢問 diagrams.net 瀏覽或編輯連結。

## 04. 實際應用情境

1. 把照片裡的備份流程轉成泳道圖，手動補上失敗後要通知誰，再交給家人。
2. 將舊 Mermaid 同步圖轉成可拖曳版本，拉開重疊箭頭並保留可回編的圖檔。
3. 把每月工作流程保存為不同版本，用差異顏色快速找到新增等待點。

## 05. 安裝與使用方式

1. 從 [draw.io 桌面版發行頁](https://github.com/jgraph/drawio-desktop/releases)選 Windows 安裝檔。執行 `draw.io.exe --version`，找不到時改用完整路徑，Mermaid 功能建議至少 30 版。
2. 已有 npx 時使用 `npx skills add Agents365-ai/drawio-skill -g`，手動安裝則要複製內層 `skills/drawio-skill`。使用 Python 工具前可用 `diagramctl doctor` 查環境，MCP 服務為選用。
3. 請助手從三個節點和一條例外分支產出 .drawio 和 PNG。比較預覽後打開原檔，改字、搬動節點、重新儲存以確認連線仍附著。
4. 若透過上述技能安裝器取得，可用 `npx skills update drawio-skill -g` 更新。先保留原圖，以同一張小圖複查。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 手動使用 draw.io|只有兩三處改字與移動|要從圖片重畫大量節點較耗時 |
| SeeCode|在瀏覽器播放資料路徑|既有圖形座標不會沿用 |

## 07. 綜合評價

**優先找一張經常更新的舊流程圖試做。** 如果能讓箭頭隨節點移動、下一輪又能保留手調位置，就值得長期使用。只需要截圖存檔時可直接保留原圖。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **88** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/Agents365-ai/drawio-skill/blob/bb6b351ea78e1ec8d97590050b3cd31cf2718df4/README.md) · [專案快照 bb6b351](https://github.com/Agents365-ai/drawio-skill/tree/bb6b351ea78e1ec8d97590050b3cd31cf2718df4) · [回收藏首頁](../README.md)
