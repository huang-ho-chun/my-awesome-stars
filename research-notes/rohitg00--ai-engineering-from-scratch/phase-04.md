---
title: AI Engineering from Scratch · Phase 04
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 4
lesson_count: 28
---

# AI Engineering from Scratch｜階段 04．電腦視覺（28 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜像素與色彩空間 · Image Fundamentals: Pixels, Channels, Color Spaces](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/01-image-fundamentals/docs/en.md)

同一張照片可以用紅綠藍通道描述，也可以拆成亮度、色相和飽和度。從像素數值、色彩排列和正規化出發，能判斷照片偏色或模型輸入異常是否來自轉換過程。教材列出的練習語言包括 Python、Julia，另附[prompt-vision-preprocessing-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/01-image-fundamentals/outputs/prompt-vision-preprocessing-audit.md)、[skill-image-tensor-inspector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/01-image-fundamentals/outputs/skill-image-tensor-inspector.md)。

## [第 02 課｜卷積運算 · Convolutions from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md)

將一小塊權重沿著圖片移動，每個位置都會產生對附近紋理的反應。比較步幅、邊界填補與卷積核大小，可以看出輸出長寬如何改變，以及邊緣像素是否仍有機會參與計算。官方範例使用 Python、Julia，搭配[prompt-cnn-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/02-convolutions-from-scratch/outputs/prompt-cnn-architect.md)、[skill-conv-shape-calculator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/02-convolutions-from-scratch/outputs/skill-conv-shape-calculator.md)。

## [第 03 課｜從LeNet到ResNet · CNNs: LeNet to ResNet](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md)

卷積網路從辨認手寫數字逐步發展到處理複雜照片。沿著不同架構比較特徵圖、層數和捷徑連接，能理解殘差設計如何讓原本的資訊直接傳遞到更深的區塊。也能理解同一輸入在不同深度下的尺寸變化。本課可參考的語言有 Python，另可查閱[prompt-backbone-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/03-cnns-lenet-to-resnet/outputs/prompt-backbone-selector.md)、[skill-residual-block-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/03-cnns-lenet-to-resnet/outputs/skill-residual-block-reviewer.md)。

## [第 04 課｜圖片分類 · Image Classification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/04-image-classification/docs/en.md)

給一張照片選出最適合的類別，需要先定義標籤和資料切分。檢查預測錯誤的照片時，可依相似外觀、背景干擾與標記不一致分組，找出增加資料最有幫助的地方。少量高頻錯誤往往比整體分數更容易追查。想對照實作時，可看 Python 範例，配套文件有[prompt-classifier-pipeline-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/04-image-classification/outputs/prompt-classifier-pipeline-auditor.md)、[skill-classification-diagnostics](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/04-image-classification/outputs/skill-classification-diagnostics.md)。

## [第 05 課｜遷移學習與微調 · Transfer Learning & Fine-Tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/05-transfer-learning/docs/en.md)

資料有限時，可先借用預訓練模型的視覺特徵，再針對新類別調整輸出。比較只訓練分類層和逐步開放更多層的表現，能評估新舊圖片分布的差異有多大。兩次比較應保留同一批驗證影像。這堂的程式示例採用 Python，延伸材料有[prompt-fine-tune-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/05-transfer-learning/outputs/prompt-fine-tune-planner.md)、[skill-freeze-inspector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/05-transfer-learning/outputs/skill-freeze-inspector.md)。

## [第 06 課｜物件偵測 · Object Detection — YOLO from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/06-object-detection-yolo/docs/en.md)

想知道一張街景裡有哪些車、各自位在哪裡，可以用 YOLO 理解如何同時預測位置和類別。核對時要分開檢查漏掉的小車、重複出現的方框，以及類別正確但位置偏移的案例。依官方目錄，本課使用 Python，隨課附上[prompt-detection-metric-reader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/06-object-detection-yolo/outputs/prompt-detection-metric-reader.md)、[skill-anchor-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/06-object-detection-yolo/outputs/skill-anchor-designer.md)。

## [第 07 課｜語意分割 · Semantic Segmentation — U-Net](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md)

要量出照片中道路所占的範圍，矩形方框往往不夠精細。這堂以 U-Net 說明如何在縮小影像時保留細節，再逐步還原每個像素的分類結果，特別適合觀察狹窄邊界。細小道路斷裂時，整體分數仍可能很高。教材列出的練習語言包括 Python，另附[prompt-segmentation-task-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/07-semantic-segmentation-unet/outputs/prompt-segmentation-task-picker.md)、[skill-segmentation-mask-inspector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/07-semantic-segmentation-unet/outputs/skill-segmentation-mask-inspector.md)。

## [第 08 課｜實例分割 · Instance Segmentation — Mask R-CNN](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md)

兩個相鄰的人都屬於同一類別，卻需要各自獨立的輪廓。Mask R-CNN 在定位物件後進一步預測遮罩，讓讀者看出計算個體數量與估算整體覆蓋面積的需求差異。兩件物品重疊的邊緣特別值得檢查。官方範例使用 Python，搭配[prompt-instance-vs-semantic-router](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/08-instance-segmentation-mask-rcnn/outputs/prompt-instance-vs-semantic-router.md)、[skill-mask-rcnn-head-swapper](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/08-instance-segmentation-mask-rcnn/outputs/skill-mask-rcnn-head-swapper.md)。

## [第 09 課｜生成對抗網路 · Image Generation — GANs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/09-image-generation-gans/docs/en.md)

生成器努力產生接近真實資料的圖片，判別器則學習分辨來源。觀察兩邊能力失衡、許多輸出變得近似的情形，可以理解為何評估時需要同時查看逼真程度與樣本多樣性。重複產生同一類圖片就是常見的警訊。本課可參考的語言有 Python，另可查閱[prompt-gan-training-triage](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/09-image-generation-gans/outputs/prompt-gan-training-triage.md)、[skill-dcgan-scaffold](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/09-image-generation-gans/outputs/skill-dcgan-scaffold.md)。

## [第 10 課｜擴散模型 · Image Generation — Diffusion Models](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/10-image-generation-diffusion/docs/en.md)

先觀察原圖逐步加入雜訊的過程，再看模型如何學習往相反方向還原。改變去噪步數與取樣方式，可以比較細部紋理、生成時間和不同隨機起點對成品造成的影響。比較時可固定起始雜訊以減少隨機變化。想對照實作時，可看 Python 範例，配套文件有[prompt-diffusion-sampler-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/10-image-generation-diffusion/outputs/prompt-diffusion-sampler-picker.md)、[skill-noise-schedule-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/10-image-generation-diffusion/outputs/skill-noise-schedule-designer.md)。

## [第 11 課｜潛在擴散與微調 · Stable Diffusion — Architecture & Fine-Tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/11-stable-diffusion/docs/en.md)

Stable Diffusion 先把圖片壓縮成潛在表示，再利用文字條件引導去噪。沿著文字編碼、去噪與解碼流程，可判斷微調特定風格時需要哪些樣本，以及哪些元件會跟著改變。這堂的程式示例採用 Python，延伸材料有[prompt-sd-pipeline-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/11-stable-diffusion/outputs/prompt-sd-pipeline-planner.md)、[skill-lora-training-setup](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/11-stable-diffusion/outputs/skill-lora-training-setup.md)。

## [第 12 課｜影片的時間資訊 · Video Understanding — Temporal Modeling](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/12-video-understanding/docs/en.md)

同樣幾張人物照片，正放可能是坐下，倒放卻變成起身。本課介紹抽取影格與描述跨時間變化的方式，幫助辨認哪些任務只需要場景外觀，哪些必須保留動作的前後順序。抽樣間隔太長也會漏掉短暫動作。依官方目錄，本課使用 Python，隨課附上[prompt-video-architecture-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/12-video-understanding/outputs/prompt-video-architecture-picker.md)、[skill-frame-sampler-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/12-video-understanding/outputs/skill-frame-sampler-auditor.md)。

## [第 13 課｜點雲與神經輻射場 · 3D Vision: Point Clouds, NeRFs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/13-3d-vision-nerf/docs/en.md)

點雲以許多空間座標描述表面，NeRF 則從多個視角學習場景並合成新畫面。把量測物體尺寸和從另一個位置觀看場景分開考量，就能理解兩種表示各自適合的用途。相機沒有拍到的背面仍需要額外驗證。教材列出的練習語言包括 Python，另附[prompt-3d-task-router](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/13-3d-vision-nerf/outputs/prompt-3d-task-router.md)、[skill-point-cloud-loader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/13-3d-vision-nerf/outputs/skill-point-cloud-loader.md)。

## [第 14 課｜視覺Transformer · Vision Transformers (ViT)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/14-vision-transformers/docs/en.md)

先把圖片切成大小相同的區塊，再將每塊轉成向量並加入位置資訊。觀察切得更細之後序列變長的程度，可以衡量保留小物件與增加注意力運算成本之間的取捨。同一影像切得越細，位置數量也會增加。官方範例使用 Python，搭配[prompt-vit-vs-cnn-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/14-vision-transformers/outputs/prompt-vit-vs-cnn-picker.md)、[skill-vit-patch-and-pos-embed-inspector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/14-vision-transformers/outputs/skill-vit-patch-and-pos-embed-inspector.md)。

## [第 15 課｜邊緣裝置即時辨識 · Real-Time Vision: Edge Deployment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/15-real-time-edge/docs/en.md)

讓相機畫面即時出現辨識結果，除了模型推論，還需要讀取、縮放與繪製畫面。量測各階段花費時間及記憶體，能找出限制更新速度的環節，再決定是否需要縮小模型。本課可參考的語言有 Python、Rust，另可查閱[prompt-edge-deployment-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/15-real-time-edge/outputs/prompt-edge-deployment-planner.md)、[skill-latency-profiler](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/15-real-time-edge/outputs/skill-latency-profiler.md)。

## [第 16 課｜建構視覺處理流程 · Build a Complete Vision Pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md)

從接收圖片、統一方向和尺寸，到模型輸出與結果呈現，這堂把各個步驟接在一起。若最後的標記框偏離物件，可回頭檢查縮放、留白和座標換算是否沿用相同設定。想對照實作時，可看 Python 範例，配套文件有[prompt-vision-service-shape-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/16-vision-pipeline-capstone/outputs/prompt-vision-service-shape-reviewer.md)、[skill-pipeline-budget-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/16-vision-pipeline-capstone/outputs/skill-pipeline-budget-planner.md)。

## [第 17 課｜自監督視覺學習 · Self-Supervised Vision — SimCLR, DINO, MAE](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/17-self-supervised-vision/docs/en.md)

不為每張圖標記類別，也能設計學習任務。比較 SimCLR 對照同一圖片的不同版本、DINO 的教師訊號與 MAE 還原缺失區塊的方式，理解它們各自如何從圖片本身取得線索。這堂的程式示例採用 Python，延伸材料有[prompt-ssl-pretraining-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/17-self-supervised-vision/outputs/prompt-ssl-pretraining-picker.md)、[skill-linear-probe-runner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/17-self-supervised-vision/outputs/skill-linear-probe-runner.md)。

## [第 18 課｜開放詞彙辨識 · Open-Vocabulary Vision — CLIP](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/18-open-vocab-clip/docs/en.md)

CLIP 讓圖片與類別描述可以放在同一個表示空間比較。改用不同措辭描述同一物品，便能觀察提示對排序的影響，也能理解加入新候選名稱後原有分類為何可能改變。依官方目錄，本課使用 Python，隨課附上[prompt-zero-shot-class-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/18-open-vocab-clip/outputs/prompt-zero-shot-class-picker.md)、[skill-image-text-retriever](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/18-open-vocab-clip/outputs/skill-image-text-retriever.md)。

## [第 19 課｜文字辨識與文件理解 · OCR & Document Understanding](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/19-ocr-document-understanding/docs/en.md)

辨認掃描頁上的單字只是第一步，還需知道它屬於哪一列、哪個欄位。這堂將文字位置、辨識結果與版面結構放在一起看，方便追查表格數字明明正確卻配錯欄名的問題。合併儲存格是常見的驗證案例。教材列出的練習語言包括 Python，另附[prompt-ocr-stack-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/19-ocr-document-understanding/outputs/prompt-ocr-stack-picker.md)、[skill-ctc-decoder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/19-ocr-document-understanding/outputs/skill-ctc-decoder.md)。

## [第 20 課｜以圖搜圖與距離學習 · Image Retrieval & Metric Learning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/20-image-retrieval-metric/docs/en.md)

搜尋相似商品時，理想結果可能需要忽略背景，卻保留款式與材質差異。本課介紹如何將圖片映射到向量空間，並透過正反樣本調整距離，讓相似度更符合實際查詢目的。同款不同顏色的商品尤其適合作為對照。官方範例使用 Python，搭配[prompt-retrieval-loss-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/20-image-retrieval-metric/outputs/prompt-retrieval-loss-picker.md)、[skill-recall-at-k-runner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/20-image-retrieval-metric/outputs/skill-recall-at-k-runner.md)。

## [第 21 課｜關鍵點與姿態估計 · Keypoint Detection & Pose Estimation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/21-keypoint-pose/docs/en.md)

用肩膀、手肘和手腕的位置可以描述手臂動作，比單一人物方框提供更多細節。本課介紹關鍵點預測與骨架連接，並可觀察遮擋或多人重疊時，哪些點容易串到另一個人身上。本課可參考的語言有 Python，另可查閱[prompt-pose-stack-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/21-keypoint-pose/outputs/prompt-pose-stack-picker.md)、[skill-heatmap-to-coords](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/21-keypoint-pose/outputs/skill-heatmap-to-coords.md)。

## [第 22 課｜三維高斯潑濺 · 3D Gaussian Splatting from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md)

多個具有位置、大小、方向與顏色的高斯分布，可以從不同角度投影成一張場景圖。觀察遠近物件如何重疊，以及視角改變時的邊界細節，有助理解這種場景表示的特性。想對照實作時，可看 Python 範例，配套文件有[prompt-3dgs-capture-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/22-3d-gaussian-splatting/outputs/prompt-3dgs-capture-planner.md)、[skill-3dgs-export-router](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/22-3d-gaussian-splatting/outputs/skill-3dgs-export-router.md)。

## [第 23 課｜擴散Transformer與直線化流 · Diffusion Transformers & Rectified Flow](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md)

生成模型可以用 Transformer 處理影像區塊，也可以改變從雜訊走向樣本的路徑。這堂把網路架構與學習目標分開，幫助比較不同設計對生成步數和畫面品質的影響。這堂的程式示例採用 Python，延伸材料有[prompt-dit-model-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/23-diffusion-transformers-rectified-flow/outputs/prompt-dit-model-picker.md)、[skill-rectified-flow-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/23-diffusion-transformers-rectified-flow/outputs/skill-rectified-flow-trainer.md)。

## [第 24 課｜開放詞彙分割 · SAM 3 & Open-Vocabulary Segmentation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/24-sam3-open-vocab-segmentation/docs/en.md)

描述畫面中想選出的物體，再取得對應輪廓，是文字引導分割常見的使用方式。本課以 SAM 3 為主題，適合比較模糊類別、具體外觀描述與多個相似物件同時出現時的結果。依官方目錄，本課使用 Python，隨課附上[prompt-open-vocab-stack-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/24-sam3-open-vocab-segmentation/outputs/prompt-open-vocab-stack-picker.md)、[skill-concept-prompt-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/24-sam3-open-vocab-segmentation/outputs/skill-concept-prompt-designer.md)。

## [第 25 課｜視覺語言模型 · Vision-Language Models (ViT-MLP-LLM)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/25-vision-language-models/docs/en.md)

圖片經過視覺編碼器形成特徵，接著透過投影層轉成語言模型能接收的表示。從圖片問答拆解這三部分，可以區分看錯物體、圖文對應錯誤與回答時自行補充內容的情況。可從需要計數的圖片觀察錯誤來自哪一步。教材列出的練習語言包括 Python，另附[prompt-vlm-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/25-vision-language-models/outputs/prompt-vlm-selector.md)、[skill-cmer-monitor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/25-vision-language-models/outputs/skill-cmer-monitor.md)。

## [第 26 課｜單目深度估計 · Monocular Depth & Geometry Estimation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/26-monocular-depth/docs/en.md)

僅憑一張照片，模型可以從遮擋、透視和物體大小推測前後位置。這堂提醒讀者區分相對遠近和真實距離，特別是在缺乏已知尺寸參照時，畫面看起來立體仍可能有比例誤差。比較兩個已知距離的物件有助檢查尺度。官方範例使用 Python，搭配[prompt-depth-model-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/26-monocular-depth/outputs/prompt-depth-model-picker.md)、[skill-depth-to-pointcloud](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/26-monocular-depth/outputs/skill-depth-to-pointcloud.md)。

## [第 27 課｜多物件追蹤 · Multi-Object Tracking & Video Memory](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/27-multi-object-tracking/docs/en.md)

逐張影格辨認車輛後，還要確認同一台車在下一張圖中的身分。這堂介紹跨影格配對與記憶的作用，方便觀察兩台車交會、短暫消失又重新出現時，追蹤編號如何發生錯置。本課可參考的語言有 Python、Rust，另可查閱[prompt-tracker-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/27-multi-object-tracking/outputs/prompt-tracker-picker.md)、[skill-mot-evaluator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/27-multi-object-tracking/outputs/skill-mot-evaluator.md)。

## [第 28 課｜世界模型與影片擴散 · World Models & Video Diffusion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md)

模型若能根據目前畫面和動作預測後續狀態，就可用於模擬不同選擇造成的變化。比較生成影片時，除了畫面流暢，還要確認物體位置、遮擋關係與動作後果是否隨時間一致。想對照實作時，可看 Python 範例，配套文件有[prompt-video-model-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/28-world-models-video-diffusion/outputs/prompt-video-model-picker.md)、[skill-physical-plausibility-checks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/04-computer-vision/28-world-models-video-diffusion/outputs/skill-physical-plausibility-checks.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
