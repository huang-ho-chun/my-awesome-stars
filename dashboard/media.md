# 影片、音訊與內容生成｜30 個專案

[回收藏首頁](../README.md) · [學習資源](learning.md) · [AI Agent 與大模型](ai.md) · [設計與可視化](design.md) · [RAG 與知識管理](rag.md) · [開發工具與效率](dev.md)

2026-12-20 依官方文件整理 28 款工具的 295 項功能，另有兩份合集，逐項介紹 320 款音效與 15 支動態設計範例。P1 表示建議優先試用。評分依個人用途、操作門檻和維護成本估計，未安裝、實測或逐一播放素材。

**優先試用清單**　[VidBee](../research-notes/nexmoe--VidBee.md)（96）、[Concat](../research-notes/jub0t--Concat.md)（93）、[yt-dlp](../research-notes/yt-dlp--yt-dlp.md)（93）、[Earshot](../research-notes/Leonxlnx--earshot.md)（92）、[VoiceStudio](../research-notes/debpalash--VoiceStudio.md)（92）、[HyperFrames](../research-notes/heygen-com--hyperframes.md)（90）

## 先選一個小任務

| 這次想完成什麼 | 從哪裡開始 | 怎麼判斷值得留下 |
|---|---|---|
| 把訪談整理成可查原句的筆記 | [yt-dlp](../research-notes/yt-dlp--yt-dlp.md)、[VidBee](../research-notes/nexmoe--VidBee.md) | 先查現成字幕。只有音檔時用本機轉錄，匯出 Markdown，再抽查兩位講者交換發言的地方能否回到原音。 |
| 精剪自己的生活紀錄 | [Concat](../research-notes/jub0t--Concat.md) | 用三段影片、兩張字卡和一段旁白做 30 秒樣片。重開專案微調中間一刀，檢查後段字幕有沒有跑掉。 |
| 從長演講找出可以獨立看的片段 | [AutoClip](../research-notes/zhouxiaoka--autoclip.md) | 抽三段自動推薦，回聽前後各十秒，檢查是否漏掉提問、否定或適用條件。 |
| 替教學錄影補提示音 | [SFX Kit 1.0.0](../research-notes/wyzowl--sfx-kit.md) | 挑一個按鍵和一次換頁。用畫面時間減掉音效同步點，對齊後再開旁白確認字音清晰。 |
| 為同一系列影片設計片頭 | [15 Motion Design Styles](../research-notes/Vincentwei1021--mg-styles-15.md)、[HyperFrames](../research-notes/heygen-com--hyperframes.md) | 選兩種動態風格，換成相同繁中標題。拿手機看一次，選字體清楚又能在轉場前讀完的版本。 |
| 把三張插畫做成會翻頁的小書 | [story-to-handdrawn-video](../research-notes/gnipbao--story-to-handdrawn-video.md) | 先看低解析度預覽，確認頁序和字形，再把靜音影片交給剪輯器配音。 |
| 從一篇文章安排解說短片 | [OpenMontage](../research-notes/calesthio--OpenMontage.md) | 先確認三場分鏡和素材來源，記錄換一個鏡頭花多少時間與額度。 |
| 用英文影片練聽說 | [DashPlayer](../research-notes/solidSpoon--DashPlayer.md)、[Echo Loop](../research-notes/echo-loop--Echo-Loop.md) | 桌機用快捷鍵重聽，手機練復述。隔天關掉字幕，看看能否自己說出三句重點。 |
| 看日文講座時即時讀繁中字幕 | [Translation Gateway](../research-notes/rictirse--TranslationGateway.md) | 用 PotPlayer 播一段人名反覆出現的內容，記錄字幕延遲，加入術語後再核對後段譯名。 |
| 幫自己的歌做逐句動畫 | [mv-director](../research-notes/Yari-tuber--mv-director.md) | 先用帶時間的 LRC 和一段副歌，檢查重拍、字詞亮起和畫面切換能否對上。 |
| 研究自己舊片的剪輯節奏 | [ReelMimic](../research-notes/edenfunf--reelmimic.md)、[Earshot](../research-notes/Leonxlnx--earshot.md) | 手動標出三次轉場和音效，對照工具列出的鏡頭長度及聲音事件，決定哪些節奏適合下一支短片。 |
| 長篇小說寫作或翻譯 | [小說工作台 Novel Studio](../research-notes/yamasoo--novel-studio.md)、[Wenyi](../research-notes/BigDawnGhost--wenyi.md) | 創作時檢查人物設定與伏筆，翻譯時檢查跨章的同名人物、代詞和術語。 |

**使用 Windows 時先確認環境。** [Phasyn Studio](../research-notes/phasyn--phasyn-studio.md) 官方要求 Linux、NVIDIA 顯示卡和支援 CUDA 13.0 的驅動程式。只想剪現有素材時，可先試下面的桌面剪輯器。

## 剪輯工具怎麼選

已有明確切點可先看 [Concat](../research-notes/jub0t--Concat.md)，需要找精華可看 [AutoClip](../research-notes/zhouxiaoka--autoclip.md)。[OpenCut](../research-notes/OpenCut-app--OpenCut.md) 的主專案正在重寫，想立即試剪可先看筆記中的 Classic 入口。另有[先前的三款剪輯工具比較](../research-notes/comparison--AutoClip-vs-Concat-vs-OpenCut.md)，保留原查核日期，不另計為收藏。

## 依用途查找

同一專案只列一次。點工具的功能數可直接進入詳細介紹，合集可逐項查看原始資源。

### 寫作與翻譯

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [小說工作台 Novel Studio](../research-notes/yamasoo--novel-studio.md) | 從章綱到定稿管理長篇故事與伏筆 | [16 項](../research-notes/yamasoo--novel-studio.md#03-功能詳細介紹) | P2 · 88 |
| [Translation Gateway](../research-notes/rictirse--TranslationGateway.md) | 在 PotPlayer 播放直播與影片時校正及翻譯字幕 | [11 項](../research-notes/rictirse--TranslationGateway.md#03-功能詳細介紹) | P2 · 85 |
| [Chinese Novelist Skill](../research-notes/PenglongHuang--chinese-novelist-skill.md) | 規劃中文小說，按章續寫並核對人物與伏筆 | [7 項](../research-notes/PenglongHuang--chinese-novelist-skill.md#03-功能詳細介紹) | P3 · 75 |
| [Wenyi](../research-notes/BigDawnGhost--wenyi.md) | 整本書翻譯時統一用詞，保留逐段校訂紀錄 | [7 項](../research-notes/BigDawnGhost--wenyi.md#03-功能詳細介紹) | P2 · 86 |

### 下載、轉錄與語言練習

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [yt-dlp](../research-notes/yt-dlp--yt-dlp.md) | 先找字幕，再決定要不要保存整支影片 | [48 項](../research-notes/yt-dlp--yt-dlp.md#03-功能詳細介紹) | P1 · 93 |
| [MeTube](../research-notes/alexta69--metube.md) | 用瀏覽器把影片、音訊和字幕排進自架下載佇列 | [8 項](../research-notes/alexta69--metube.md#03-功能詳細介紹) | P2 · 89 |
| [VidBee](../research-notes/nexmoe--VidBee.md) | 從下載佇列一路查到原句，再匯出 Markdown | [9 項](../research-notes/nexmoe--VidBee.md#03-功能詳細介紹) | P1 · 96 |
| [Echo Loop](../research-notes/echo-loop--Echo-Loop.md) | 把手機裡的訪談變成逐句跟讀與復述練習 | [8 項](../research-notes/echo-loop--Echo-Loop.md#03-功能詳細介紹) | P2 · 85 |
| [DashPlayer](../research-notes/solidSpoon--DashPlayer.md) | 用鍵盤重聽英文單句，把生詞連同影片片段一起複習 | [9 項](../research-notes/solidSpoon--DashPlayer.md#03-功能詳細介紹) | P2 · 88 |

### 剪輯與後製

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [AutoClip](../research-notes/zhouxiaoka--autoclip.md) | 從訪談和直播回放挑精華，調整直式構圖與雙語字幕 | [8 項](../research-notes/zhouxiaoka--autoclip.md#03-功能詳細介紹) | P2 · 87 |
| [Concat](../research-notes/jub0t--Concat.md) | 本機多軌剪輯、分離人聲和校正字幕，輸出無浮水印影片 | [11 項](../research-notes/jub0t--Concat.md#03-功能詳細介紹) | P1 · 93 |
| [OpenCut](../research-notes/OpenCut-app--OpenCut.md) | 分辨現在能用的 Classic 與仍在重寫的跨平台剪輯器 | [5 項](../research-notes/OpenCut-app--OpenCut.md#03-功能詳細介紹) | P4 · 62 |
| [Openjutsu](../research-notes/D3voz--openjutsu.md) | 保留影片動作與原音，局部替換物件及背景 | [13 項](../research-notes/D3voz--openjutsu.md#03-功能詳細介紹) | P3 · 76 |
| [ReelMimic](../research-notes/edenfunf--reelmimic.md) | 從參考片拆解剪接節奏並製作原創二維動畫 | [9 項](../research-notes/edenfunf--reelmimic.md#03-功能詳細介紹) | P2 · 85 |

### 音效、聲音分析與配音

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [SFX Kit 1.0.0](../research-notes/wyzowl--sfx-kit.md) | 28 類、320 款剪輯音效 | 320 項 | 按需查閱 |
| [Earshot](../research-notes/Leonxlnx--earshot.md) | 用文字做音效，量測響度並核對聲畫時機 | [15 項](../research-notes/Leonxlnx--earshot.md#03-功能詳細介紹) | P1 · 92 |
| [VoiceStudio](../research-notes/debpalash--VoiceStudio.md) | 在 Windows 本機試錄旁白、轉錄訪談與製作多語配音 | [10 項](../research-notes/debpalash--VoiceStudio.md#03-功能詳細介紹) | P1 · 92 |

### 動態設計與分鏡

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [Claude Animation Base](../research-notes/JohnHeibel--ClaudeAnimationBase.md) | 以手繪角色範例規劃分鏡並輸出動畫短片 | [7 項](../research-notes/JohnHeibel--ClaudeAnimationBase.md#03-功能詳細介紹) | P3 · 78 |
| [15 Motion Design Styles](../research-notes/Vincentwei1021--mg-styles-15.md) | 15 支十秒動態設計範例與提示詞 | 15 項 | 按需查閱 |
| [video-shotcraft](../research-notes/Vincentwei1021--video-shotcraft.md) | 用真實產品截圖製作可再編輯的功能宣傳片 | [9 項](../research-notes/Vincentwei1021--video-shotcraft.md#03-功能詳細介紹) | P2 · 86 |
| [HyperFrames](../research-notes/heygen-com--hyperframes.md) | 用網頁版面製作可反覆修改的動畫與影片 | [11 項](../research-notes/heygen-com--hyperframes.md#03-功能詳細介紹) | P1 · 90 |
| [Lemo-Opuscar](../research-notes/lemomo-ai--lemo-opuscar.md) | 從 99 種影片風格挑選範例，建立能重用的個人片型 | [9 項](../research-notes/lemomo-ai--lemo-opuscar.md#03-功能詳細介紹) | P2 · 83 |
| [Animate](../research-notes/cth9191--animate.md) | 先確認故事、風格與分鏡，再輸出多比例動畫 | [9 項](../research-notes/cth9191--animate.md#03-功能詳細介紹) | P2 · 84 |
| [Huashu Art Motion](../research-notes/alchaincyf--huashu-art-motion.md) | 先定一張畫面，再按旁白與節拍製作解說動畫 | [8 項](../research-notes/alchaincyf--huashu-art-motion.md#03-功能詳細介紹) | P2 · 86 |
| [story-to-handdrawn-video](../research-notes/gnipbao--story-to-handdrawn-video.md) | 把整頁插畫做成翻書短片，或依序揭示文字與色彩 | [7 項](../research-notes/gnipbao--story-to-handdrawn-video.md#03-功能詳細介紹) | P2 · 86 |

### 影片生成與製作流程

| 專案 | 使用方向 | 功能或資源 | 試用優先度 |
|---|---|---|---|
| [Phasyn Studio](../research-notes/phasyn--phasyn-studio.md) | 在本機生成帶聲音的短鏡頭並剪成影片 | [9 項](../research-notes/phasyn--phasyn-studio.md#03-功能詳細介紹) | P3 · 75 |
| [mv-director](../research-notes/Yari-tuber--mv-director.md) | 依歌曲節拍和逐字歌詞安排動畫分鏡 | [8 項](../research-notes/Yari-tuber--mv-director.md#03-功能詳細介紹) | P2 · 83 |
| [MoneyPrinterTurbo](../research-notes/harry0703--MoneyPrinterTurbo.md) | 從講稿、配音與素材組成橫式或直式短片 | [9 項](../research-notes/harry0703--MoneyPrinterTurbo.md#03-功能詳細介紹) | P2 · 83 |
| [Lanshu Create AI Presenter Video](../research-notes/cclank--lanshu-create-ai-presenter-video.md) | 將核准的講稿與旁白做成口播片或風格化解說影片 | [8 項](../research-notes/cclank--lanshu-create-ai-presenter-video.md#03-功能詳細介紹) | P3 · 76 |
| [OpenMontage](../research-notes/calesthio--OpenMontage.md) | 從參考片規劃分鏡，逐場確認素材再輸出 | [7 項](../research-notes/calesthio--OpenMontage.md#03-功能詳細介紹) | P2 · 81 |
