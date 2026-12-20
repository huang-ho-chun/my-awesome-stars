---
title: "Fireworks Tech Graph"
repository: yizhiyanhua-ai/fireworks-tech-graph
category: 設計與可視化工具
tags: [技術圖解, 圖表和圖形]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 8a6972ba36959aaf3e7d6803fe6fb560f86aa823
tested: false
confidence: 中
feature_count: 12
score: 77
priority: P3
---

# Fireworks Tech Graph｜用文字產生技術圖並檢查連線與標籤

**77 / 100 · P3 · ★★★**　[官方專案](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 12 項功能索引</summary>

- [選擇架構與流程圖](#選擇架構與流程圖)
- [區分記憶和工具呼叫](#區分記憶和工具呼叫)
- [套用 UML 圖型](#套用-uml-圖型)
- [選擇十二種視覺風格](#選擇十二種視覺風格)
- [用符號解釋連線](#用符號解釋連線)
- [驗證資料與配置](#驗證資料與配置)
- [檢查圖面與靜態輸出](#檢查圖面與靜態輸出)
- [產生離線展示頁](#產生離線展示頁)
- [把指定流程做成動畫](#把指定流程做成動畫)
- [交換可編輯圖檔](#交換可編輯圖檔)
- [以舊圖作為底稿](#以舊圖作為底稿)
- [保留更新前後的差異](#保留更新前後的差異)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/blob/8a6972ba36959aaf3e7d6803fe6fb560f86aa823/README.md) · [發行頁](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/releases) |
| 類型 | 技術圖解 |
| 平台 | Python 與 SVG 轉圖工具，支援技能助手 |
| 費用 | 可下載，模型費另計 |
| 中文 | 可用中文描述，繁中顯示待驗 |
| 離線 | 可產生離線 HTML，助手視模型而定 |
| 硬體 | 動畫需瀏覽器與影音工具，規格下限未列 |
| 維護 | 2026-11-26，可查[變更紀錄](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/commits/8a6972ba36959aaf3e7d6803fe6fb560f86aa823/) |

## 02. 專案介紹

畫第二大腦的資料流時，「寫入索引」與「查詢索引」可能連到同一個方塊，箭頭畫反就會改變整張圖的意思。Fireworks Tech Graph 讓助手先整理節點、連線和方向，再用固定形狀與線條表示模型、代理、資料庫及讀寫行為。輸出後還能另外檢查箭頭、遮擋和文字範圍。

適合要把同一套系統做成筆記插圖、簡報配圖和離線展示頁的人。靜態版可保留 SVG 與 PNG，需要逐段展示流向時另有 GIF。若已有 draw.io 或 Excalidraw 圖也能轉入，但位圖當底圖和真正能拆開改的節點是兩種成果，開始前就要指定清楚。

## 03. 功能詳細介紹

### 選擇架構與流程圖

描述上下游與資料種類，架構圖會按層排列，資料流圖把資料名稱標在箭頭上，流程圖則用菱形表示判斷。若問題是呼叫次序改用時序圖，對照兩套工具用比較矩陣，分類發想可改心智圖。

### 區分記憶和工具呼叫

可按輸入、代理、記憶、工具、輸出五層整理 Agent，或要求拆開記憶讀寫路徑。RAG、Agentic Search、Mem0、多代理和工具呼叫都有對應範例。先給一個查詢與一個更新案例，確認箭頭沒有混在一起。

### 套用 UML 圖型

官方表格列出的十四種圖型涵蓋類別、元件、部署、套件、組合結構、物件、使用案例、活動、狀態機、時序、通訊、互動概覽、時間與 ER 實體關係。若只想知道等待多久，用時間圖；關心誰先呼叫誰，時序圖比較直接。

### 選擇十二種視覺風格

從 Flat Icon、Dark Terminal、Blueprint、Notion Clean、Glassmorphism、Claude、OpenAI 等樣式挑選。Dark Luxury 由助手另行繪製。C4 Review Canvas、Cloud Fabric、Event Transit 和 Ops Pulse 則分別適合層級、部署、事件與監控。

### 用符號解釋連線

雙框代表語言模型、六角形代表代理、帶環圓柱代表向量儲存。顏色與虛實線用來區分讀、寫、非同步和迴圈。可加產品圖示與泳道，要求保留圖例，避免換色後讓同一種關係出現兩種意思。

### 驗證資料與配置

先以 validate 查重複識別碼、無對應節點的連線和無效轉折點，再用 render 產圖並加 `--report layout.json` 留下報告。遇到 C4 層級、部署歸屬或事件路徑欠缺時，先補足資料再試。

### 檢查圖面與靜態輸出

用 check 檢查 SVG 的箭頭標記、交叉線、重疊及畫布邊界。工具採直角走線並限制轉折，仍應打開 1920 像素 PNG 查看中文長標籤和底部裁切。保留 SVG 供後續改圖，文件插圖可用 PNG。

### 產生離線展示頁

透過 `export-html diagram.svg diagram.html` 產出單一頁面。收件者可平移、縮放、重設視角、切換深淺配色和複製 SVG，也能以一至四倍尺寸下載 SVG、PNG、JPEG、WebP，適合現場決定簡報需要多大的圖片。

### 把指定流程做成動畫

依[動態說明](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/blob/8a6972ba36959aaf3e7d6803fe6fb560f86aa823/references/motion-effects.md)用 animate 處理含指定角色與階段資訊的 SVG，讓連線依順序出現。預設 960 像素、5.75 秒、每秒 20 格，另附 motion.json。只支援 GIF，普通 SVG 缺少語意標記可能無法轉換。

### 交換可編輯圖檔

可在 Draw.io、Excalidraw 和 Fireworks JSON 間轉換。使用 `convert --strict-import` 可在偵測匯入損失時停下，`--require-quality` 用來攔截標籤配置問題。轉回原編輯器後應再查多行文字與連線落點。

### 以舊圖作為底稿

有 Pillow 時可讀 PNG、JPEG、WebP 並保留內嵌點陣圖層。若要單獨移動元件，須先請助手根據圖片草擬 JSON 關係，再查每一條箭頭方向，單純把圖片放進編輯器不會分解出節點。

### 保留更新前後的差異

對受 Git 追蹤的資料使用 update，盡量保留原識別碼與位置，另查看包含固定提交位置的檢閱報告。適合每週只多出一兩個服務的架構圖，可先比較受影響的區域，再核查整體版面。

## 04. 實際應用情境

1. 把本機搜尋與雲端推理畫成分層圖，分別標出送出摘要和回寫筆記的方向。
2. 同一張圖輸出離線 HTML 和 PNG，會議放大看細節，會後將圖片貼回文件。
3. 比較兩期的事件流，確認新增的排程節點沒有繞過原有人工確認步驟。

## 05. 安裝與使用方式

1. 依 README 安裝完整子目錄 `yizhiyanhua-ai/fireworks-tech-graph/skills/fireworks-tech-graph`。使用 npx 時指定 `npx -y skills@1.5.17 add yizhiyanhua-ai/fireworks-tech-graph/skills/fireworks-tech-graph` 並選目標助手，避免只取得根目錄說明。
2. Windows 先確認 Python 與 CairoSVG 或 rsvg-convert 可用。在技能目錄執行 `py scripts/fireworks.py doctor`，缺少轉圖工具時先處理相依套件。
3. 用 `py scripts/fireworks.py render architecture fixtures/api-flow-style7.json diagram.svg --report layout.json` 試官方範例，再用 `py scripts/fireworks.py check diagram.svg` 核對輸出。
4. 若要 GIF，另備 FFmpeg、FFprobe、Chrome 或 Chromium，並在技能旁配置 puppeteer 或 puppeteer-core。複製安裝要重跑相同安裝流程更新，更新工具後重開助手。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Mermaid|快速放進 Markdown 的小型流程圖|精細線路與圖例較難逐一安排 |
| drawio-skill|以滑鼠反覆修正元件位置|若要驗證特定技術圖型與動態路線需另外處理 |

## 07. 綜合評價

**有反覆繪製技術架構圖的需求再試。** 能用同一份資料輸出靜態圖和離線展示頁很實用。先驗證中文與箭頭方向，確定有動畫需求再準備額外環境。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 23 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **77** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/blob/8a6972ba36959aaf3e7d6803fe6fb560f86aa823/README.md) · [專案快照 8a6972b](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/tree/8a6972ba36959aaf3e7d6803fe6fb560f86aa823) · [回收藏首頁](../README.md)
