---
title: AI Engineering from Scratch · Phase 06
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 6
lesson_count: 17
---

# AI Engineering from Scratch｜階段 06．語音與音訊（17 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜波形與取樣 · Audio Fundamentals: Waveforms, Sampling, FFT](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md)

聲音進入電腦時會以固定間隔記錄振幅。這堂比較取樣頻率、時間波形與快速傅立葉轉換的結果，幫助理解為何同一段錄音轉換規格後，某些高頻細節可能消失。教材列出的練習語言包括 Python、TypeScript、Julia，另附[skill-audio-loader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/01-audio-fundamentals/outputs/skill-audio-loader.md)。

## [第 02 課｜聲譜圖與梅爾尺度 · Spectrograms, Mel Scale & Audio Features](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md)

將錄音切成短時間窗，再把每段的頻率能量排成圖，就能看到聲音如何隨時間改變。梅爾尺度進一步調整頻率間隔，讓讀者理解語音模型常用特徵和人耳感受的關聯。官方範例使用 Python、TypeScript、Julia，搭配[skill-feature-extractor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/02-spectrograms-mel-features/outputs/skill-feature-extractor.md)。

## [第 03 課｜音訊分類 · Audio Classification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/03-audio-classification/docs/en.md)

一段錄音可能同時有人聲、背景音樂和車流。這堂介紹如何從聲音片段判斷事件類別，並可比較只允許一種標籤與允許多種標籤時，對混合音源的處理差異。本課可參考的語言有 Python、TypeScript，另可查閱[skill-classifier-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/03-audio-classification/outputs/skill-classifier-designer.md)。

## [第 04 課｜自動語音辨識 · Speech Recognition (ASR)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/04-speech-recognition-asr/docs/en.md)

把連續語音轉成文字，需要處理語速、口音、停頓與背景聲。對照原音和逐字稿中的漏字、插字與替換錯誤，可以分辨是收音不清楚、切段有誤或專有名詞辨認失準。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-asr-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/04-speech-recognition-asr/outputs/skill-asr-picker.md)。

## [第 05 課｜Whisper架構與微調 · Whisper: Architecture & Fine-Tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md)

從語音特徵進入編碼器，到文字解碼器輸出逐字稿，這堂說明 Whisper 的主要步驟。若特定領域的人名常被辨錯，可以評估成對音檔與人工校正文稿對微調的幫助。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-whisper-tuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/05-whisper-architecture-finetuning/outputs/skill-whisper-tuner.md)。

## [第 06 課｜說話者辨識與驗證 · Speaker Recognition & Verification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md)

從一群已知說話者中找出最可能的人，和判斷聲音是否符合某個指定身分，分別是兩種不同任務。比較錄音裝置和背景環境的差異，有助理解相似分數與判斷門檻的限制。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-speaker-verifier](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/06-speaker-recognition-verification/outputs/skill-speaker-verifier.md)。

## [第 07 課｜文字轉語音 · Text-to-Speech (TTS)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/07-text-to-speech/docs/en.md)

同一句文字念出來可能有不同的停頓、重音與語氣。本課介紹從文字處理到產生聲音的流程，適合拿日期、縮寫和中英混合句檢查發音是否正確，以及節奏是否便於聆聽。教材列出的練習語言包括 Python、TypeScript，另附[skill-tts-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/07-text-to-speech/outputs/skill-tts-designer.md)。

## [第 08 課｜語音複製與轉換 · Voice Cloning & Voice Conversion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md)

這堂區分依照文字合成特定音色，與改變現有錄音聲音特質的任務。以自己錄製並同意使用的旁白為例，可以分辨語句內容、口音、音高與節奏有哪些部分被保留。官方範例使用 Python、TypeScript，搭配[skill-voice-cloner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/08-voice-cloning-conversion/outputs/skill-voice-cloner.md)。

## [第 09 課｜音樂生成 · Music Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/09-music-generation/docs/en.md)

音樂除了單一音符，還需要在長時間內保持節拍、和聲與段落關係。比較短旋律和完整樂段，可以觀察模型能否延續先前的主題，以及生成結果是否出現不自然的重複。本課可參考的語言有 Python、TypeScript，另可查閱[skill-music-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/09-music-generation/outputs/skill-music-designer.md)。

## [第 10 課｜音訊語言模型 · Audio-Language Models](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/10-audio-language-models/docs/en.md)

問一段錄音中誰在說話和背景發生了什麼，單靠逐字稿未必能回答。本課介紹把聲音表示與文字問題放在一起處理的方式，並可比較語音內容與環境聲理解的差異。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-alm-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/10-audio-language-models/outputs/skill-alm-picker.md)。

## [第 11 課｜即時音訊處理 · Real-Time Audio Processing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md)

即時通話無法等整段錄音結束才開始處理。這堂介紹如何分批接收聲音、暫存資料並持續輸出，理解緩衝區太小容易中斷、太大則增加等待時間的取捨。測量時可以分別記錄首段延遲與播放穩定度。這堂的程式示例採用 Python、Rust，延伸材料有[skill-realtime-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/11-real-time-audio-processing/outputs/skill-realtime-pipeline.md)。

## [第 12 課｜語音助理流程 · Build a Voice Assistant Pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md)

從收音、辨識、理解需求到生成回答和播放語音，各階段都可能產生延遲或錯誤。若助理答非所問，可先比對逐字稿和原始問題，再檢查回應內容與播放是否一致。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-voice-assistant-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/12-voice-assistant-pipeline/outputs/skill-voice-assistant-architect.md)。

## [第 13 課｜神經音訊編碼器 · Neural Audio Codecs — EnCodec, SNAC, Mimi, DAC](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md)

EnCodec、SNAC、Mimi 和 DAC 都涉及將連續聲音壓縮成較短的表示。這堂適合比較資料量、還原品質與時間解析度，理解語音模型處理長錄音時如何控制輸入長度。教材列出的練習語言包括 Python、TypeScript，另附[skill-codec-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/13-neural-audio-codecs/outputs/skill-codec-picker.md)。

## [第 14 課｜人聲活動與輪流發言 · Voice Activity Detection & Turn-Taking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md)

偵測到安靜片段未必代表說話者已經講完，短暫停頓可能只是在思考。這堂將人聲偵測和發言結束判斷分開，幫助分析語音助理為何插話或等待過久。多人輪流發言時也要留意短促的附和聲。官方範例使用 Python、TypeScript、Rust，搭配[skill-vad-tuner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/outputs/skill-vad-tuner.md)。

## [第 15 課｜串流語音對語音 · Streaming Speech-to-Speech — Moshi, Hibiki](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/docs/en.md)

Moshi 和 Hibiki 等模型呈現持續接收聲音並陸續輸出語音的可能。對照一般逐段辨識再合成的流程，可以觀察第一個聲音出現的時間，以及重疊發言和語氣延續的處理差異。本課可參考的語言有 Python、TypeScript，另可查閱[skill-duplex-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/outputs/skill-duplex-pipeline.md)。

## [第 16 課｜合成語音辨識與浮水印 · Voice Anti-Spoofing & Audio Watermarking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md)

辨識音訊是否經過合成，和檢查是否帶有特定來源標記，是兩種不同的證據。這堂可用來理解壓縮、轉錄音或背景噪音對判讀的影響，避免用單一分數直接斷定來源。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-spoof-defender](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/outputs/skill-spoof-defender.md)。

## [第 17 課｜音訊評估 · Audio Evaluation — WER, MOS, MMAU, Leaderboards](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md)

語音辨識可以檢查字詞錯誤率，合成品質常需聽者評分，跨任務理解則有不同測驗。這堂比較 WER、MOS 與 MMAU 代表的面向，提醒讀者先確認排行榜使用的語言和情境。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-audio-evaluator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/06-speech-and-audio/17-audio-evaluation-metrics/outputs/skill-audio-evaluator.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
