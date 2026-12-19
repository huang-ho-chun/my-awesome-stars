---
title: AI Engineering from Scratch · Phase 12
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 12
lesson_count: 25
---

# AI Engineering from Scratch｜階段 12．多模態人工智慧（25 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜圖片區塊詞元 · Vision Transformers and the Patch-Token Primitive](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md)

視覺 Transformer 把圖片切成小塊，再將各區塊編碼成一串向量。比較不同解析度與區塊尺寸，可以估算同一張圖需要多少視覺詞元，以及小字和細線在哪些設定下容易遺失。教材列出的練習語言包括 Python、TypeScript，另附[skill-patch-geometry-reader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/01-vision-transformer-patch-tokens/outputs/skill-patch-geometry-reader.md)。

## [第 02 課｜圖文對比預訓練 · CLIP and Contrastive Vision-Language Pretraining](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/02-clip-contrastive-pretraining/docs/en.md)

CLIP 讓配對的圖片和描述在向量空間彼此靠近，並與其他候選拉開距離。拿同一張照片搭配具體與模糊的描述，可以觀察圖文相似度如何影響搜尋排序和類別選擇。官方範例使用 Python、TypeScript，搭配[skill-clip-zero-shot](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/02-clip-contrastive-pretraining/outputs/skill-clip-zero-shot.md)。

## [第 03 課｜跨模態查詢橋接 · BLIP-2 Q-Former as Modality Bridge](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md)

BLIP-2 的 Q-Former 利用可學習的查詢從視覺特徵擷取資訊，再交給語言模型。本課適合比較直接傳遞整批視覺詞元與先濃縮內容的差異，觀察細部資訊是否仍被保留。本課可參考的語言有 Python、TypeScript，另可查閱[skill-modality-bridge-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/03-blip2-qformer-bridge/outputs/skill-modality-bridge-picker.md)。

## [第 04 課｜閘控交叉注意力 · Flamingo and Gated Cross-Attention](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/04-flamingo-gated-cross-attention/docs/en.md)

Flamingo 透過交叉注意力讓文字處理過程參考視覺內容，再利用閘控調整影響程度。當一段對話交錯出現多張圖片時，可以觀察每一段文字應該對照哪一張圖才能回答正確。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-gated-bridge-diagnostic](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/04-flamingo-gated-cross-attention/outputs/skill-gated-bridge-diagnostic.md)。

## [第 05 課｜視覺指令微調 · LLaVA and Visual Instruction Tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md)

同一張圖片可以要求描述、計數或回答特定問題。LLaVA 的視覺指令微調讓模型學習依問題選擇相關資訊，幫助理解看得出物件與能依照使用者要求正確作答之間還差哪些能力。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-llava-vibes-eval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/05-llava-visual-instruction-tuning/outputs/skill-llava-vibes-eval.md)。

## [第 06 課｜不同解析度的輸入 · Any-Resolution Vision — Patch-n'-Pack and NaFlex](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md)

長條截圖和方形照片若一律縮成相同尺寸，細小文字可能變得難讀。這堂比較 Patch-n'-Pack 與 NaFlex 等處理思路，觀察保留原有比例會如何影響區塊數量和批次運算。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-resolution-budget-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/06-any-resolution-patch-n-pack/outputs/skill-resolution-budget-planner.md)。

## [第 07 課｜開放權重視覺語言模型 · Open-Weight VLM Recipes: What Actually Matters](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/07-open-weight-vlm-recipes/docs/en.md)

比較兩個模型時，要把視覺編碼器、圖文連接方式、訓練資料和輸入解析度分開看。這堂從公開模型的設計選項出發，幫助判讀同樣參數規模下，不同任務成績為何仍有差距。教材列出的練習語言包括 Python、TypeScript，另附[skill-vlm-recipe-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/07-open-weight-vlm-recipes/outputs/skill-vlm-recipe-picker.md)。

## [第 08 課｜單圖、多圖與影片 · LLaVA-OneVision: Single, Multi, Video](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md)

LLaVA-OneVision 將單張圖片、多張比較和影片理解放在同一個模型裡。從辨認一項物件到追蹤它如何移動，可以看出空間位置、圖片順序和時間資訊各自扮演的角色。官方範例使用 Python、TypeScript，搭配[skill-onevision-budget-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/08-llava-onevision-single-multi-video/outputs/skill-onevision-budget-planner.md)。

## [第 09 課｜動態影格取樣 · Qwen-VL Family and Dynamic-FPS Video](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md)

一段教學影片有長時間靜止的投影片，也有快速操作的片段。這堂以 Qwen-VL 家族討論影格取樣與時間資訊，讓讀者理解取樣頻率如何影響短暫事件的辨識和整體處理成本。本課可參考的語言有 Python、TypeScript，另可查閱[skill-qwen-vl-pipeline-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/outputs/skill-qwen-vl-pipeline-designer.md)。

## [第 10 課｜原生多模態預訓練 · InternVL3 Native Multimodal Pretraining](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md)

InternVL3 將多模態能力放進較早的訓練階段。這堂可用來比較先各自訓練文字與影像再連接，以及一開始就共同學習圖文資料的差異，並留意資料組成對能力分布的影響。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-native-vs-posthoc-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/10-internvl3-native-multimodal/outputs/skill-native-vs-posthoc-auditor.md)。

## [第 11 課｜早期融合與離散詞元 · Chameleon Early-Fusion Token-Only](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md)

Chameleon 把圖片和文字轉成可交錯排列的離散詞元，讓單一模型處理混合內容。這堂適合從一頁圖文教材觀察閱讀順序、圖片表示與整段上下文長度之間的關係。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-tokenizer-vs-adapter-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/outputs/skill-tokenizer-vs-adapter-picker.md)。

## [第 12 課｜下一詞元生成 · Emu3 Next-Token Prediction for Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md)

Emu3 將下一詞元預測延伸到多種內容。把文字續寫和影像生成放在一起看，可以理解當圖片也被編碼成離散序列時，預測規則有哪些共通處，以及序列長度會增加多少工作。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-token-gen-cost-analyzer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/12-emu3-next-token-for-generation/outputs/skill-token-gen-cost-analyzer.md)。

## [第 13 課｜自迴歸與擴散整合 · Transfusion Autoregressive + Diffusion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md)

Transfusion 在同一套架構中處理文字的逐步預測和影像的去噪生成。透過圖文交錯的輸入，可以分辨哪些區段使用文字學習目標，哪些區段依賴連續視覺表示的還原。教材列出的練習語言包括 Python、TypeScript，另附[skill-two-loss-trainer-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/outputs/skill-two-loss-trainer-designer.md)。

## [第 14 課｜離散擴散與統一模型 · Show-o Discrete-Diffusion Unified](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md)

Show-o 將語言生成和離散視覺內容的還原放在一起。這堂可比較文字依序產生下一個詞元，和圖像逐步補回多個未知位置的差異，理解兩種生成任務對上下文的需求。官方範例使用 Python、TypeScript，搭配[skill-unified-gen-model-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/outputs/skill-unified-gen-model-picker.md)。

## [第 15 課｜分離視覺編碼器 · Janus-Pro Decoupled Encoders](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/docs/en.md)

Janus-Pro 將圖片理解與圖片生成所需的編碼工作分開。辨認物體偏重語意資訊，重新繪製則還要保留紋理與位置，這個差別能解釋兩種任務為何可能需要不同表示。本課可參考的語言有 Python、TypeScript，另可查閱[skill-decoupled-encoder-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/outputs/skill-decoupled-encoder-picker.md)。

## [第 16 課｜多種媒體的串流互動 · MIO Any-to-Any Streaming](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md)

MIO 涉及文字、圖像與聲音之間的轉換和持續互動。以使用者一邊說話一邊展示物品為例，可以觀察系統需要如何對齊不同訊號，以及何時已有足夠資料開始回答。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-any-to-any-pipeline-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/16-mio-any-to-any-streaming/outputs/skill-any-to-any-pipeline-auditor.md)。

## [第 17 課｜影片時間定位 · Video-Language Temporal Grounding](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md)

詢問「講者在哪一段示範匯出」需要回傳開始與結束時間，只有整段影片摘要並不夠。這堂介紹如何把文字描述對應到時間區間，並可比較命中事件與精準找到邊界的差異。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-video-vlm-frame-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/17-video-language-temporal-grounding/outputs/skill-video-vlm-frame-planner.md)。

## [第 18 課｜超長影片上下文 · Long-Video at Million-Token Context](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/18-long-video-million-token/docs/en.md)

長影片可能包含大量重複畫面與少數關鍵動作。這堂從百萬詞元等級的上下文需求切入，討論保留影格、濃縮內容與搜尋片段之間的取捨，特別適合評估跨片段回查任務。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-long-video-strategy-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/18-long-video-million-token/outputs/skill-long-video-strategy-planner.md)。

## [第 19 課｜音訊語言模型 · Audio-Language Models: Whisper to AF3](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/19-audio-language-whisper-to-af3/docs/en.md)

從 Whisper 的語音辨識延伸到更廣泛的聲音理解，這堂比較轉成逐字稿再閱讀和直接參考音訊的差異。若問題涉及背景聲、說話方式或音樂變化，文字稿可能缺少必要線索。教材列出的練習語言包括 Python、TypeScript，另附[skill-audio-llm-pipeline-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/19-audio-language-whisper-to-af3/outputs/skill-audio-llm-pipeline-picker.md)。

## [第 20 課｜即時思考與語音輸出 · Omni Models: Thinker-Talker Streaming](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/20-omni-models-thinker-talker/docs/en.md)

全模態系統可以讓負責理解內容的部分和負責產生聲音的部分協同工作。本課介紹 Thinker-Talker 的分工，適合觀察第一段語音出現的時間，以及後續內容能否連續自然地播放。官方範例使用 Python、TypeScript，搭配[skill-omni-streaming-budget](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/20-omni-models-thinker-talker/outputs/skill-omni-streaming-budget.md)。

## [第 21 課｜視覺語言動作模型 · Embodied VLAs: RT-2, OpenVLA, π0, GR00T](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md)

RT-2、OpenVLA、π0 和 GR00T 都涉及從感知與語言指令走向實體動作。拿桌面物件分類為例，可以分辨辨認目標、理解要求和產生適合裝置的動作各自面臨哪些限制。本課可參考的語言有 Python、TypeScript，另可查閱[skill-vla-action-format-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/outputs/skill-vla-action-format-picker.md)。

## [第 22 課｜文件與圖表理解 · Document and Diagram Understanding](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/22-document-diagram-understanding/docs/en.md)

一份技術報告可能用箭頭表示流程、用欄列表示數據，單純讀出文字仍不足以回答問題。這堂介紹如何保留版面和圖形關係，並可用跨欄表格或多個圖例檢查對應是否正確。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-document-ai-stack-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/22-document-diagram-understanding/outputs/skill-document-ai-stack-picker.md)。

## [第 23 課｜視覺文件檢索 · ColPali Vision-Native Document RAG](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md)

ColPali 直接利用文件頁面的視覺特徵來找出相關內容。當查詢依賴圖片位置、表格或圖示時，可以與純文字搜尋比較，觀察哪些頁面在文字抽取後已失去關鍵的排列資訊。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-vision-rag-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/23-colpali-vision-native-rag/outputs/skill-vision-rag-designer.md)。

## [第 24 課｜跨模態檢索增強生成 · Multimodal RAG and Cross-Modal Retrieval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/24-multimodal-rag-cross-modal/docs/en.md)

提問時可能需要同時找回說明文字、示意圖和影片畫面。這堂介紹如何跨媒體搜尋並把證據交給模型，適合核對回答中的數字、位置與操作動作是否都能追溯到對應來源。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-multimodal-rag-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/24-multimodal-rag-cross-modal/outputs/skill-multimodal-rag-designer.md)。

## [第 25 課｜多模態代理與電腦操作 · Multimodal Agents and Computer-Use (Capstone)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/25-multimodal-agents-computer-use/docs/en.md)

最後把畫面理解、決定動作、操作後再確認結果串成一個循環。以整理測試資料夾為例，可以觀察代理能否辨認正確視窗、確認選取內容，並在遇到不確定狀況時停下來等待確認。教材列出的練習語言包括 Python、TypeScript，另附[skill-multimodal-agent-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/12-multimodal-ai/25-multimodal-agents-computer-use/outputs/skill-multimodal-agent-designer.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
