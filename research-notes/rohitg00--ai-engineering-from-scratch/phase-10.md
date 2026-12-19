---
title: AI Engineering from Scratch · Phase 10
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 10
lesson_count: 24
---

# AI Engineering from Scratch｜階段 10．從零建立大型語言模型（24 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜詞元化工具比較 · Tokenizers: BPE, WordPiece, SentencePiece](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/01-tokenizers/docs/en.md)

BPE、WordPiece 和 SentencePiece 常見於模型文件。從同一句英文、繁體中文與數字混排的文字開始，比較不同詞表切出的片段數量，便能估計實際可放進上下文的內容。教材列出的練習語言包括 Python、Rust，另附[prompt-tokenizer-analyzer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/01-tokenizers/outputs/prompt-tokenizer-analyzer.md)、[skill-tokenizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/01-tokenizers/outputs/skill-tokenizer.md)。

## [第 02 課｜建立詞元切分器 · Building a Tokenizer from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md)

這堂從一小份語料觀察常見片段如何逐步成為詞表項目。把文字轉成編號再還原時，可以檢查空格、換行、罕見字和特殊符號是否保留，了解編碼與解碼需要共同遵守的規則。官方範例使用 Python、TypeScript，搭配[prompt-tokenizer-builder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/02-building-a-tokenizer/outputs/prompt-tokenizer-builder.md)。

## [第 03 課｜預訓練資料流程 · Data Pipelines for Pre-Training](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/03-data-pipelines/docs/en.md)

原始文件需經過格式整理、移除重複內容、切成詞元與組成批次，才能持續供模型訓練。這堂可用來理解同一篇文章若同時進入訓練和驗證資料，為什麼會讓評估結果過度樂觀。本課可參考的語言有 Python、Rust，另可查閱[prompt-data-quality-checker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/03-data-pipelines/outputs/prompt-data-quality-checker.md)。

## [第 04 課｜小型GPT預訓練 · Pre-Training a Mini GPT (124M)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md)

以約一億兩千四百萬參數的模型為例，追蹤文字批次、下一詞元預測與權重更新的完整循環。比較訓練損失、驗證損失和定期產生的短文，能從不同角度觀察模型進度。想對照實作時，可看 Python、Rust 範例，配套文件有[prompt-gpt-architecture-analyzer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/04-pre-training-mini-gpt/outputs/prompt-gpt-architecture-analyzer.md)。

## [第 05 課｜分散式訓練 · Distributed Training, FSDP, DeepSpeed](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md)

模型權重、梯度和最佳化器狀態都需要記憶體。本課以 FSDP 和 DeepSpeed 等方案說明如何將資料及模型狀態分配到不同裝置，並觀察增加裝置後同步成本為何也會提高。這堂的程式示例採用 Python，延伸材料有[prompt-distributed-training-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/05-scaling-distributed/outputs/prompt-distributed-training-planner.md)。

## [第 06 課｜監督式指令微調 · Instruction Tuning — SFT](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md)

讓模型從接續文章轉向依照指令回答，需要整理問題、背景與理想回覆。這堂可從一組對話範例理解聊天格式和訓練目標，並檢查學習訊號是否集中在希望模型產生的部分。例如是否把提問者的文字一起當成生成目標。依官方目錄，本課使用 Python，隨課附上[prompt-sft-data-curator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/06-instruction-tuning-sft/outputs/prompt-sft-data-curator.md)。

## [第 07 課｜偏好獎勵與PPO · RLHF — Reward Model + PPO](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/07-rlhf/docs/en.md)

在同一個問題的多個答案中收集偏好，先訓練能估計這些選擇的評分模型，再用 PPO 調整回答策略。這堂適合分辨示範答案與兩兩比較分別提供什麼不同的學習訊號。評分上升時仍需要抽查答案有沒有偏離需求。教材列出的練習語言包括 Python，另附[prompt-reward-model-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/07-rlhf/outputs/prompt-reward-model-designer.md)。

## [第 08 課｜直接偏好最佳化 · DPO — Direct Preference Optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/08-dpo/docs/en.md)

DPO 直接使用較佳與較差的回答配對，調整模型相對於參考模型的偏好。與另外訓練獎勵模型的流程對照，可以看出省下哪些步驟，以及資料配對品質仍然有多重要。偏好只差篇幅時也可能把冗長誤當成優點。官方範例使用 Python，搭配[prompt-alignment-method-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/08-dpo/outputs/prompt-alignment-method-selector.md)。

## [第 09 課｜依原則自我修訂 · Constitutional AI & Self-Improvement](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md)

先列出回答應遵守的原則，再讓模型檢視和修訂草稿，可以產生額外的改進範例。這堂也適合思考當原則彼此衝突或模型漏看自己的錯誤時，哪些地方仍需要人工判斷。原則越抽象，越需要具體邊界案例來確認。本課可參考的語言有 Python，另可查閱[skill-self-improvement-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/outputs/skill-self-improvement-auditor.md)。

## [第 10 課｜模型基準與評估 · Evaluation — Benchmarks, Evals](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/10-evaluation/docs/en.md)

同一個模型可能擅長簡短選擇題，卻不擅長整理長篇文件。從測驗任務、答案比對和評審方式切入，可了解公開基準能回答哪些問題，以及日常需求為何仍要額外準備測試案例。想對照實作時，可看 Python 範例，配套文件有[prompt-eval-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/10-evaluation/outputs/prompt-eval-designer.md)、[skill-llm-evaluation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/10-evaluation/outputs/skill-llm-evaluation.md)。

## [第 11 課｜量化格式與方法 · Quantization: INT8, GPTQ, AWQ, GGUF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/11-quantization/docs/en.md)

降低權重數值精度可以節省空間，但實際速度和品質還取決於硬體及執行環境。本課區分 INT8 精度、GPTQ 和 AWQ 等量化方法，以及 GGUF 這類模型檔案格式的用途。這堂的程式示例採用 Python、Rust，延伸材料有[skill-quantization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/11-quantization/outputs/skill-quantization.md)。

## [第 12 課｜推論最佳化 · Inference Optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/12-inference-optimization/docs/en.md)

模型讀取一長段提示的時間，和開始回答後每秒產生多少詞元，是使用者能感受到的兩種延遲。分別觀察批次大小、快取和記憶體需求，有助找出真正限制回應速度的因素。依官方目錄，本課使用 Python、Rust，隨課附上[skill-inference-optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/12-inference-optimization/outputs/skill-inference-optimization.md)。

## [第 13 課｜完整語言模型流程 · Building a Complete LLM Pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md)

從原始文字到最後提供模型服務，資料版本、詞表、訓練設定和評估結果需要彼此對應。這堂把各階段接起來，讓讀者能沿著一次回答的來源回查當時實際使用的模型和設定。教材列出的練習語言包括 Python、Rust，另附[skill-llm-pipeline-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/13-building-complete-llm-pipeline/outputs/skill-llm-pipeline-reviewer.md)。

## [第 14 課｜開放模型架構 · Open Models: Architecture Walkthroughs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md)

閱讀公開模型介紹時，可以分開比較詞表、注意力、前饋區塊和正規化設計。即使參數總量相近，不同家族仍可能有不同上下文需求和快取大小，進而影響裝置的選擇。比較時最好固定輸入長度與生成長度。官方範例使用 Python、Rust，搭配[skill-open-model-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/outputs/skill-open-model-picker.md)。

## [第 15 課｜推測解碼與EAGLE-3 · Speculative Decoding and EAGLE-3](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md)

利用目標模型的中間特徵協助預測接下來的詞元，再一次驗證多個候選，有機會縮短等待時間。這堂可從草稿接受比例與額外計算量比較哪些輸入最可能受益。專有名詞密集的文字可以作為另一組對照。本課可參考的語言有 Python、Rust，另可查閱[skill-eagle3-tuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/15-speculative-decoding-eagle3/outputs/skill-eagle3-tuner.md)。

## [第 16 課｜差分注意力第二版 · Differential Attention (V2)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md)

透過兩組注意力結果的差異降低共同背景訊號的影響，有助思考模型如何選擇需要保留的線索。比較長文中重複出現的段落與唯一關鍵句，可以觀察不同注意力安排的效果。想對照實作時，可看 Python、Rust 範例，配套文件有[skill-diff-attention-integrator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/16-differential-attention-v2/outputs/skill-diff-attention-integrator.md)。

## [第 17 課｜原生稀疏注意力 · Native Sparse Attention (DeepSeek NSA)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md)

長序列若每個位置都比較所有前文，運算與資料搬移成本很高。這堂以 DeepSeek NSA 探討壓縮資訊、挑選重要區段與保留局部視窗，如何共同提供不同尺度的上下文。這堂的程式示例採用 Python、Rust，延伸材料有[skill-nsa-integrator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/17-native-sparse-attention/outputs/skill-nsa-integrator.md)。

## [第 18 課｜多詞元預測 · Multi-Token Prediction (MTP)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md)

除了學習下一個詞元，模型訓練時還能同時利用後面幾個位置的目標。這堂說明多步預測帶來的額外學習訊號，並可比較訓練時的輔助目標和推論時提出候選的不同用途。依官方目錄，本課使用 Python、Rust，隨課附上[skill-mtp-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/18-multi-token-prediction/outputs/skill-mtp-planner.md)。

## [第 19 課｜雙向管線平行 · DualPipe Parallelism](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/19-dualpipe-parallelism/docs/en.md)

將模型拆到多個裝置後，部分階段可能等待前一段傳來資料。DualPipe 嘗試讓不同方向的運算和通訊彼此重疊，適合透過時間軸理解哪些空檔有機會被其他工作利用。教材列出的練習語言包括 Python、Rust，另附[skill-dualpipe-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/19-dualpipe-parallelism/outputs/skill-dualpipe-planner.md)。

## [第 20 課｜DeepSeek-V3架構 · DeepSeek-V3 Architecture Walkthrough](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md)

這堂將混合專家、注意力快取和多詞元預測放在同一個模型設計中理解。讀模型規格時可以分別看總參數量、每次啟用的參數及推論所需的記憶體，避免只用一個數字估算成本。官方範例使用 Python、Rust，搭配[skill-deepseek-v3-reader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/outputs/skill-deepseek-v3-reader.md)。

## [第 21 課｜混合狀態空間模型 · Jamba — Hybrid SSM-Transformer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md)

Jamba 結合狀態空間模型和 Transformer 區塊。前者以狀態逐步保留序列資訊，後者直接比較不同位置。這堂適合觀察處理長文時，兩種方式對歷史記憶與運算成本的影響。本課可參考的語言有 Python、Rust，另可查閱[skill-hybrid-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/outputs/skill-hybrid-picker.md)。

## [第 22 課｜非同步推論 · Async and Hogwild! Inference](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md)

多個計算步驟若不必每次都等待其他工作完成，可能減少閒置時間，也可能使用到較舊的中間結果。本課從非同步與 Hogwild! 的思路，討論如何同時衡量回應速度與輸出差異。想對照實作時，可看 Python、Rust 範例，配套文件有[skill-parallel-inference-router](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/22-async-hogwild-inference/outputs/skill-parallel-inference-router.md)。

## [第 25 課｜推測解碼與EAGLE · Speculative Decoding and EAGLE](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/25-speculative-decoding/docs/en.md)

一般草稿模型直接預測後續文字，EAGLE 則利用目標模型的特徵協助產生候選。觀察一次驗證能接受多少位置，可以分辨草稿品質、驗證成本和實際加速效果之間的關係。這堂的程式示例採用 Python，延伸材料有[skill-speculative-tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/25-speculative-decoding/outputs/skill-speculative-tuning.md)。

## [第 34 課｜梯度檢查點與重算 · Gradient Checkpointing and Activation Recomputation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md)

訓練時如果保存所有中間結果，記憶體可能不夠。這堂介紹只保存部分節點、在反向傳播期間重新計算其餘結果的方式，適合比較節省記憶體和增加運算時間之間的取捨。較深模型通常需要評估更多可切分的位置。依官方目錄，本課使用 Python，隨課附上[skill-checkpointing-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/10-llms-from-scratch/34-gradient-checkpointing/outputs/skill-checkpointing-planner.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
