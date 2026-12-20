# AI Agent 與大模型｜76 個專案

[回收藏首頁](../README.md) · [學習資源與教程](learning.md) · 文件查核於 2026-12-17 至 2026-12-20

想從自己的收藏開始試，可以先拿五筆知道答案的資料測一次匯出，再把其中一篇交給工具改寫。前者容易看出有沒有漏資料，後者能檢查改寫時是否保留原意。以下的分數依使用情境與文件估計，未安裝軟體或執行範例。

## 依工作挑選第一次實測

| 手上的工作 | 先看 | 怎樣算有幫助 |
|---|---|---|
| 每週整理網路收藏 | [OpenCLI](../research-notes/jackwener--OpenCLI.md)、[Agent Reach](../research-notes/Panniantong--Agent-Reach.md) | 匯出五筆，核對網址、日期和內文。確認空結果與讀取失敗能分辨。 |
| 校訂繁中筆記 | [zh-tw-humanizer](../research-notes/acchuang--zh-tw-humanizer.md)、[Formosa Humanizer](../research-notes/nagameTW--formosa-humanizer.md) | 在同一段放入日期、引文與「尚未發布」，看能否改順語氣並保留限定詞。 |
| 查大量測試紀錄 | [Context Mode](../research-notes/mksglu--context-mode.md)、[Headroom](../research-notes/headroomlabs-ai--headroom.md) | 混入一個已知錯誤，縮短輸出後仍能找到最早發生時間與原始行。 |
| 畫出一套整理流程 | [Archify](../research-notes/tt-a1i--archify.md)、[Effective HTML](../research-notes/plannotator--effective-html.md) | 用一次失敗案例驗收，能指出資料在哪一步中斷、從哪裡重跑。 |
| 整理訪談與課程 | [VibeVoice](../research-notes/microsoft--VibeVoice.md)、[Claude Video](../research-notes/bradautomates--claude-video.md) | 回聽三個時間點，核對講者、字幕和畫面各自提供了什麼證據。 |
| 盤點技能 | [Codex Skill Stats & Dashboard](../research-notes/tonywei49--codex-skill-dashboard.md) | 分別提及技能名稱和實際讀取說明，確認事件紀錄能反映差異。 |
| 評估本機模型 | [llmfit](../research-notes/AlexsJones--llmfit.md) | 先做硬體估算，下載前再確認模型大小、可用記憶體與執行後端。 |

## 收錄範圍

- 69 篇工具類筆記，共 547 個功能與狀態小節。[BettaFish](../research-notes/666ghj--BettaFish.md) 目前僅剩重構公告，舊版用途已分開標示。
- 6 篇合集，共 389 個目錄項目。[CL4R1T4S](../research-notes/elder-plinius--CL4R1T4S.md) 依 26 個目錄介紹，另列 80 份檔案連結，未核實個別檔案的真實性。
- [Agentic RAG for Dummies](../research-notes/GiovanniPasq--agentic-rag-for-dummies.md) 按 11 堂課與 3 份補充教材編排。
- [Prompt Optimizer](../research-notes/linshenkx--prompt-optimizer.md) 沿用同版本試稿。[Dashi PPT](../research-notes/chuspeeism--dashi-ppt-skill.md) 和 [Holo Card Studio](../research-notes/EverettFish--holo-card-studio.md) 與其他分類共用筆記。

[框架與引擎](#框架與引擎) · [Agent 工具](#agent-工具) · [多模態](#多模態) · [Agent Skills](#agent-skills) · [其他 Agent 相關](#其他-agent-相關)

## 框架與引擎

| 專案 | 用途 | 收錄範圍 | 實測優先級 |
|---|---|---|---|
| [3DCodeVerse](../research-notes/gaoypeng--3dcodeverse.md) | 讓代理製作並檢查可編輯的 3D 作品 | [8 項功能](../research-notes/gaoypeng--3dcodeverse.md#03-功能詳細介紹) | 77 · P3 |
| [Harness²](../research-notes/google-research--harness2.md) | 用任務結果決定代理的工作方式 | [8 項功能](../research-notes/google-research--harness2.md#03-功能詳細介紹) | 59 · P5 |
| [Langflow](../research-notes/langflow-ai--langflow.md) | 把文件問答和多步任務畫成流程 | [8 項功能](../research-notes/langflow-ai--langflow.md#03-功能詳細介紹) | 84 · P2 |
| [DSPy](../research-notes/stanfordnlp--dspy.md) | 用一組已知答案改善模型輸出 | [7 項功能](../research-notes/stanfordnlp--dspy.md#03-功能詳細介紹) | 66 · P4 |
| [SkillOpt](../research-notes/microsoft--SkillOpt.md) | 讓技能指引從失敗案例中改善 | [8 項功能](../research-notes/microsoft--SkillOpt.md#03-功能詳細介紹) | 77 · P3 |
| [RRSI](../research-notes/google-research--rrsi.md) | 檢查代理改進能否用在陌生任務 | [7 項功能](../research-notes/google-research--rrsi.md#03-功能詳細介紹) | 54 · P5 |
| [OpenMAIC](../research-notes/THU-MAIC--OpenMAIC.md) | 把現有教材變成可問答的互動課堂 | [9 項功能](../research-notes/THU-MAIC--OpenMAIC.md#03-功能詳細介紹) | 82 · P2 |
| [Hermes Agent](../research-notes/NousResearch--hermes-agent.md) | 能延續對話並定期執行工作的個人助理 | [11 項功能](../research-notes/NousResearch--hermes-agent.md#03-功能詳細介紹) | 80 · P2 |
| [Hermes One](../research-notes/fathah--hermes-desktop.md) | 用桌面介面管理 Hermes Agent | [10 項功能](../research-notes/fathah--hermes-desktop.md#03-功能詳細介紹) | 74 · P3 |

## Agent 工具

| 專案 | 用途 | 收錄範圍 | 實測優先級 |
|---|---|---|---|
| [Prompt Optimizer](../research-notes/linshenkx--prompt-optimizer.md) | 用相同素材比較兩版提示詞，留下有效的寫法 | [26 項功能](../research-notes/linshenkx--prompt-optimizer.md#03-功能詳細介紹) | 87 · P2 |
| [CLI-Anything](../research-notes/HKUDS--CLI-Anything.md) | 把重複的桌面操作變成可重跑的指令 | [7 項功能](../research-notes/HKUDS--CLI-Anything.md#03-功能詳細介紹) | 83 · P2 |
| [Agency Agents](../research-notes/msitarzewski--agency-agents.md) | 按部門查工作角色、交付物與適用時機 | 283 個角色 | — |
| [Context Mode](../research-notes/mksglu--context-mode.md) | 讓代理從長日誌取回相關片段 | [9 項功能](../research-notes/mksglu--context-mode.md#03-功能詳細介紹) | 92 · P1 |
| [Codex Skill Stats & Dashboard](../research-notes/tonywei49--codex-skill-dashboard.md) | 查明哪些技能真的有讀取紀錄 | [8 項功能](../research-notes/tonywei49--codex-skill-dashboard.md#03-功能詳細介紹) | 89 · P2 |
| [i-have-adhd](../research-notes/ayghri--i-have-adhd.md) | 讓助理先說下一步，減少閱讀負擔 | [6 項功能](../research-notes/ayghri--i-have-adhd.md#03-功能詳細介紹) | 83 · P2 |
| [GitNexus](../research-notes/abhigyanpatwari--GitNexus.md) | 從一個功能找出可能受影響的地方 | [9 項功能](../research-notes/abhigyanpatwari--GitNexus.md#03-功能詳細介紹) | 69 · P4 |
| [Agent Reach](../research-notes/Panniantong--Agent-Reach.md) | 用一個入口讀取不同網站的公開材料 | [10 項功能](../research-notes/Panniantong--Agent-Reach.md#03-功能詳細介紹) | 89 · P2 |
| [OpenCLI](../research-notes/jackwener--OpenCLI.md) | 把常用網站操作整理成可核對的批次結果 | [10 項功能](../research-notes/jackwener--OpenCLI.md#03-功能詳細介紹) | 94 · P1 |
| [CodeGraph](../research-notes/colbymchenry--codegraph.md) | 查詢專案內的相依關係與測試範圍 | [9 項功能](../research-notes/colbymchenry--codegraph.md#03-功能詳細介紹) | 73 · P3 |
| [Context Hub](../research-notes/andrewyng--context-hub.md) | 讓助理先查版本化的 API 用法 | [5 項功能](../research-notes/andrewyng--context-hub.md#03-功能詳細介紹) | 77 · P3 |
| [SimpleMem](../research-notes/aiming-lab--SimpleMem.md) | 從分散對話找回決定和時間線 | [8 項功能](../research-notes/aiming-lab--SimpleMem.md#03-功能詳細介紹) | 73 · P3 |

## 多模態

| 專案 | 用途 | 收錄範圍 | 實測優先級 |
|---|---|---|---|
| [VLX-Flow](../research-notes/om-ai-lab--VLX-Flow.md) | 讓影片在指定事件出現時回應 | [6 項功能](../research-notes/om-ai-lab--VLX-Flow.md#03-功能詳細介紹) | 67 · P4 |
| [JoyAI-Image](../research-notes/jd-opensource--JoyAI-Image.md) | 用文字控制畫面中的物件和鏡位 | [8 項功能](../research-notes/jd-opensource--JoyAI-Image.md#03-功能詳細介紹) | 68 · P4 |
| [CosyVoice](../research-notes/QwenAudio--CosyVoice.md) | 替雙語教材製作可調發音的語音 | [7 項功能](../research-notes/QwenAudio--CosyVoice.md#03-功能詳細介紹) | 72 · P3 |
| [Seedance 2.0 Skill](../research-notes/Emily2040--seedance-2.0.md) | 把影片構想整理成分鏡和重拍指令 | [8 項功能](../research-notes/Emily2040--seedance-2.0.md#03-功能詳細介紹) | 85 · P2 |
| [Claude Video](../research-notes/bradautomates--claude-video.md) | 用字幕與抽樣畫面回查教學影片 | [9 項功能](../research-notes/bradautomates--claude-video.md#03-功能詳細介紹) | 89 · P2 |
| [Book to Skill](../research-notes/virgiliojr94--book-to-skill.md) | 把常查的書和手冊變成可按章查詢的技能 | [8 項功能](../research-notes/virgiliojr94--book-to-skill.md#03-功能詳細介紹) | 87 · P2 |
| [VoxCPM](../research-notes/OpenBMB--VoxCPM.md) | 替短片試配不同語氣的旁白 | [8 項功能](../research-notes/OpenBMB--VoxCPM.md#03-功能詳細介紹) | 82 · P2 |
| [VibeVoice](../research-notes/microsoft--VibeVoice.md) | 從訪談錄音找回誰在什麼時間說了什麼 | [9 項功能](../research-notes/microsoft--VibeVoice.md#03-功能詳細介紹) | 88 · P2 |

## Agent Skills

| 專案 | 用途 | 收錄範圍 | 實測優先級 |
|---|---|---|---|
| [pstack-claude](../research-notes/michael-denyer--pstack-claude.md) | 讓不同助理執行同一套驗證流程 | [7 項功能](../research-notes/michael-denyer--pstack-claude.md#03-功能詳細介紹) | 79 · P3 |
| [pstack 獨立鏡像](../research-notes/backnotprop--pstack.md) | 按需求挑選調查與驗收技能 | [8 項功能](../research-notes/backnotprop--pstack.md#03-功能詳細介紹) | 81 · P2 |
| [Formosa Humanizer](../research-notes/nagameTW--formosa-humanizer.md) | 校訂台灣用字與中文標點 | [6 項功能](../research-notes/nagameTW--formosa-humanizer.md#03-功能詳細介紹) | 90 · P1 |
| [zh-tw-humanizer](../research-notes/acchuang--zh-tw-humanizer.md) | 繁中改稿後比對數字與引文 | [7 項功能](../research-notes/acchuang--zh-tw-humanizer.md#03-功能詳細介紹) | 93 · P1 |
| [writing-skills.TW](../research-notes/aeopress--writing-skills.TW.md) | 中英潤稿與概念寓言 | [7 項功能](../research-notes/aeopress--writing-skills.TW.md#03-功能詳細介紹) | 83 · P2 |
| [Stop Slop](../research-notes/hardikpandya--stop-slop.md) | 精簡英文公告與冗長開場 | [5 項功能](../research-notes/hardikpandya--stop-slop.md#03-功能詳細介紹) | 75 · P3 |
| [Humanizer](../research-notes/blader--humanizer.md) | 依讀者和作者語氣修訂英文 | [6 項功能](../research-notes/blader--humanizer.md#03-功能詳細介紹) | 84 · P2 |
| [sakurai-skill](../research-notes/kociden--sakurai-skill.md) | 從遊戲設計原則檢查操作手感 | [7 項功能](../research-notes/kociden--sakurai-skill.md#03-功能詳細介紹) | 74 · P3 |
| [Blender Skills](../research-notes/arjun988--blender-skills.md) | 用專門技能安排模型到遊戲匯出 | [10 項功能](../research-notes/arjun988--blender-skills.md#03-功能詳細介紹) | 89 · P2 |
| [Modern Web Guidance](../research-notes/GoogleChrome--modern-web-guidance.md) | 查瀏覽器支援與替代做法 | [7 項功能](../research-notes/GoogleChrome--modern-web-guidance.md#03-功能詳細介紹) | 86 · P2 |
| [geo-sleuth](../research-notes/Oldcircle--geo-sleuth.md) | 比對公開地景與攝影位置 | [7 項功能](../research-notes/Oldcircle--geo-sleuth.md#03-功能詳細介紹) | 68 · P4 |
| [Elephant Goldfish Model](../research-notes/google--elephant-goldfish-model.md) | 以獨立審查補齊規格 | [7 項功能](../research-notes/google--elephant-goldfish-model.md#03-功能詳細介紹) | 82 · P2 |
| [Project Scaffold](../research-notes/kenming--project-scaffold-skill.md) | 先預覽再建立專案文件骨架 | [6 項功能](../research-notes/kenming--project-scaffold-skill.md#03-功能詳細介紹) | 87 · P2 |
| [Archify](../research-notes/tt-a1i--archify.md) | 探索架構圖中的資料流與例外路徑 | [9 項功能](../research-notes/tt-a1i--archify.md#03-功能詳細介紹) | 92 · P1 |
| [Diagram Design](../research-notes/cathrynlavery--diagram-design.md) | 讓同一張圖適合文件與投影 | [8 項功能](../research-notes/cathrynlavery--diagram-design.md#03-功能詳細介紹) | 89 · P2 |
| [Effective HTML](../research-notes/plannotator--effective-html.md) | 把方案說明做成可操作的網頁 | [8 項功能](../research-notes/plannotator--effective-html.md#03-功能詳細介紹) | 92 · P1 |
| [Flint Chart](../research-notes/microsoft--flint-chart.md) | 用欄位意義產生可查讀的圖表 | [8 項功能](../research-notes/microsoft--flint-chart.md#03-功能詳細介紹) | 89 · P2 |
| [Cangjie Skill](../research-notes/kangarooking--cangjie-skill.md) | 把教材裡的方法做成可重複使用的技能 | [6 項功能](../research-notes/kangarooking--cangjie-skill.md#03-功能詳細介紹) | 87 · P2 |
| [Learn from Materials](../research-notes/dmoshehun-prog--learn-from-materials.md) | 把講義整理成有原文依據的互動教材 | [6 項功能](../research-notes/dmoshehun-prog--learn-from-materials.md#03-功能詳細介紹) | 89 · P2 |
| [ljg-skills](../research-notes/lijigang--ljg-skills.md) | 閱讀、思考、製圖與寫作 | 26 項技能 | — |
| [Dashi PPT](../research-notes/chuspeeism--dashi-ppt-skill.md) | 用瀏覽器改簡報，再輸出可編輯投影片 | [6 項功能](../research-notes/chuspeeism--dashi-ppt-skill.md#03-功能詳細介紹) | 87 · P2 |
| [Holo Card Studio](../research-notes/EverettFish--holo-card-studio.md) | 製作可翻轉的全息卡與雙圖光柵卡 | [7 項功能](../research-notes/EverettFish--holo-card-studio.md#03-功能詳細介紹) | 80 · P2 |
| [Skills for Designers and Engineers](../research-notes/emilkowalski--skills.md) | 從設計到互動細節的網頁檢查 | 22 項技能 | — |
| [Skills For Real Engineers](../research-notes/mattpocock--skills.md) | Matt Pocock 工程與生產力技能 | 27 項技能 | — |
| [Karpathy Guidelines](../research-notes/multica-ai--andrej-karpathy-skills.md) | 給程式助理的四條工作原則 | [5 項功能](../research-notes/multica-ai--andrej-karpathy-skills.md#03-功能詳細介紹) | 85 · P2 |
| [Last30Days](../research-notes/mvanhorn--last30days-skill.md) | 查一項工具近三十天的使用經驗和版本變化 | [7 項功能](../research-notes/mvanhorn--last30days-skill.md#03-功能詳細介紹) | 87 · P2 |
| [last30days-cn](../research-notes/Jesseovo--last30days-skill-cn.md) | 從中文熱榜追查近期討論 | [6 項功能](../research-notes/Jesseovo--last30days-skill-cn.md#03-功能詳細介紹) | 83 · P2 |
| [Yao Meta Skill](../research-notes/yaojingang--yao-meta-skill.md) | 把重複流程整理成可測試和更新的技能 | [6 項功能](../research-notes/yaojingang--yao-meta-skill.md#03-功能詳細介紹) | 82 · P2 |
| [Sepia](../research-notes/Nanako0129--sepia.md) | 用不同改稿幅度處理故事、技術文章和工作文件 | [6 項功能](../research-notes/Nanako0129--sepia.md#03-功能詳細介紹) | 82 · P2 |
| [Craft Skills](../research-notes/ZSeven-W--craft-skills.md) | 生成圖像、標誌、漫畫與流程場景 | 5 項技能 | — |
| [SkillSpector](../research-notes/NVIDIA--SkillSpector.md) | 安裝技能前先讀檢查報告 | [5 項功能](../research-notes/NVIDIA--SkillSpector.md#03-功能詳細介紹) | 81 · P2 |
| [Codex Keysmith](../research-notes/Jia-Ethan--codex-keysmith.md) | 先預覽再套用本機工作指令 | [5 項功能](../research-notes/Jia-Ethan--codex-keysmith.md#03-功能詳細介紹) | 71 · P3 |
| [AI-DLC Workflows](../research-notes/awslabs--aidlc-workflows.md) | 把需求、核准與交付紀錄連在一起 | [5 項功能](../research-notes/awslabs--aidlc-workflows.md#03-功能詳細介紹) | 71 · P3 |
| [Follow Builders](../research-notes/zarazhangrui--follow-builders.md) | 把公開貼文、播客和官方文章整理成定期摘要 | [6 項功能](../research-notes/zarazhangrui--follow-builders.md#03-功能詳細介紹) | 85 · P2 |

## 其他 Agent 相關

| 專案 | 用途 | 收錄範圍 | 實測優先級 |
|---|---|---|---|
| [BettaFish 微輿](../research-notes/666ghj--BettaFish.md) | 查核重構公告與舊版用途 | 重構公告 | 暫緩 |
| [Agentic RAG for Dummies](../research-notes/GiovanniPasq--agentic-rag-for-dummies.md) | 從 PDF 建立可澄清問題的文件問答流程 | 11 課 ＋ 3 補充 | — |
| [CL4R1T4S](../research-notes/elder-plinius--CL4R1T4S.md) | 依目錄查第三方彙整的檔案與版本標籤 | 26 個目錄 | — |
| [OpenHuman](../research-notes/tinyhumansai--openhuman.md) | 讓助理引用自己的檔案並接續日常工作 | [9 項功能](../research-notes/tinyhumansai--openhuman.md#03-功能詳細介紹) | 81 · P2 |
| [HermesOffice](../research-notes/criptogus--HermesOffice.md) | 對照 AI 修改前後的文件與版面 | [8 項功能](../research-notes/criptogus--HermesOffice.md#03-功能詳細介紹) | 76 · P3 |
| [OpenChamber](../research-notes/openchamber--openchamber.md) | 集中追蹤代理任務與比較多份成果 | [8 項功能](../research-notes/openchamber--openchamber.md#03-功能詳細介紹) | 82 · P2 |
| [Claude Code Game Studios](../research-notes/Donchitos--Claude-Code-Game-Studios.md) | 從一個玩法原型安排美術、測試與交付 | [10 項功能](../research-notes/Donchitos--Claude-Code-Game-Studios.md#03-功能詳細介紹) | 75 · P3 |
| [GEPA](../research-notes/gepa-ai--gepa.md) | 用一批已知答案的任務改善提示詞 | [9 項功能](../research-notes/gepa-ai--gepa.md#03-功能詳細介紹) | 71 · P3 |
| [llmfit](../research-notes/AlexsJones--llmfit.md) | 下載前先估算電腦能跑哪些本機模型 | [10 項功能](../research-notes/AlexsJones--llmfit.md#03-功能詳細介紹) | 91 · P1 |
| [Headroom](../research-notes/headroomlabs-ai--headroom.md) | 縮短送進模型的工具輸出，必要時找回原文 | [10 項功能](../research-notes/headroomlabs-ai--headroom.md#03-功能詳細介紹) | 85 · P2 |
| [Ruflo](../research-notes/ruvnet--ruflo.md) | 把可分工的任務交給多個代理並追蹤交付 | [10 項功能](../research-notes/ruvnet--ruflo.md#03-功能詳細介紹) | 75 · P3 |
| [Superpowers](../research-notes/obra--superpowers.md) | 讓助理從需求確認一路做到驗收 | [15 項功能](../research-notes/obra--superpowers.md#03-功能詳細介紹) | 88 · P2 |
| [Ponytail](../research-notes/DietrichGebert--ponytail.md) | 請助理先找現成做法，再決定需要改多少 | [10 項功能](../research-notes/DietrichGebert--ponytail.md#03-功能詳細介紹) | 85 · P2 |
