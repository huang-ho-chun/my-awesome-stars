---
title: AI Engineering from Scratch · Phase 08
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 8
lesson_count: 15
---

# AI Engineering from Scratch｜階段 08．生成式人工智慧（15 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜生成模型的發展 · Generative Models: Taxonomy & History](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/01-generative-models-taxonomy-history/docs/en.md)

同樣是產生新圖片，有些模型壓縮後重新取樣，有些透過對抗訓練或逐步去噪完成。這堂從不同方法的學習目標切入，幫助讀者比較生成速度、可控制程度與資料需求。教材列出的練習語言包括 Python、TypeScript，另附[skill-model-chooser](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/01-generative-models-taxonomy-history/outputs/skill-model-chooser.md)。

## [第 02 課｜自編碼器與變分模型 · Autoencoders & VAE](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/02-autoencoders-vae/docs/en.md)

自編碼器將輸入壓縮再重建，變分自編碼器進一步學習可取樣的分布。觀察兩張照片在潛在空間之間的過渡，可以理解保留細節和讓新樣本自然連續之間的取捨。重建品質和取樣品質需要分別比較。官方範例使用 Python、TypeScript，搭配[skill-vae-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/02-autoencoders-vae/outputs/skill-vae-trainer.md)。

## [第 03 課｜生成器與判別器 · GANs: Generator vs Discriminator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md)

生成器嘗試產生接近真實資料的樣本，判別器提供辨別回饋。這堂適合觀察兩邊能力差距擴大時訓練如何失衡，並分辨圖片看起來逼真和生成結果足夠多樣的差別。本課可參考的語言有 Python、TypeScript，另可查閱[skill-gan-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/03-gans-generator-discriminator/outputs/skill-gan-debugger.md)。

## [第 04 課｜條件式生成對抗網路 · Conditional GANs & Pix2Pix](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md)

以線稿變成彩色圖片為例，輸入條件必須與輸出內容對得上。這堂透過 Pix2Pix 說明成對資料的作用，讓讀者理解保留原來的空間結構和增加真實感各需要什麼訊號。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-img2img-chooser](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/04-conditional-gans-pix2pix/outputs/skill-img2img-chooser.md)。

## [第 05 課｜StyleGAN · StyleGAN](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/05-stylegan/docs/en.md)

同一個生成過程可以在不同尺度調整整體形狀、局部特徵與表面紋理。這堂從風格控制的角度介紹生成器，適合比較只改變某些層時，畫面哪些部分會跟著變動。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-stylegan-inversion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/05-stylegan/outputs/skill-stylegan-inversion.md)。

## [第 06 課｜去噪擴散模型 · Diffusion Models — DDPM from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md)

DDPM 先定義逐步加入雜訊的過程，再訓練模型學習反向還原。從同一張圖不同時間點的狀態，可以理解雜訊強度、訓練目標和生成時反覆取樣的關係。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-diffusion-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/06-diffusion-ddpm-from-scratch/outputs/skill-diffusion-trainer.md)。

## [第 07 課｜潛在擴散 · Latent Diffusion & Stable Diffusion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md)

先將圖片壓縮到較小的表示空間，再進行多輪去噪，可以降低直接處理高解析度像素的成本。這堂以 Stable Diffusion 說明文字條件、潛在表示和影像解碼各自的功能。教材列出的練習語言包括 Python、TypeScript，另附[skill-sd-prompter](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/07-latent-diffusion-stable-diffusion/outputs/skill-sd-prompter.md)。

## [第 08 課｜控制條件與低秩調整 · ControlNet, LoRA & Conditioning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md)

想保留人物姿勢和想讓畫面採用特定筆觸，需要不同的控制方式。比較 ControlNet 的空間條件與 LoRA 的權重調整，可判斷手中的草圖或風格樣本應放在哪個環節。官方範例使用 Python、TypeScript，搭配[skill-sd-toolkit-composer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/08-controlnet-lora-conditioning/outputs/skill-sd-toolkit-composer.md)。

## [第 09 課｜局部重繪與向外延伸 · Inpainting, Outpainting & Editing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md)

用遮罩指定要修補的區域，或把畫面向邊界之外擴展，都需要兼顧新內容和原圖。檢查成果時可以特別看接縫、光線方向及未指定修改的部分有沒有意外變動。本課可參考的語言有 Python、TypeScript，另可查閱[skill-editing-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/09-inpainting-outpainting-editing/outputs/skill-editing-pipeline.md)。

## [第 10 課｜影片生成 · Video Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/10-video-generation/docs/en.md)

逐張圖片看似合理，連續播放時仍可能出現位置跳動或物體突然消失。這堂從時間一致性切入，說明生成影片需要同時考慮單張品質、主體外觀和前後動作的銜接。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-video-brief](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/10-video-generation/outputs/skill-video-brief.md)。

## [第 11 課｜聲音生成 · Audio Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/11-audio-generation/docs/en.md)

語音需要保留發音和韻律，音樂則還要考慮節拍與段落。這堂介紹生成聲音時可以採用的表示方式，幫助理解較長錄音在資料量、時間精度和整體結構上面臨的挑戰。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-audio-brief](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/11-audio-generation/outputs/skill-audio-brief.md)。

## [第 12 課｜立體內容生成 · 3D Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/12-3d-generation/docs/en.md)

產生一張正面圖和建立可從各角度觀看的模型有不同要求。這堂介紹三維生成的問題，適合從背面細節、遮擋位置與輪廓一致性判斷結果是否能用於後續場景製作。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-3d-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/12-3d-generation/outputs/skill-3d-pipeline.md)。

## [第 13 課｜流匹配與直線化流 · Flow Matching & Rectified Flows](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md)

從一組隨機起點出發，學習使樣本逐步接近目標資料的移動方向。這堂把生成過程視為連續變化的路徑，方便比較軌跡彎曲程度、數值步數與最終結果之間的關係。教材列出的練習語言包括 Python、TypeScript、Julia，另附[skill-fm-tuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/13-flow-matching-rectified-flows/outputs/skill-fm-tuner.md)。

## [第 14 課｜生成品質評估 · Evaluation: FID, CLIP Score](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md)

FID 比較生成圖與參考圖片在特徵分布上的差異，CLIP 分數著重圖文是否相符。以一批符合文字描述卻幾乎完全相同的圖片為例，就能看出單一指標可能忽略的面向。官方範例使用 Python、TypeScript，搭配[skill-eval-report](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/14-evaluation-fid-clip-score/outputs/skill-eval-report.md)。

## [第 19 課｜跨尺度自迴歸生成 · Visual Autoregressive Modeling (VAR): Next-Scale Prediction](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md)

VAR 先建立較粗略的視覺表示，再逐級預測更細的內容。對照一次預測下一個位置的傳統做法，可以理解整體構圖和局部紋理如何分階段形成，以及同一尺度內可平行處理的部分。本課可參考的語言有 Python、Julia，另可查閱[skill-var-tokenizer-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/08-generative-ai/19-visual-autoregressive-var/outputs/skill-var-tokenizer-designer.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
