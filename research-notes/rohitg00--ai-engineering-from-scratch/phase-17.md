---
title: "AI Engineering from Scratch · Phase 17 基礎設施與正式服務"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 29
---

# AI Engineering from Scratch｜階段 17．基礎設施與正式服務（29 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-17)

## [第 01 課｜Managed LLM Platforms — Bedrock, Azure OpenAI, Vertex AI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/01-managed-llm-platforms/docs/en.md)

這堂課比較幾個託管語言模型平台。若團隊已在特定雲端服務上管理資料，可以從可選模型、身分控制、區域與連線方式等角度，理解選用服務會影響哪些工作。這課列有 Python, TypeScript 教材，另附配套教材 [managed-platform-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/01-managed-llm-platforms/outputs/skill-managed-platform-picker.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜Inference Platform Economics — Fireworks, Together, Baseten, Modal](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/02-inference-platform-economics/docs/en.md)

同一款模型在不同平台上可能有不同的計費單位與保留資源方式。這課比較多家推論服務，從使用頻率、流量尖峰和閒置時間思考按次付費與固定容量各適合什麼情境。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [inference-platform-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/02-inference-platform-economics/outputs/skill-inference-platform-picker.md)。

## [第 03 課｜GPU Autoscaling on Kubernetes — Karpenter, KAI Scheduler](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/docs/en.md)

突然有許多使用者同時提交大型工作時，圖形處理器的供應速度會影響等待時間。本課介紹 Kubernetes 環境的資源排程與自動擴充，觀察工作如何被安排到合適的設備。除了 Python, TypeScript 的課堂材料，也可在 [gpu-autoscaler-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/outputs/skill-gpu-autoscaler-plan.md) 查看這一課另行提供的配套教材。

## [第 04 課｜Serving Engine Internals — PagedAttention, Continuous Batching, Chunked Prefill](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/04-vllm-serving-internals/docs/en.md)

多位使用者的請求有長有短，全部一起等待可能浪費運算資源。這堂課介紹分頁式快取、持續批次處理與分段預填，理解推論服務如何提高設備使用率。課程目錄列出的練習語言為 Python, TypeScript, Rust。延伸材料 [vllm-scheduler-reader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/04-vllm-serving-internals/outputs/skill-vllm-scheduler-reader.md) 收在這堂課的輸出資料夾。

## [第 05 課｜EAGLE-3 Speculative Decoding in Production](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md)

推測解碼會先產生候選文字，再讓目標模型驗證。本課以 EAGLE-3 討論正式服務中可能省下的運算時間，以及候選被接受的比例如何影響整體效益。這課列有 Python, TypeScript 教材，另附配套教材 [eagle3-rollout](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/outputs/skill-eagle3-rollout.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜Prefix-Cache Serving — RadixAttention and KV Reuse](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/06-sglang-radixattention/docs/en.md)

若每個問題都帶著相同的長篇文件，重複計算共同開頭會增加成本。這一課介紹前綴快取和重用先前計算結果的方法，說明資料或規則改變後為何需要重新確認。原課程以 Python, TypeScript, Rust 為例，想看課後如何應用，可一併閱讀配套教材 [radix-scheduler-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/06-sglang-radixattention/outputs/skill-radix-scheduler-advisor.md)。

## [第 07 課｜Hardware-Specialized Inference Compilation — FP8 and NVFP4 on Blackwell](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md)

不同運算硬體支援的數值精度與最佳化方式各不相同。本課從 Blackwell 平台談到低精度編譯，說明為何相同模型換到新設備時仍需核對速度和輸出品質。除了 Python, TypeScript 的課堂材料，也可在 [trtllm-blackwell-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/outputs/skill-trtllm-blackwell-advisor.md) 查看這一課另行提供的配套教材。

## [第 08 課｜Inference Metrics — TTFT, TPOT, ITL, Goodput, P99](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/08-inference-metrics-goodput/docs/en.md)

「回應很快」可能代表很快看到第一個字，也可能指整份回答很快完成。本課介紹首字等待時間、文字間隔與長尾延遲等指標，幫助讀者比較不同使用經驗。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [slo-goodput-gate](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/08-inference-metrics-goodput/outputs/skill-slo-goodput-gate.md) 收在這堂課的輸出資料夾。

## [第 09 課｜Production Quantization — AWQ, GPTQ, GGUF, FP8, NVFP4](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/09-production-quantization/docs/en.md)

模型量化能減少需要保存和讀取的資料，但不同方法會影響硬體相容性與精度。這堂課比較常見量化方案，說明如何用相同問題檢查節省空間後的輸出是否仍可接受。這課列有 Python, TypeScript 教材，另附配套教材 [quantization-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/09-production-quantization/outputs/skill-quantization-picker.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜Cold Start Mitigation for Serverless LLMs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/10-cold-start-mitigation/docs/en.md)

平常很少使用的模型服務，第一次請求往往得等環境啟動和權重載入。這課討論如何縮短冷啟動時間，並比較維持少量預備資源與完全按需啟動的費用差異。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [cold-start-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/10-cold-start-mitigation/outputs/skill-cold-start-planner.md)。

## [第 11 課｜Multi-Region LLM Serving and KV Cache Locality](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md)

跨地區服務要兼顧網路距離和既有快取的位置。這一課說明為什麼把同一段對話送給距離最近的機房，有時仍會因先前計算結果留在其他地區而增加等待。除了 Python, TypeScript 的課堂材料，也可在 [multi-region-router](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/11-multi-region-kv-locality/outputs/skill-multi-region-router.md) 查看這一課另行提供的配套教材。

## [第 12 課｜Edge Inference — ANE, Hexagon, WebGPU, Jetson](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/12-edge-inference/docs/en.md)

本機推論可能在手機、瀏覽器或小型裝置上進行。這堂課比較不同設備的運算介面與限制，說明模型大小、用電和記憶體如何影響在沒有網路時能完成的工作。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [edge-target-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/12-edge-inference/outputs/skill-edge-target-picker.md) 收在這堂課的輸出資料夾。

## [第 13 課｜LLM Observability Stack Selection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/13-llm-observability/docs/en.md)

挑選模型服務監測工具時，可以先問自己需要查看個別請求、彙整計費資訊，還是比較回答品質。這課介紹不同觀察需求與資料保存方式如何影響整套工具的選擇。這課列有 Python, TypeScript 教材，另附配套教材 [observability-stack](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/13-llm-observability/outputs/skill-observability-stack.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜Prompt Caching and Semantic Caching Economics](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md)

這課比較重複使用相同提示的運算結果，和把語意相近的問題視為相同查詢。以客服問答為例，兩題雖然措辭接近，若適用的日期不同，直接共用答案就可能出錯。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [cache-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/14-prompt-semantic-caching/outputs/skill-cache-auditor.md)。

## [第 15 課｜Batch APIs — the 50% Discount as Industry Standard](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/15-batch-apis/docs/en.md)

大量任務不要求立刻回應時，批次服務可能提供較低費率。這堂課以教材中的折扣情境比較等待時間、重跑成本和交件期限，實際費率仍需查看各服務當期方案。除了 Python, TypeScript 的課堂材料，也可在 [batch-triager](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/15-batch-apis/outputs/skill-batch-triager.md) 查看這一課另行提供的配套教材。

## [第 16 課｜Model Routing as a Cost-Reduction Primitive](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/16-model-routing/docs/en.md)

簡單分類和長篇分析可以分別交給不同成本的模型。這課介紹如何依請求複雜度和品質要求安排路由，並估計第一次答錯、需要再交給其他模型處理時的總成本。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [router-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/16-model-routing/outputs/skill-router-plan.md) 收在這堂課的輸出資料夾。

## [第 17 課｜Disaggregated Prefill/Decode — NVIDIA Dynamo and llm-d](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md)

長文件讀取和逐步生成回答對硬體的需求不同。這堂課討論將兩個階段拆給不同運算資源的做法，觀察中間狀態的傳輸時間是否抵銷分工帶來的好處。這課列有 Python, TypeScript 教材，另附配套教材 [disaggregation-decider](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/outputs/skill-disaggregation-decider.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜Production Serving Stack — KV Offloading and Cache-Aware Routing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md)

當顯示卡記憶體空間有限，部分對話快取可以移往其他儲存位置。本課介紹快取移轉及依快取位置分配請求的關係，說明資料搬移與重新計算各會付出哪些代價。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [vllm-stack-decider](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/outputs/skill-vllm-stack-decider.md)。

## [第 19 課｜AI Gateways — LiteLLM, Portkey, Kong, Bifrost](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/19-ai-gateways/docs/en.md)

統一閘道能讓應用透過共同入口使用多種模型服務。這堂課比較相關工具的用途，介紹請求如何分流、用量如何記錄，以及主要服務無法使用時有哪些備援方式。除了 Python, TypeScript 的課堂材料，也可在 [gateway-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/19-ai-gateways/outputs/skill-gateway-picker.md) 查看這一課另行提供的配套教材。

## [第 20 課｜Shadow, Canary, and Progressive Deployment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md)

模型更新前，可以先讓新版本接收一份影子請求，再逐步開放給少數使用者。這一課比較不同部署方式，說明怎麼觀察品質變化，必要時縮小影響範圍或退回舊版。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [rollout-runbook](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/20-shadow-canary-progressive/outputs/skill-rollout-runbook.md) 收在這堂課的輸出資料夾。

## [第 21 課｜A/B Testing LLM Features — GrowthBook and Statsig](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/21-ab-testing-llm-features/docs/en.md)

新功能讓回答變長，未必幫使用者更快完成工作。本課介紹如何設計兩組版本的比較，從使用者分組、評估期間與成效指標，理解哪些差異可能來自模型以外的因素。這課列有 Python, TypeScript, Julia 教材，另附配套教材 [ab-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/21-ab-testing-llm-features/outputs/skill-ab-plan.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜Load Testing LLM APIs — k6, LLMPerf, GenAI-Perf](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/22-load-testing-llm-apis/docs/en.md)

模型服務可能在單人使用時很順暢，遇到大量長文件便開始排隊。這課介紹負載測試工具與情境設計，說明要如何同時觀察請求長度、並行人數和失敗比例。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [load-test-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/22-load-testing-llm-apis/outputs/skill-load-test-plan.md)。

## [第 23 課｜SRE for AI — Multi-Agent Incident Response](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md)

服務發生異常時，代理可以分別協助彙整紀錄、比對近期變更和通知相關人員。這堂課討論多代理如何參與事件處理，並釐清哪些處置需要人員核准與後續確認。除了 Python, TypeScript 的課堂材料，也可在 [ai-sre-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/23-sre-for-ai/outputs/skill-ai-sre-plan.md) 查看這一課另行提供的配套教材。

## [第 24 課｜Chaos Engineering for LLM Production](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md)

這堂課介紹如何在受控測試環境模擬服務中斷或回應過慢，觀察應用是否仍能提供必要功能。可以比較備援切換、排隊與回報暫停等做法對使用者的影響。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [chaos-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/24-chaos-engineering-llm/outputs/skill-chaos-plan.md) 收在這堂課的輸出資料夾。

## [第 25 課｜Security — Secrets, PII Scrubbing, Audit Logs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md)

模型請求紀錄可能同時出現認證資訊和可辨識個人的內容。這課討論如何分開管理憑證、減少紀錄敏感內容，同時保留足夠資訊讓管理者查明誰在何時使用服務。這課列有 Python, TypeScript 教材，另附配套教材 [llm-security-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/25-security-secrets-audit/outputs/skill-llm-security-plan.md)，方便把相同問題帶回自己的使用情境。

## [第 26 課｜Compliance — SOC 2, HIPAA, GDPR, EU AI Act, ISO 42001](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md)

這堂課並列多種規範、查核制度和管理標準，協助讀者認識它們分別關心哪些資料及組織流程。可用來建立閱讀相關文件的背景，實際適用性仍要依情境另行查證。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [compliance-matrix](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/26-compliance-frameworks/outputs/skill-compliance-matrix.md)。

## [第 27 課｜FinOps for LLMs — Unit Economics and Multi-Tenant Attribution](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/27-finops-llms/docs/en.md)

多個團隊共用模型服務時，只看月底總金額很難知道費用來自哪項工作。本課介紹如何依使用者、租戶或成功任務分攤成本，並辨識重試與閒置資源帶來的額外支出。除了 Python, TypeScript 的課堂材料，也可在 [finops-plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/27-finops-llms/outputs/skill-finops-plan.md) 查看這一課另行提供的配套教材。

## [第 28 課｜Self-Hosted Serving Selection — Matching Engine to Hardware and Scale](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/28-self-hosted-serving-selection/docs/en.md)

決定自行架設模型服務時，設備種類、模型大小和同時上線人數都會限制可用的推論引擎。這課討論如何先描述需求，再用代表性的工作量比較不同組合的表現。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [engine-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/28-self-hosted-serving-selection/outputs/skill-engine-picker.md) 收在這堂課的輸出資料夾。

## [第 29 課｜Model Demo Interfaces — From a Function to a Shareable App](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md)

把本機可執行的模型包成別人能試用的介面，需要設計輸入、等待狀態與結果展示。這堂課從單一功能延伸到可分享的示範應用，讓讀者看見試用者真正需要哪些操作。這課列有 Python, TypeScript 教材，另附配套教材 [demo-interface-checklist](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/17-infrastructure-and-production/29-model-demo-interfaces/outputs/skill-demo-interface-checklist.md)，方便把相同問題帶回自己的使用情境。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
