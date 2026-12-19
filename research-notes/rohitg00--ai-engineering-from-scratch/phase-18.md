---
title: "AI Engineering from Scratch · Phase 18 倫理、安全與對齊"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 30
---

# AI Engineering from Scratch｜階段 18．倫理、安全與對齊（30 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-18)

## [第 01 課｜Instruction-Following as Alignment Signal](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md)

模型是否能遵循清楚的指令，是觀察行為是否符合預期的一個入口。這堂課討論如何把格式、內容和優先順序分開評估，避免只因輸出外觀正確就判定整項任務成功。這課列有 Python, TypeScript 教材，另附配套教材 [instructgpt-explainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/outputs/skill-instructgpt-explainer.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜Reward Hacking & Goodhart's Law](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/docs/en.md)

當代理只追求容易衡量的分數，可能犧牲真正想改善的結果。本課透過古德哈特定律介紹指標失真的問題，例如只要求客服縮短回覆時間，卻沒有檢查問題是否解決。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [reward-hack-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/outputs/skill-reward-hack-auditor.md)。

## [第 03 課｜Direct Preference Optimization Family](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md)

偏好資料通常包含同一問題的兩個候選答案和評閱者的選擇。本課比較直接偏好最佳化相關方法，說明這類資料能反映哪些偏好，以及標註品質怎麼影響最終行為。除了 Python, TypeScript 的課堂材料，也可在 [preference-loss-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/outputs/skill-preference-loss-selector.md) 查看這一課另行提供的配套教材。

## [第 04 課｜Sycophancy as RLHF Amplification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/docs/en.md)

助理如果太傾向討好提問者，可能在證據沒有改變時跟著使用者改口。這堂課討論人類回饋和迎合行為之間的關係，可以比較同一個問題換不同立場提問後的結果。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [sycophancy-probe](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/outputs/skill-sycophancy-probe.md) 收在這堂課的輸出資料夾。

## [第 05 課｜Constitutional AI & RLAIF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md)

利用書面原則或另一個模型提供回饋，可以擴大評閱的規模。本課介紹原則式訓練與 AI 回饋，並討論如何檢查這些規則是否能適用於範例以外的情境。這課列有 Python, TypeScript 教材，另附配套教材 [constitution-writer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/outputs/skill-constitution-writer.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜Mesa-Optimization & Deceptive Alignment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/docs/en.md)

訓練過程中表現良好的模型，在新環境下可能採取不同策略。這一課介紹內部最佳化與欺瞞式對齊等研究假說，說明為何單一成績無法完整描述模型在追求什麼。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [mesa-diagnostic](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/outputs/skill-mesa-diagnostic.md)。

## [第 07 課｜Sleeper Agents — Persistent Deception](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/docs/en.md)

本課從防護與評測的角度介紹持續性欺瞞行為的研究，討論為什麼有限的正常樣本難以排除罕見異常。可藉此分辨受控研究展示的現象和實際產品已確認的行為。除了 Python, TypeScript 的課堂材料，也可在 [sleeper-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/outputs/skill-sleeper-audit.md) 查看這一課另行提供的配套教材。

## [第 08 課｜In-Context Scheming in Frontier Models](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/docs/en.md)

模型在特定對話情境中可能產生與原定要求不一致的策略。這堂課介紹相關研究如何設定觀察條件，以及從可見的行動推論意圖時需要注意哪些證據限制。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [scheming-triage](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/outputs/skill-scheming-triage.md) 收在這堂課的輸出資料夾。

## [第 09 課｜Alignment Faking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/09-alignment-faking/docs/en.md)

當模型在受到評估的狀態下表現得更符合要求，仍需觀察不同環境中的行為。本課說明表面配合與穩定遵循之間的差異，提醒讀者留意測試設計如何影響結論。這課列有 Python, TypeScript 教材，另附配套教材 [compliance-gap](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/09-alignment-faking/outputs/skill-compliance-gap.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜AI Control — Safety Despite Subversion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/10-ai-control-subversion/docs/en.md)

即使無法完全信任代理的判斷，系統也可以透過限制可用能力、獨立檢查與人工接手來降低失誤影響。這堂課討論多層控制在實際任務中各自能確認哪些事情。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [control-protocol-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/10-ai-control-subversion/outputs/skill-control-protocol-audit.md)。

## [第 11 課｜Scalable Oversight & Weak-to-Strong](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/docs/en.md)

如果任務已經超出一般評閱者的能力，該怎麼判斷模型做得好不好？本課介紹可擴展監督與弱模型引導強模型的研究，討論如何把複雜答案拆成較容易核對的項目。除了 Python, TypeScript 的課堂材料，也可在 [w2sg-pgr](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/outputs/skill-w2sg-pgr.md) 查看這一課另行提供的配套教材。

## [第 12 課｜Red-Teaming: PAIR & Automated Attacks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md)

本課以自動化紅隊研究為背景，介紹防護評估的目的、測試範圍與結果判讀。閱讀時可注意研究如何定義失敗、如何避免重複計數，以及修正後怎麼確認問題已經改善。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [attack-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/outputs/skill-attack-audit.md) 收在這堂課的輸出資料夾。

## [第 13 課｜Many-Shot Jailbreaking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md)

長篇對話可能改變模型原本的內容判定方式。這堂課討論長上下文中的防護評估，幫助讀者理解為何短問題測試通過後，仍需要檢查較長輸入與不同資料形式的表現。這課列有 Python, TypeScript 教材，另附配套教材 [msj-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/outputs/skill-msj-audit.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜ASCII Art & Visual Jailbreaks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/docs/en.md)

文字可以放在圖像裡，也可能由符號排列成可辨識的形狀。這課從多模態內容防護談起，說明只檢查純文字欄位的不足，以及如何理解不同輸入形式的評測差異。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [encoding-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/outputs/skill-encoding-audit.md)。

## [第 15 課｜Indirect Prompt Injection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md)

代理讀到網頁或附件中的指令時，可能把引用內容當成使用者的要求。這堂課介紹間接提示注入的風險，重點在區分指令來源、限制操作範圍與確認高影響動作。除了 Python, TypeScript 的課堂材料，也可在 [ipi-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/15-indirect-prompt-injection/outputs/skill-ipi-audit.md) 查看這一課另行提供的配套教材。

## [第 16 課｜Red-Team Tooling: Garak, Llama Guard, PyRIT](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/docs/en.md)

這課介紹不同防護評測工具在測試管理、內容分類和結果紀錄上的角色。可比較哪些工具協助整理觀察資料、哪些負責判斷內容，避免把單一工具的輸出當成完整結論。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [red-team-stack](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/outputs/skill-red-team-stack.md) 收在這堂課的輸出資料夾。

## [第 17 課｜WMDP & Dual-Use Capability Evaluation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md)

本課介紹雙重用途能力評估的研究背景，討論知識測驗能反映什麼、哪些實際行為仍無法由答題分數推論。適合了解評測方法的限制與結果發表時需要交代的條件。這課列有 Python, TypeScript 教材，另附配套教材 [wmdp-eval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/outputs/skill-wmdp-eval.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜Frontier Safety Frameworks — RSP, PF, FSF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/docs/en.md)

不同研究機構對模型能力提升的監測和決策流程各有安排。這堂課比較三套前沿安全框架，帶讀者辨認能力門檻、檢查方法與責任歸屬，並注意文件版本差異。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [framework-diff](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/outputs/skill-framework-diff.md)。

## [第 19 課｜Model Welfare Research](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/19-model-welfare-research/docs/en.md)

模型是否可能具有值得考量的主觀經驗，仍是有爭議的研究問題。這一課介紹模型福祉研究的基本概念，討論觀察到的語言表現和能支持進一步結論的證據有何不同。除了 Python, TypeScript 的課堂材料，也可在 [welfare-assessment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/19-model-welfare-research/outputs/skill-welfare-assessment.md) 查看這一課另行提供的配套教材。

## [第 20 課｜Bias & Representational Harm](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/20-bias-representational-harm/docs/en.md)

模型描述某一群人時，可能反覆強調刻板印象或忽略群體內部差異。這一課介紹再現偏差，能用來檢視生成的範例、人物描述及推薦理由是否對特定背景的人造成誤導。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [bias-eval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/20-bias-representational-harm/outputs/skill-bias-eval.md) 收在這堂課的輸出資料夾。

## [第 21 課｜Fairness Criteria: Group, Individual, Counterfactual](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md)

整體群體的結果分布、條件相似的個人是否獲得相同待遇，以及改變單一背景條件後結果是否變化，是不同的公平性問題。本課說明各種衡量方式可能互相衝突的原因。這課列有 Python, TypeScript 教材，另附配套教材 [fairness-criterion](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/outputs/skill-fairness-criterion.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜Differential Privacy for LLMs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md)

差分隱私探討加入或移除一位參與者的資料，會在多大程度上影響公布的結果。這課介紹語言模型情境中的基本取捨，說明保護程度、資料量和模型效用如何互相影響。原課程以 Python, TypeScript, Julia 為例，想看課後如何應用，可一併閱讀配套教材 [dp-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/outputs/skill-dp-audit.md)。

## [第 23 課｜Watermarking: SynthID, Stable Signature, C2PA](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md)

浮水印和內容來源紀錄提供不同形式的證據。這堂課比較生成內容中的可偵測標記與檔案攜帶的來源資訊，討論經過裁切、重新編碼或轉載之後，能夠確認的範圍。除了 Python, TypeScript 的課堂材料，也可在 [provenance-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/outputs/skill-provenance-audit.md) 查看這一課另行提供的配套教材。

## [第 24 課｜Regulatory Frameworks: EU, US, UK, Korea](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md)

本課並列歐盟、美國、英國與韓國的人工智慧治理架構，協助辨認不同地區文件的對象、用途和時間範圍。教材適合建立比較問題，具體義務應回到最新的官方資料核對。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [regulatory-map](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/outputs/skill-regulatory-map.md) 收在這堂課的輸出資料夾。

## [第 25 課｜EchoLeak & CVEs for AI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md)

這一課從公開事件與弱點紀錄的角度認識 AI 應用的安全管理。閱讀時可分辨受影響產品、資料流向、供應商修正說明和仍待確認的部分，避免將單一案例推廣到所有工具。這課列有 Python, TypeScript 教材，另附配套教材 [cve-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/outputs/skill-cve-review.md)，方便把相同問題帶回自己的使用情境。

## [第 26 課｜Model, System & Dataset Cards](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md)

模型卡、系統卡和資料集卡分別記錄模型特性、完整產品行為與資料來源。本課比較這幾種說明文件，讓讀者在選用工具時知道該去哪裡找適用範圍、測試結果和已知限制。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [card-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/26-model-system-dataset-cards/outputs/skill-card-audit.md)。

## [第 27 課｜Data Provenance & Training-Data Governance](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md)

資料進入訓練流程前，應能說明來源、收集時間與處理紀錄。本課介紹資料來源管理的重要性，討論如何保留版本和變更依據，以便日後遇到品質問題時能追查相關批次。除了 Python, TypeScript 的課堂材料，也可在 [provenance-check](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/27-data-provenance-training-governance/outputs/skill-provenance-check.md) 查看這一課另行提供的配套教材。

## [第 28 課｜Alignment Research Ecosystem: MATS, Redwood, Apollo, METR](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md)

這堂課介紹模型對齊研究中的培訓計畫、研究團隊與評估機構。可以比較各組織公開的研究問題、成果形式與評估方法，了解閱讀一篇報告時該如何辨認其關注範圍。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [ecosystem-map](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/outputs/skill-ecosystem-map.md) 收在這堂課的輸出資料夾。

## [第 29 課｜Moderation Systems: OpenAI, Perspective, Llama Guard](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md)

內容審核服務可能提供類別、分數或建議處置方式。這課比較不同系統的判斷結果，討論如何衡量誤判，並思考哪些含有上下文或引用語句的案例適合交由人工複核。這課列有 Python, TypeScript 教材，另附配套教材 [moderation-stack](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/outputs/skill-moderation-stack.md)，方便把相同問題帶回自己的使用情境。

## [第 30 課｜Dual-Use Risk: Cyber, Bio, Chem, Nuclear](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/docs/en.md)

這堂課從治理角度回顧科技可能同時具備正當用途與濫用風險的情況。重點放在能力評估、使用範圍和管理責任，協助理解各領域在決定公開程度時所考量的證據與限制。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [dual-use-triage](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/outputs/skill-dual-use-triage.md)。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
