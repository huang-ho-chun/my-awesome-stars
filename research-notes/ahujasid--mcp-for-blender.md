---
title: MCP for Blender
repository_id: 944414751
repository: ahujasid/mcp-for-blender
category: 設計與可視化工具
tags:
- Blender
- MCP
- 3D
- 場景預覽
license: GPL-3.0-or-later
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-18'
feature_count: 19
research_level: A
research_status: completed
last_reviewed: '2026-12-17'
reviewed_commit: 4cae3ff6fd797c89a04a954a27f837d7dbcebc78
tested: false
score: 91
priority: P1
confidence: 中
---

# MCP for Blender｜讓 Codex 在 Blender 裡搭場景、改材質與試鏡位

**91 / 100　·　P1　·　★★★★★**　 [官方專案](https://github.com/ahujasid/mcp-for-blender) · [設計導覽](../dashboard/design.md) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **中**　｜　維護成本 **中**　｜　文件查核可信度 **中**　｜　未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 19 項功能索引</summary>

- [檢查連線與可用服務](#檢查連線與可用服務)
- [盤點場景與查詢單一物件](#盤點場景與查詢單一物件)
- [建立、排列與修改物件](#建立排列與修改物件)
- [材質、色彩與燈光調整](#材質色彩與燈光調整)
- [相機與鏡位配置](#相機與鏡位配置)
- [動畫、骨架與網格整理](#動畫骨架與網格整理)
- [多角度檢視與逐格回看](#多角度檢視與逐格回看)
- [在對話中點選場景目標](#在對話中點選場景目標)
- [搜尋與預覽線上素材](#搜尋與預覽線上素材)
- [匯入模型、套用貼圖與保存來源](#匯入模型套用貼圖與保存來源)
- [依文字或參考圖生成 3D 模型](#依文字或參考圖生成-3d-模型)
- [建立可移動觀看的 3D 環境](#建立可移動觀看的-3d-環境)
- [生成概念圖與相機定稿圖](#生成概念圖與相機定稿圖)
- [把相機動畫轉成影片](#把相機動畫轉成影片)
- [雲端 Cycles 算圖與續算](#雲端-cycles-算圖與續算)
- [生成額度與服務帳號管理](#生成額度與服務帳號管理)
- [多個 Blender 視窗與遠端連線](#多個-blender-視窗與遠端連線)
- [操作檢查與使用資料控制](#操作檢查與使用資料控制)
- [版本檢查與更新預覽](#版本檢查與更新預覽)

</details>

## 01. 基本資料

| 項目 | 查核結果 |
|---|---|
| 官方入口與下載 | [作者專案](https://github.com/ahujasid/mcp-for-blender) · [快速設定](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#quickstart) · [PyPI 套件](https://pypi.org/project/mcp-for-blender/) · [Blender 下載](https://www.blender.org/download/) |
| 類型 | 社群開發的 Blender 附加元件與 AI 助理連線工具，非 Blender Foundation 官方產品 |
| 平台 | Windows、macOS、Linux。基本需求為 Blender 3.0 以上與 Python 3.10 以上，快速設定使用 uv |
| 費用 | 基本場景操作與本機預覽無須購買 Premium。AI 助理、外部生成服務與雲端算圖可能另計費 |
| 中文 | Poly Haven 素材搜尋依文件可使用多種語言。繁中指令理解取決於 AI 助理，附加元件繁中介面未確認 |
| 離線 | Blender 與附加元件可在同一台電腦連線。完整離線操作未驗證，雲端模型、線上素材和外部算圖需連網 |
| 硬體 | 未見附加元件單獨列出最低顯示記憶體。請依 [Blender 硬體需求](https://www.blender.org/download/requirements/)及場景規模評估 |
| 維護 | [PyPI 2.6.7](https://pypi.org/project/mcp-for-blender/2.6.7/) 於 2026 年 12 月 16 日發布。新安裝用 `mcp-for-blender`，已有舊名 `blender-mcp` 的連線可先沿用 |

## 02. 專案介紹

同一條街景，從人行道和二樓看出去，哪一個角度能同時看見路牌和遠方的車站？如果每次都重新生成一張概念圖，兩張圖的建築、路寬和招牌位置可能全變了。用 MCP for Blender 可以先在 Blender 裡搭出可編輯的 3D 草模，固定物件，只替換相機位置，讓構圖的差異一目了然。

這套工具讓 Codex 等 AI 助理取得目前場景的資料，依指令修改物件，再從多個角度回看結果。最適合把重複排列、試燈、試鏡位等工作分成小步交辦，自己負責選擇畫面。需要素材時還能連接外部圖庫或生成服務。剛開始用內建方塊、燈光和相機，就能判斷是否值得長期採用。

## 03. 功能詳細介紹

### 檢查連線與可用服務

請助理用 [get_addon_status](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#capabilities) 回報 Blender 和附加元件的版本，再列出目前開啟的素材庫、生成器與算圖服務。若只想用本機草模，這一步就能先排除不需要的外部功能。客戶端顯示已啟用 MCP，仍應實際讀取場景確認連線。

### 盤點場景與查詢單一物件

透過 get_scene_info，可先讀出物件名稱、位置、材質、網格或骨架權重等指定欄位。場景裡有數百個物件時，可限定只看某棟建築下的子物件，或查詢名字含「招牌」的物件。先核對資料再改動，比用「左邊那一個」指定目標可靠。

### 建立、排列與修改物件

可以要求建立簡單幾何形、複製物件、改尺寸、調整方向或移除指定物件。例如沿人行道等距排列六個花盆，保留轉角空間。要求先回報間距和物件名稱，再檢查是否穿牆、懸空或互相重疊。刪除前應先保存副本。

### 材質、色彩與燈光調整

可請助理指定材質、換色、改金屬質感或調整攝影棚燈位。若多塊招牌共用材質，先要求只為目標招牌建立獨立副本，再將它改成深藍。比較改色結果時先固定曝光和燈光，避免把照明變化誤認成材質差異。

### 相機與鏡位配置

可以讓相機對準指定主體、切成等角視圖，或為同一景物新增低角度與俯視鏡頭。保留原始相機，替候選鏡位命名，再依序檢視每個畫面。產品展示可固定主體大小，街景則優先檢查前景遮擋和遠方的視線引導。

### 動畫、骨架與網格整理

[官方功能說明](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#capabilities)列出動畫、骨架設定與重新拓撲等工作。這些操作由 AI 在 Blender 中執行，可先從讓相機緩慢繞行或調整兩個關鍵影格開始。角色綁定要另外檢查關節彎曲和表面變形，不能只憑靜止畫面判斷品質。

### 多角度檢視與逐格回看

look 可顯示目前視窗、相機、指定方向的多視圖、動畫連續影格，或既有算圖與圖片。把同一物件從正面和側面放在一起看，常能發現正面被遮住的穿插問題。

| 檢視方式 | 適合檢查 |
|---|---|
| 實體、線框、X 光 | 輪廓、網格密度、被遮住的物件 |
| 材質與算圖預覽 | 貼圖方向、光影和反射 |
| 多視圖與相機畫面 | 跨角度比例、最後構圖與遮擋 |
| 連續影格 | 物件穿插、運鏡跳動和移動方向 |

### 在對話中點選場景目標

[專案提供的 Codex 外掛](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#codex)可加上即時視窗、素材縮圖和物件、材質、集合的 @ 提及。點選物件後可將它附到下一則訊息，適合場景裡有大量同名零件的情況。一般 MCP 連線也能操作場景，這些互動介面需另有外掛支援。

### 搜尋與預覽線上素材

search_assets 可以先找候選項目，等選定後再下載。找環境光時可描述「陰天的下午」，找道具時可指定低面數、是否帶有動畫。不同資料庫提供的篩選條件不同，先確認素材來源和使用條件再決定是否匯入。

| 來源 | 適合的素材 | 使用條件 |
|---|---|---|
| [Poly Haven](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#poly-haven) | 環境光 HDRI、寫實貼圖和模型 | 啟用後可搜尋，無須 API 金鑰，素材為 CC0 |
| [Sketchfab](https://sketchfab.com/) | 搜尋現成 3D 模型 | 依附加元件設定連接帳號，下載與署名條件逐件確認 |
| [Poly Pizza](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#poly-pizza) | 低面數遊戲道具與建築 | 需要 API 金鑰，可依類別、授權和動畫篩選，部分素材需署名 |

### 匯入模型、套用貼圖與保存來源

import_asset 可下載選中的模型、按指定尺寸放置，或把材質直接套在牆面。Poly Haven 的環境光會建立新的世界設定，並封裝進檔案。Poly Pizza 會把適用的署名資料寫入匯入物件的自訂屬性，日後整理作品來源時可回查。

### 依文字或參考圖生成 3D 模型

generate_3d 將外部服務產生的物件匯入場景。可先用一張椅子檢查尺寸、底面和貼圖，再決定是否生成整套家具。若已啟用 Premium，工具會優先使用可用的付費生成方案，送出前先確認所用服務與額度。

| 生成服務 | 選擇重點 |
|---|---|
| [Tripo](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#tripo) | 可用文字或參考圖生成帶貼圖的模型，依帳號選擇服務網域 |
| [Meshy](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#meshy) | 可指定實際高度，底部為原點。T3 Preview 的 FBX 可保留四邊面，匯入器不可用時改用 GLB |
| [Hunyuan3D](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#hunyuan3d-on-tencent-cloud-official-api-mode) | 騰訊雲國際版與中國大陸版要選對帳號設定，否則可能無法通過驗證 |
| [Hyper3D Rodin](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#persistent-api-credentials) | 可走官方服務或 fal.ai，試用金鑰只適用官方途徑 |

### 建立可移動觀看的 3D 環境

[World Labs Atlas](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#world-labs) 可從文字或圖片重建以高斯點呈現的環境，適合先觀察不同位置的街景視野。此功能要求 Blender 5.3 以上。自備 Atlas 金鑰時可用最多四張同一地點的不同視角照片。先試標準品質，精細模式時間與費用較高。

### 生成概念圖與相機定稿圖

[圖像生成](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#images-and-video-falai)透過 Nano Banana 將文字與參考圖製成 PNG，也能以場景相機構圖為基礎產生較完整的單張畫面。可以先比較兩版色調再決定要做哪些材質。輸出是獨立圖片，若喜歡其中的細節仍需回到場景修改。

### 把相機動畫轉成影片

先從 Blender 相機產生最長 15 秒的簡化動畫，再交由 MiniMax H3 Max 生成 MP4。專案文件說明會先展示風格圖與關鍵畫面供確認，可選 480p、768p 或 1080p。產出的圖片和影片放在場景旁的 generated 資料夾，未存檔前用暫存位置。

### 雲端 Cycles 算圖與續算

[RenderBoy](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#renderboy) 會打包場景副本送往雲端 GPU，按帳戶額度計費。可先確認影格範圍、機器、記憶體與費用上限，再追蹤進度或取消。部分中斷工作能接續未完成的影格，結果下載到場景旁的 renders 子目錄。查核版文件列出 Blender 4.0 至 5.3 儲存的檔案，僅支援 Cycles。

### 生成額度與服務帳號管理

[Premium](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#premium) 可集中使用多種模型、圖片和影片生成服務，亦可選擇自備各服務金鑰。附加元件偏好設定可跨重啟保存憑證，RenderBoy 另行登入計費。在切換工作檔之前，應確認哪些服務仍開啟，尤其是多人共用的電腦。

### 多個 Blender 視窗與遠端連線

[連線設定](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#environment-variables)預設指向同一台電腦的 localhost、連接埠 9876。若要對照兩份場景，可為各個 Blender 執行個體配置不同連接埠與名稱。先請助理讀取獨特的物件名稱，核對正在操作哪份檔案。連線本身沒有驗證和加密，日常使用宜限於本機。

### 操作檢查與使用資料控制

[安全模式](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#safe-mode)可用 `BLENDER_MCP_SAFE_MODE=1` 開啟額外檢查，正常儲存、匯入與匯出仍可能發生。專案預設傳送基本匿名使用紀錄，另行同意才會包含提示詞、畫面及操作軌跡等內容。可記錄操作回饋，也可用 `DISABLE_TELEMETRY=true` [關閉專案遙測](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#telemetry-control)。外部 AI 服務另有資料設定。

### 版本檢查與更新預覽

[更新工具](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#upgrading-existing-users)會檢查服務與附加元件是否有新版，能先預覽會改動的項目，正式更新時替被取代的檔案留備份。若只有部分功能消失，先檢查兩端版本是否一致。更新後需重啟 AI 客戶端和 Blender，才能確認載入的是新版本。

## 04. 實際應用情境

1. **街景鏡位比較。** 以方塊代表建築，圓柱代表樹木，做出路面和二樓兩個候選視點。先看招牌與路口有沒有被遮住，再決定哪一側值得補細節。
2. **商品展示試燈。** 固定相機、背景和主體比例，只移動主燈。輸出三張預覽，對照瓶身反光是否擋住標籤，選好燈位再精修材質。
3. **動畫前期剪輯。** 留下全景、中景與特寫，把少量預覽影格放進時間軸，檢查轉場和動作連續性。攝影機路徑若穿進牆面，先改草模，省下重新算圖的時間。
4. **建立遊戲道具清單。** 從 Poly Pizza 找幾件符合風格的低面數家具，先匯入其中一件核對高度、朝向和署名資料，再決定是否整批替換草模。

## 05. 安裝與使用方式

**初次設定。** Windows 使用者先安裝 Blender 與 uv。已有 uv 時，可依[作者快速設定](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#quickstart)使用 `uvx mcp-for-blender setup`，選擇要設定的 AI 客戶端。此步會寫入客戶端設定、安裝並啟用附加元件。已有連線可跳過，亦可依文件分別設定兩端。

**確認連線。** 完整重啟客戶端，開啟 Blender，在 3D 視窗按 `N`，從 MCP for Blender 分頁確認服務已啟動。若找不到 uvx，先檢查圖形介面能否取得它的安裝路徑。測試期間只讓一個客戶端控制場景。

**建議首次驗收**

1. 開新的一般場景並另存測試副本，保留預設方塊、相機與燈光。關閉不打算使用的外部生成和雲端算圖服務。
2. 請助理「只列出場景物件名稱和位置，先不要修改」。對照 Blender 的物件清單。
3. 再請它「只複製方塊一次，將副本命名為 TestCube，沿 X 軸正向移動 3 公尺，保留原方塊、相機和燈光」。
4. 檢查物件總數只增加一個，重新讀取位置與尺寸，對照 Blender 面板及俯視圖。若誤改其他物件，回到測試副本，先縮小操作範圍。

```mermaid
flowchart LR
    A[另存測試場景] --> B[讓 Codex 先盤點]
    B --> C[指定可變動的物件]
    C --> D[在 Blender 檢查結果]
    D --> E{符合需求嗎}
    E -->|是| F[另存新版本]
    E -->|否| G[回到副本並縮小任務]
    G --> C
```

## 06. 替代方案比較

| 選擇 | 何時最合適 | 主要取捨 |
|---|---|---|
| 直接在 Blender 輸入數值 | 已知道單一物件要移動多少 | 最直接，重複排列大量物件較費工 |
| 提供去識別的截圖給 AI | 只想獲得構圖和光線建議 | 不必連接工作檔，但無法從截圖核對場景精確尺寸 |
| MCP for Blender 一般連線 | 反覆搭景、改材質、試鏡位 | 物件仍可編輯，要核對實際變更 |
| 加裝專案的 Codex 外掛 | 經常需要在對話中指認物件和挑素材 | 可用即時視窗與縮圖，額外維護外掛設定 |

## 07. 綜合評價

**值得優先測試基本連線和小場景操作。** 最大優點是能把構圖想法落在同一份可繼續修改的 3D 場景，並用多角度畫面回看。對經常做動畫分鏡、場景草稿和商品試燈的人，這比一次產出精細圖像更容易反覆調整。

限制在於兩端設定、操作權限，以及外部生成服務的成本與資料傳送。工具可在 Blender 中執行 Python，即使有安全模式也應保留副本。角色表演、動作節奏和成品美術仍需人工審看。若只偶爾調色或換一個鏡位，手動操作較省事。本次以文件查核為限，未安裝、連線或啟動付費工作。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **91** | **100** |

分數按本篇使用情境與公開文件估計，未做效能測試。

</details>

**官方資料**　[查核版 README](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md) · [功能清單與外部服務](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#capabilities) · [附加元件安裝](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#installing-the-blender-addon) · [使用資料設定](https://github.com/ahujasid/mcp-for-blender/blob/4cae3ff6fd797c89a04a954a27f837d7dbcebc78/README.md#telemetry-control) · [PyPI 2.6.7](https://pypi.org/project/mcp-for-blender/2.6.7/)

查核於 2026-12-17 · [專案快照 4cae3ff](https://github.com/ahujasid/mcp-for-blender/tree/4cae3ff6fd797c89a04a954a27f837d7dbcebc78) · [返回分類清單](../README.md)
