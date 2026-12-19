---
title: AI Engineering from Scratch · Phase 07
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 7
lesson_count: 16
---

# AI Engineering from Scratch｜階段 07．深入 Transformer（16 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜從循環網路到Transformer · Why Transformers: The Problems with RNNs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/01-why-transformers/docs/en.md)

循環網路依序處理每個位置，長句中的資訊需要經過許多更新才能傳到句尾。比較直接連結不同位置的注意力設計，可以理解平行處理和遠距關係為何成為新架構的重點。想對照實作時，可看 Python、Julia 範例，配套文件有[skill-architecture-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/01-why-transformers/outputs/skill-architecture-picker.md)。

## [第 02 課｜自注意力 · Self-Attention from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/02-self-attention-from-scratch/docs/en.md)

句子中的每個位置都能根據自己的查詢，衡量其他詞元的鍵有多相關，再彙整對應的值。透過一小句話逐列看權重，可以了解同一個詞在不同上下文中為何有不同表示。這堂的程式示例採用 Python、Rust、Julia，延伸材料有[prompt-attention-explainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/02-self-attention-from-scratch/outputs/prompt-attention-explainer.md)。

## [第 03 課｜多頭注意力 · Multi-Head Attention](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md)

將表示投影到多組空間，各自計算注意力後再合併，讓模型能同時處理不同關係。這堂可從每個頭的維度與最後拼接結果理解頭數改變時，哪些資料形狀也需要調整。依官方目錄，本課使用 Python、Rust，隨課附上[skill-mha-configurator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/03-multi-head-attention/outputs/skill-mha-configurator.md)。

## [第 04 課｜位置編碼 · Positional Encoding: Sinusoidal, RoPE, ALiBi](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md)

單靠詞元內容很難辨認前後順序。比較正弦位置編碼、RoPE 的旋轉表示和 ALiBi 的距離偏置，可以看出位置資訊進入計算的時機，以及序列延長時可能產生的差異。教材列出的練習語言包括 Python、Rust、Julia，另附[skill-positional-encoding-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/04-positional-encoding/outputs/skill-positional-encoding-picker.md)。

## [第 05 課｜編碼器與解碼器 · The Full Transformer: Encoder + Decoder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/05-full-transformer/docs/en.md)

以翻譯為例，編碼器先讀完整個來源句，解碼器則根據已生成文字和來源表示逐步產生譯文。這堂把自注意力、交叉注意力與遮罩放在一起，說明各位置能讀到什麼。譯文尚未出現的部分應該保持不可見。官方範例使用 Python、Julia，搭配[skill-transformer-block-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/05-full-transformer/outputs/skill-transformer-block-reviewer.md)。

## [第 06 課｜BERT遮罩建模 · BERT — Masked Language Modeling](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md)

將句子中的部分內容遮住，讓模型從左右兩側推測遺失詞元，能學習依賴上下文的表示。對照同一個多義詞在不同句子中的用法，可以理解這種訓練如何支援分類與抽取。本課可參考的語言有 Python、Rust，另可查閱[skill-bert-finetuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/06-bert-masked-language-modeling/outputs/skill-bert-finetuner.md)。

## [第 07 課｜GPT因果語言模型 · GPT — Causal Language Modeling](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md)

GPT 在每個位置使用已出現的文字預測下一個詞元。這堂介紹因果遮罩如何阻止模型提前看到答案，也能說明訓練時可同時計算多個位置，生成時卻需要逐步追加結果。想對照實作時，可看 Python、Rust 範例，配套文件有[skill-sampling-tuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/outputs/skill-sampling-tuner.md)。

## [第 08 課｜T5與BART · T5, BART — Encoder-Decoder Models](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md)

兩種模型都使用編碼器和解碼器，可透過還原受損文字學習語言表示。比較缺字補全、摘要和翻譯等任務，能理解如何把不同需求整理成文字輸入與文字輸出的形式。這堂的程式示例採用 Python、Rust，延伸材料有[skill-seq2seq-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/outputs/skill-seq2seq-picker.md)。

## [第 09 課｜圖片區塊序列 · Vision Transformers (ViT)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/09-vision-transformers/docs/en.md)

Transformer 也可以讀圖片，做法是先把影像切成小塊並轉成向量，再加入空間位置。固定圖片大小而改變區塊尺寸，便能比較局部細節、序列長度和運算需求如何連動。依官方目錄，本課使用 Python、Rust，隨課附上[skill-vit-configurator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/09-vision-transformers/outputs/skill-vit-configurator.md)。

## [第 10 課｜Whisper音訊架構 · Audio Transformers — Whisper Architecture](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/10-audio-transformers-whisper/docs/en.md)

聲音先轉成隨時間變化的頻率特徵，由編碼器整理，再由解碼器產生對應文字。對照口音、背景音與專有名詞造成的錯誤，有助分辨音訊訊號與語言預測各自的角色。教材列出的練習語言包括 Python、Rust，另附[skill-asr-configurator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/10-audio-transformers-whisper/outputs/skill-asr-configurator.md)。

## [第 11 課｜混合專家模型 · Mixture of Experts (MoE)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md)

每個詞元經過路由選擇部分專家處理，可以讓模型擁有大量參數，同時控制單次運算量。這堂也適合觀察若多數資料都被送往少數專家，會產生哪些等待與資源分配問題。還可以比較總參數量與單次實際啟用量。官方範例使用 Python、Rust，搭配[skill-moe-configurator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/11-mixture-of-experts/outputs/skill-moe-configurator.md)。

## [第 12 課｜推論加速 · KV Cache, Flash Attention & Inference Optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md)

KV 快取保留先前詞元的注意力資料，FlashAttention 則著重改善資料搬移與分塊運算。比較讀取長提示和逐字生成的兩個階段，可以看出兩種方法各自減少哪一類成本。本課可參考的語言有 Python、Rust，另可查閱[skill-inference-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/12-kv-cache-flash-attention/outputs/skill-inference-optimizer.md)。

## [第 13 課｜規模定律 · Scaling Laws](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md)

模型變大、資料變多與訓練時間增加，對驗證損失的影響並不相同。透過不同規模的實驗曲線，理解固定運算預算下如何比較配置，也要留意超出實測範圍的預測限制。想對照實作時，可看 Python、Rust 範例，配套文件有[skill-training-budget-estimator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/13-scaling-laws/outputs/skill-training-budget-estimator.md)。

## [第 14 課｜組裝完整模型 · Build a Transformer from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/14-build-a-transformer-capstone/docs/en.md)

將詞元嵌入、位置資訊、注意力、前饋網路與輸出層接成完整流程。逐步對照每一層輸入輸出的維度，尤其是批次大小、序列長度和詞表大小，可以快速定位資料接錯的位置。這堂的程式示例採用 Python，延伸材料有[skill-transformer-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/14-build-a-transformer-capstone/outputs/skill-transformer-review.md)。

## [第 15 課｜注意力變體 · Attention Variants — Sliding Window, Sparse, Differential](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/15-attention-variants/docs/en.md)

滑動視窗限制每個位置能看的範圍，稀疏注意力選擇部分連結，差分注意力則利用注意力結果之間的差異。這堂適合比較長文中鄰近線索和遠端關鍵句是否都能被保留。依官方目錄，本課使用 Python、Rust，隨課附上[skill-attention-variant-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/15-attention-variants/outputs/skill-attention-variant-picker.md)。

## [第 16 課｜推測解碼 · Speculative Decoding — Draft, Verify, Repeat](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md)

先由較快的模型提出多個後續詞元，再交由目標模型一次檢查。這堂介紹草稿、驗證和重新開始的循環，幫助理解草稿接受率、額外運算與最後生成速度之間的關係。教材列出的練習語言包括 Python、Rust，另附[skill-spec-decode-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/07-transformers-deep-dive/16-speculative-decoding/outputs/skill-spec-decode-picker.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
