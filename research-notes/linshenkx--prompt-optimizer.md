---
title: Prompt Optimizer
repository_id: 931352845
repository: linshenkx/prompt-optimizer
category: AI Agent & 大模型
tags:
- 提示詞
- 範本
- 模型比較
- MCP
license: AGPL-3.0
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-18'
feature_count: 26
research_level: A
research_status: completed
last_reviewed: '2026-12-17'
reviewed_commit: 2e134e3aafd3c155be866358d284be8bbbfd87b4
tested: false
score: 87
priority: P2
confidence: 中
---

# Prompt Optimizer｜用相同素材比較兩版提示詞，留下有效的寫法

**87 / 100　·　P2　·　★★★★☆**　 [官方專案](https://github.com/linshenkx/prompt-optimizer) · [回分類導覽](../dashboard/ai.md) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **低**　｜　維護成本 **中**　｜　文件查核可信度 **中**　｜　未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 26 項功能索引</summary>

- [使用者提示詞改寫](#使用者提示詞改寫)
- [系統提示詞設定](#系統提示詞設定)
- [提示詞分析與逐輪修改](#提示詞分析與逐輪修改)
- [變數範本與代入預覽](#變數範本與代入預覽)
- [智慧填入測試資料](#智慧填入測試資料)
- [多輪對話重播](#多輪對話重播)
- [工具呼叫檢查](#工具呼叫檢查)
- [模型連線與自動探索](#模型連線與自動探索)
- [模型參數與預設值](#模型參數與預設值)
- [同模型 A/B 測試](#同模型-ab-測試)
- [單欄評估、跨欄比較與智慧改寫](#單欄評估跨欄比較與智慧改寫)
- [Arena 多模型比較與視覺預覽](#arena-多模型比較與視覺預覽)
- [文字生圖](#文字生圖)
- [單張參考圖修改](#單張參考圖修改)
- [多張參考圖組合](#多張參考圖組合)
- [從圖片還原描述](#從圖片還原描述)
- [參考圖風格學習](#參考圖風格學習)
- [從參考影片分析運鏡](#從參考影片分析運鏡)
- [影片生成與進度追蹤](#影片生成與進度追蹤)
- [自訂優化範本](#自訂優化範本)
- [歷史版本搜尋與復原](#歷史版本搜尋與復原)
- [收藏、範例與分享](#收藏範例與分享)
- [Prompt Garden 匯入](#prompt-garden-匯入)
- [本機備份與儲存空間檢查](#本機備份與儲存空間檢查)
- [雲端備份與跨裝置移轉](#雲端備份與跨裝置移轉)
- [從 AI 助理操作工作區](#從-ai-助理操作工作區)

</details>

## 01. 基本資料

| 項目 | 查核結果 |
|---|---|
| 官方入口與下載 | [線上使用](https://prompt.always200.com/) · [桌面版下載](https://github.com/linshenkx/prompt-optimizer/releases) · [Chrome 擴充功能](https://chromewebstore.google.com/detail/prompt-optimizer/cakkkhboolfnadechdlgdcnjammejlna) · [使用手冊](https://docs.always200.com/en/user/quick-start/) |
| 類型 | 提示詞編輯、模型比較、圖像及影片生成工作區 |
| 平台 | 瀏覽器、Windows、macOS、Linux、Chrome 擴充功能，另可用 Docker、Vercel 或 Cloudflare 自架 |
| 費用 | 軟體開源，未附可直接使用的線上模型。模型服務、影音生成與代管費另計 |
| 中文 | 有[簡體中文說明](https://github.com/linshenkx/prompt-optimizer/blob/2e134e3aafd3c155be866358d284be8bbbfd87b4/README.zh-CN.md)，繁中介面未確認。繁中輸出品質取決於模型 |
| 離線 | 桌面版可連本機模型。全程斷網未驗證，線上模型、雲端備份與網路圖庫需連線 |
| 硬體 | 一般網頁使用未見專用 GPU 要求。桌面版最低記憶體未確認，本機推論另看模型需求 |
| 維護 | 有持續發版的紀錄。[v2.19.0](https://github.com/linshenkx/prompt-optimizer/releases/tag/v2.19.0) 更新比較欄與範本介面，擴充功能可能因商店審核較晚更新 |

## 02. 專案介紹

同一段訪談，一版提示詞寫出流暢的摘要，另一版能分清楚「下週一定交件」和「下週再討論」。如果只比較兩份指令的文字，往往看不出哪一版真的能減少修稿。Prompt Optimizer 可以保留原始指令，讓你固定一份材料和一個模型，直接看修改前後的答案。

最適合用它整理反覆執行的任務，例如每週摘錄文章、把逐字稿整理成 Obsidian 筆記，或讓多個模型依相同規則閱讀工具文件。文字以外，也能調整圖像和影片描述，測試參考素材對輸出的影響。第一次使用只要準備一段公開文字和一個可以連線的模型，先判斷成果是否值得保留，再考慮整理整套範本。

## 03. 功能詳細介紹

### 使用者提示詞改寫

在[基本工作區](https://docs.always200.com/en/user/quick-start/)輸入一個可直接交辦的任務，例如「整理這封信，列出誰該在什麼時候做什麼」。按 Optimize 取得改寫後的指令，檢查日期、收件人和語氣有無變動，再按右側測試，才會看到用這份指令產生的成品。

### 系統提示詞設定

把固定角色、回答原則和不能做的事放在系統提示詞，例如「只引用所附文件，未提及的欄位保留未知」。再提供一份模擬的使用者訊息，看看同一套規則套在教材、工具或訪談上時，是否都能產生合理結果。

### 提示詞分析與逐輪修改

[Analyze](https://docs.always200.com/en/user/testing-evaluation/) 可以在尚未試跑時檢查要求是否互相矛盾。若「摘要不超過一百字」和「每段都要保留引文」難以兼顧，可先決定優先順序，再用 Iterate 只修這一點。改完先複製或保存一版，避免後續要求蓋掉原來有效的寫法。

### 變數範本與代入預覽

在[變數工作區](https://docs.always200.com/en/advanced/variables/)固定指令，把文章、讀者、長度等設成每次替換的欄位。先看代入後的完整文字，再用相同欄位值比較各版本。常用設定可跨任務重用，僅適用本次對話的資料則放在該對話內，避免誤用上一次的內容。

### 智慧填入測試資料

[智慧填值](https://docs.always200.com/en/auxiliary/smart-fill/)可單獨補一個變數，或依已填內容產生多個欄位的候選值。製作訪談範本時，可以先指定產業，再讓模型補一組虛構的受訪者與背景。預覽後才採用，這些模擬值不能當成真實資料。

### 多輪對話重播

[對話工作區](https://docs.always200.com/en/advanced/context/)可建立或匯入多輪訊息，只選其中一段系統或使用者指令修改。測試時會帶著其他訊息、變數和工具定義，執行整段對話。適合查出哪一輪追問讓模型開始漏掉時間碼，或把原本的待辦事項誤列為已完成。

### 工具呼叫檢查

在對話裡加入[工具定義](https://docs.always200.com/en/advanced/tools/)，查看模型有沒有選對工具，以及傳出的參數是否包含日期、檔名等必要資訊。這個畫面用來核對模型提出的呼叫，沒有替你查詢真實資料庫或執行外部操作。

### 模型連線與自動探索

[模型管理](https://docs.always200.com/en/basic/models/)可保存多個帳號或服務端點、測試連線，再選擇各工作區要用的模型。桌面版可尋找執行中的 Ollama、llama.cpp 等服務，LM Studio 也能用相容端點連接。官方另列 ChatGPT 訂閱和 Chrome 內建 AI 選項，實際可用性需看帳號與瀏覽器。

### 模型參數與預設值

[參數選單](https://docs.always200.com/en/basic/model-parameters/)讓每個比較欄沿用連線預設值，也能只在一欄覆寫。依供應商支援程度，可調整溫度、推理強度或思考預算。想知道提高推理強度有沒有幫助，就固定模型、提示詞及輸入，只改這一項。

### 同模型 A/B 測試

左欄選原始版本，右欄選編輯中的草稿或舊版本，按 Test All 同時取得結果。兩欄比較前後差異，第三欄可加入已知表現好的範例，第四欄可重跑相同條件。若同一設定兩次答案就差很多，先增加測試次數再決定是否改版。

### 單欄評估、跨欄比較與智慧改寫

單欄評估會對照任務與實際輸出，跨欄評估則找出版本差異。可先寫下最關心的錯誤，例如「額外加入沒有來源的建議」，讓評估聚焦於此。選擇有用的建議套回草稿，再重測。舊評估若已失效，不能拿來替新版本背書。

### Arena 多模型比較與視覺預覽

[Arena](https://docs.always200.com/en/advanced/arena/)讓多個模型處理同一份材料，也能測同一模型的不同設定。除了並列文字和圖像，還能預覽 HTML 或 SVG。例如要求各模型畫一張流程圖，直接比較標籤是否重疊、箭頭方向是否正確，再決定哪個模型適合後續工作。

### 文字生圖

在[文字生圖工作區](https://docs.always200.com/en/image/text2image-workspace/)先用文字模型修整構圖、光線及主體描述，再選圖像模型試畫。固定比例和模型，只比較描述方式，較容易看出哪個詞改變了前景位置。滿意的結果可預覽、下載或作為往後的範例。

### 單張參考圖修改

[圖生圖](https://docs.always200.com/en/image/image2image-workspace/)可固定一張輸入照片，比較不同編輯要求。例如對同一張展台照分別要求「換成白色背景」及「保留接觸陰影並換成白色背景」，檢查主體邊緣和產品字樣是否也被改掉。

### 多張參考圖組合

[多圖模式](https://docs.always200.com/en/image/multiimage-workspace/)會用圖片順序區分每張圖的用途。可把第一張指定為主體，第二張當構圖，第三張當配色。比較兩版描述時應保持排序一致，否則很難判斷模型究竟是讀錯說明，還是拿錯參考圖。

### 從圖片還原描述

[Replicate](https://docs.always200.com/en/auxiliary/replicate/)會從參考圖分析主體、構圖、色彩與風格，整理成可修改的文字及變數。適合把自己的舊作品整理成可重複使用的描述。產生的文字是視覺推測，無法還原當初實際輸入的原句。

### 參考圖風格學習

[Style Learning](https://docs.always200.com/en/auxiliary/style-learn/)以手上已有的提示詞為起點，取用另一張圖的色調、構圖或筆觸特徵。例如沿用自製海報的暖色和紙張質感，讓新海報換成不同主題。需要先有文字內容，才能分清楚要保留什麼。

### 從參考影片分析運鏡

[影片工作區](https://docs.always200.com/en/video/video-workspace/)可以限定一小段起訖時間，請影片理解模型分析節奏和移動方式，也能抽取關鍵畫面交給視覺模型解讀。前者適合觀察移動時機，後者可整理各鏡頭的構圖。分析完成後仍能替換主體再改寫。

### 影片生成與進度追蹤

依模型能力選擇文字生影片、指定首尾畫面或依序放入多張參考圖。可分欄調整秒數、比例、解析度及音訊，提交前查看估計費用，之後並排追蹤排隊和完成狀態。網頁版與桌面版可送出生成工作，Chrome 擴充功能僅能改寫影片提示詞。

### 自訂優化範本

[範本管理](https://docs.always200.com/en/basic/templates/)控制工具如何改寫你的指令。可以複製內建範本、切換內建範本語言，再加入「保留台灣用語」等要求。單段範本適合簡單規則，進階範本可拆成不同角色的訊息，加入實際示範。

### 歷史版本搜尋與復原

[歷史紀錄](https://docs.always200.com/en/basic/history/)會保存原稿、各次已存修訂、使用的模型與修改說明。透過文字或備註找回舊版本，就能重新放進工作區驗證。尚未儲存的手動修改及分析建議不一定會出現在歷史中。

### 收藏、範例與分享

[收藏管理](https://docs.always200.com/en/basic/favorites/)可依標籤與分類整理成熟範本，加上封面、測過的參數、變數值或參考圖。下次套用就能重建同一案例。分享前可只匯出選定的收藏，支援 ZIP、JSON、HTML 或 PNG，先確認附帶素材可公開。

### Prompt Garden 匯入

從 [Prompt Garden](https://garden.always200.com/) 複製[匯入碼](https://docs.always200.com/en/basic/prompt-garden/)後，可直接套用指定範例，或存成可重用的收藏。收藏會記住來源，日後再次匯入同一代碼可更新原項目，避免存下多份名稱相近的副本。

### 本機備份與儲存空間檢查

[資料管理](https://docs.always200.com/en/basic/data/)可以查看各類資料占用的容量，桌面版還能開啟資料目錄。整份備份包含模型設定、範本、歷史、收藏及相關圖片，還原時可選擇項目。備份可能含有金鑰，不適合直接當成範本包分享。

### 雲端備份與跨裝置移轉

支援 Google Drive、Cloudflare R2、相容 S3 的儲存空間及 WebDAV。可以從備份產生匯入碼或 QR Code，在新裝置還原。這適合換電腦或保留異地副本，多人同時編輯時仍需自行管理版本。

### 從 AI 助理操作工作區

透過[官方 MCP 連線](https://docs.always200.com/en/user/mcp-server/)，Codex、Claude Desktop 或 Cursor 可以沿用已設定的模型、歷史與收藏，代為比較、評估及儲存。新版服務要求 Node.js 24、25 或 26，網頁工作區需先授權連線。建議先只讀取和比較，確認後再保存。

## 04. 實際應用情境

1. **訪談轉 Obsidian 筆記。** 對照原版和新增「沒有明確承諾就標為未決」的新版，核對兩個關鍵時間碼，避免把可能合作誤寫成已排定的行動。
2. **檢查 GitHub 收藏研究範本。** 各拿一篇轉檔工具與純教材的介紹測試。若模型替教材捏造硬體需求，或把未提到的 Windows 相容性填成支援，退回重改。
3. **挑選圖解模型。** 將同一份流程說明交給 Arena 各欄，預覽 SVG，按可讀性、箭頭正確率與修訂次數選擇，省去一張張複製到外部工具檢視。
4. **規劃短片鏡頭。** 取自己拍攝的幾秒素材分析運鏡，固定首尾畫面，先低成本測試兩版移動指令。確認鏡頭路徑符合預期，再考慮較高解析度。

## 05. 安裝與使用方式

| 選擇 | 第一次操作與限制 |
|---|---|
| [網頁版](https://prompt.always200.com/) | 免安裝，應用資料留在該瀏覽器，模型請求仍送至指定服務。清除網站資料前先匯出 |
| [桌面版](https://docs.always200.com/en/deployment/desktop/) | Windows 下載 .exe，macOS 取 .dmg，Linux 可用 .AppImage。本機模型或服務拒絕瀏覽器連線時優先選它 |
| [Chrome 擴充功能](https://chromewebstore.google.com/detail/prompt-optimizer/cakkkhboolfnadechdlgdcnjammejlna) | 從工具列開啟獨立分頁，資料與一般網頁分開。它不會直接替換其他網站輸入框的內容 |
| [自行部署](https://github.com/linshenkx/prompt-optimizer/blob/2e134e3aafd3c155be866358d284be8bbbfd87b4/README.md#quick-start) | Docker 可供本機使用，Vercel、Cloudflare 適合自行管理網址。先設存取限制，勿將私有金鑰寫入公開前端 |

**第一次測試可在網頁完成。**

1. 開啟 Model Connections → Text → Add Connection，設定一個可用模型，測試成功後建立並啟用。若走 API，先確認供應商的 API 額度，不能直接由聊天訂閱推定。
2. 選 Basic → User Prompt Optimization，貼上不含私人資料的公開訪談摘要指令。先標出兩項必留事實和一項未決提案。
3. 選取文字模型，按 Optimize。保留原稿和改寫稿，在右側用相同模型及輸入各跑一次，核對事實、時間碼和提案狀態。
4. 用兩份未參與修改的新材料複驗。兩份都保留要點、正確區分已決與未決事項，且人工修稿次數下降，才把新版加入收藏。若品質持平，沿用舊版即可。

## 06. 替代方案比較

| 選擇 | 最適合的工作 | 主要取捨 |
|---|---|---|
| Markdown 筆記＋既有 AI 對話 | 偶爾使用少量提示詞 | 無額外設定，版本與測試結果要手動對照 |
| [ChatGPT 專案](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) | 固定一批檔案和指令持續討論 | 保留工作脈絡方便，跨供應商比較要另找工具 |
| Prompt Optimizer | 大量重用範本、比較模型、保存測試範例 | 能控制比較條件，但要維護連線、資料與模型用量 |

## 07. 綜合評價

**值得先試網頁版。** 最大優點是把改寫、測試和保留範例放在一起，能用實際答案判斷一條新規則值不值得留。經常整理筆記、評估模型或反覆修改影音描述的人最容易受益。

主要限制是每輪改寫、多欄比較和評估都可能增加模型費用。不同平台的資料也要另外搬移。若只是偶爾潤飾一句話，現有對話加 Markdown 就夠用。本篇依文件整理，未安裝、未送出模型請求，也未測試繁中品質。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

分數按本篇使用情境與公開文件估計，未做效能測試。

</details>

**官方資料**　[查核版 README](https://github.com/linshenkx/prompt-optimizer/blob/2e134e3aafd3c155be866358d284be8bbbfd87b4/README.md) · [新手教學](https://docs.always200.com/en/user/quick-start/) · [測試與評估](https://docs.always200.com/en/user/testing-evaluation/) · [影片工作區](https://docs.always200.com/en/video/video-workspace/) · [備份與還原](https://docs.always200.com/en/basic/data/) · [MCP 指南](https://docs.always200.com/en/user/mcp-server/)

查核於 2026-12-17 · [專案快照 2e134e3](https://github.com/linshenkx/prompt-optimizer/tree/2e134e3aafd3c155be866358d284be8bbbfd87b4) · [返回分類清單](../README.md)
