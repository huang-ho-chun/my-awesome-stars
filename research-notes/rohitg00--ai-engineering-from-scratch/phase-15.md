---
title: "AI Engineering from Scratch · Phase 15 自主系統"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 22
---

# AI Engineering from Scratch｜階段 15．自主系統（22 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-15)

## [第 01 課｜From Chatbots to Long-Horizon Agents (METR)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/01-long-horizon-agents/docs/en.md)

聊天助理通常一問一答，長期代理卻需要跨過許多步驟持續工作。本課透過 METR 的任務時間尺度介紹如何理解代理能獨立處理多長的工作，以及成功率如何隨難度變化。這課列有 Python, TypeScript 教材，另附配套教材 [horizon-reality-check](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/01-long-horizon-agents/outputs/skill-horizon-reality-check.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜STaR, V-STaR, Quiet-STaR: Self-Taught Reasoning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md)

這課對照 STaR 等幾種讓模型從自己產生的候選解答中學習的方法，討論哪些結果能提供可信的回饋，以及答對一道題目是否足以代表相似問題也能處理。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [star-loop-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/02-star-family-reasoning/outputs/skill-star-loop-reviewer.md)。

## [第 03 課｜AlphaEvolve: Evolutionary Coding Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md)

AlphaEvolve 把候選方案的產生與自動評分放在同一個循環。這堂課討論如何用明確的評估條件比較多份程式，並理解選擇標準如何影響最後留下的方案。除了 Python, TypeScript 的課堂材料，也可在 [evaluator-rigor-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/outputs/skill-evaluator-rigor-audit.md) 查看這一課另行提供的配套教材。

## [第 04 課｜Darwin Gödel Machine: Self-Modifying Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md)

Darwin Gödel Machine 研究代理能否透過修改自身組成來改善工作表現。這課介紹如何理解不同版本的關係，並思考評估環境是否足以反映真正的進步。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [dgm-evaluator-firewall](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/04-darwin-godel-machine/outputs/skill-dgm-evaluator-firewall.md) 收在這堂課的輸出資料夾。

## [第 05 課｜AI Scientist v2: Workshop-Level Research](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md)

從 AI Scientist v2 看研究工作能被拆成哪些步驟，包括提出問題、安排實驗和撰寫成果。讀者可藉此辨別一份外觀完整的報告仍需要哪些人工查核。這課列有 Python, TypeScript 教材，另附配套教材 [ai-scientist-sandbox-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/05-ai-scientist-v2/outputs/skill-ai-scientist-sandbox-review.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜Automated Alignment Research (Anthropic AAR)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/06-automated-alignment-research/docs/en.md)

如果讓代理協助進行模型對齊研究，需要防止它只挑選有利的結果。這課以自動化研究為例，討論如何保留實驗條件、比較基準與可獨立確認的觀察。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [aar-deployment-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/06-automated-alignment-research/outputs/skill-aar-deployment-review.md)。

## [第 07 課｜Recursive Self-Improvement: Capability vs Alignment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md)

代理改善自身的能力和它是否仍然遵守原定要求，是兩個需要分別評估的問題。這一課介紹反覆自我改進的概念，討論只追蹤任務分數可能漏掉的行為變化。除了 Python, TypeScript 的課堂材料，也可在 [rsi-cycle-pause-spec](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/07-recursive-self-improvement/outputs/skill-rsi-cycle-pause-spec.md) 查看這一課另行提供的配套教材。

## [第 08 課｜Bounded Self-Improvement Designs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/08-bounded-self-improvement/docs/en.md)

自動改善流程需要明確限制允許修改的部分與嘗試次數。這課討論如何用獨立評估、保留舊版本及人工確認來控制變動，避免一次失敗影響之後的全部工作。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [bounded-loop-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/08-bounded-self-improvement/outputs/skill-bounded-loop-review.md) 收在這堂課的輸出資料夾。

## [第 09 課｜Autonomous Coding Agent Landscape (SWE-bench, CodeAct)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md)

不同程式設計代理擅長的任務範圍不盡相同。這課從 SWE-bench 與 CodeAct 等例子說明如何閱讀評測結果，分辨解決指定問題和獨立完成整個專案的差異。這課列有 Python, TypeScript 教材，另附配套教材 [scaffold-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/09-coding-agent-landscape/outputs/skill-scaffold-audit.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜Permission Modes for Autonomous Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/10-claude-code-permission-modes/docs/en.md)

代理能直接採取的動作取決於使用者開放的權限。本課比較只讀、逐次詢問與有限自動執行等情境，讓讀者思考何種操作需要停下確認，何時可以交給助理自行完成。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [permission-mode-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/10-claude-code-permission-modes/outputs/skill-permission-mode-picker.md)。

## [第 11 課｜Browser Agents and Indirect Prompt Injection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/11-browser-agents/docs/en.md)

瀏覽器代理會讀到使用者沒有親自輸入的網頁文字。這一課從防護角度說明如何區分網頁資料與任務指令，確認代理不會因外部頁面內容而自行擴大操作範圍。除了 Python, TypeScript 的課堂材料，也可在 [browser-agent-trust-boundary](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/11-browser-agents/outputs/skill-browser-agent-trust-boundary.md) 查看這一課另行提供的配套教材。

## [第 12 課｜Durable Execution for Long-Running Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/12-durable-execution/docs/en.md)

耗時數小時的工作可能因網路斷線或設備重新啟動而中止。本課介紹保存進度和接續工作的方式，尤其要能判斷上一個外部動作是否已經完成，避免重複提交。課程目錄列出的練習語言為 Python, TypeScript, Go。延伸材料 [durable-execution-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/12-durable-execution/outputs/skill-durable-execution-review.md) 收在這堂課的輸出資料夾。

## [第 13 課｜Action Budgets, Iteration Caps, Cost Governors](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/13-cost-governors/docs/en.md)

長任務需要明確決定最多能花多少時間、使用多少次工具和消耗多少費用。這一課介紹不同類型的資源上限，討論其中一項先用完時，如何保留部分成果並回報。這課列有 Python, TypeScript 教材，另附配套教材 [agent-budget-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/13-cost-governors/outputs/skill-agent-budget-audit.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜Kill Switches, Circuit Breakers, Canary Tokens](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md)

本課比較手動停止、自動中斷與異常警示等保護措施。若代理反覆重試同一個失敗工作，可以檢查哪個條件會觸發中止，以及是否仍保留足夠資訊供人員查看。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [tripwire-design](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/14-kill-switches-canaries/outputs/skill-tripwire-design.md)。

## [第 15 課｜HITL: Propose-Then-Commit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/15-propose-then-commit/docs/en.md)

把提出修改方案與真正送出變更拆開，讓使用者先核對對象、內容和可能影響。這堂課介紹人工確認的設計，討論確認後資料又發生變動時是否仍適用原先的決定。除了 Python, TypeScript 的課堂材料，也可在 [hitl-design](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/15-propose-then-commit/outputs/skill-hitl-design.md) 查看這一課另行提供的配套教材。

## [第 16 課｜Checkpoints and Rollback](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md)

這堂課介紹檢查點和回復機制。以批次整理文件為例，讀者可區分哪些內容能直接回到先前版本，哪些外部動作即使還原本機檔案也需要另外處理。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [rollback-rehearsal](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/16-checkpoints-rollback/outputs/skill-rollback-rehearsal.md) 收在這堂課的輸出資料夾。

## [第 17 課｜Constitutional AI and Rule Overrides](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/17-constitutional-ai/docs/en.md)

代理收到彼此衝突的規則時，要能辨認哪些要求優先。本課透過原則式約束與例外討論，說明人工修改指令和一般輸入之間的差異，以及如何評估例外是否合理。這課列有 Python, TypeScript 教材，另附配套教材 [constitution-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/17-constitutional-ai/outputs/skill-constitution-review.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜Llama Guard and Input/Output Classification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/18-llama-guard/docs/en.md)

本課以 Llama Guard 為例，介紹在輸入和輸出兩個位置進行內容分類。可以從誤攔正常問題和放過不適當回覆兩種結果，理解選擇判定門檻的取捨。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [classifier-stack-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/18-llama-guard/outputs/skill-classifier-stack-audit.md)。

## [第 19 課｜Anthropic Responsible Scaling Policy v3.0](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md)

本課介紹教材所列的 Anthropic 責任擴展政策版本，從能力評估和對應保護措施看組織如何安排決策。閱讀時要留意文件日期及各項門檻適用的版本。除了 Python, TypeScript 的課堂材料，也可在 [scaling-policy-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/19-anthropic-rsp/outputs/skill-scaling-policy-review.md) 查看這一課另行提供的配套教材。

## [第 20 課｜OpenAI Preparedness Framework and DeepMind FSF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/docs/en.md)

本課比較 OpenAI 和 DeepMind 的安全準備框架，觀察它們如何界定能力類別、評估結果與後續決策。相同名詞可能有不同定義，需要回到各份原始文件核對。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [cross-policy-diff](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/outputs/skill-cross-policy-diff.md) 收在這堂課的輸出資料夾。

## [第 21 課｜METR Time Horizons and External Evaluation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md)

METR 以人類完成任務所需時間作為理解難度的參考。這一課討論如何解讀外部評估中的時間尺度與成功率，避免把基準測試數字直接當成代理能連續運作的時數。這課列有 Python, TypeScript, Julia 教材，另附配套教材 [horizon-interpretation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/21-metr-external-evaluation/outputs/skill-horizon-interpretation.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜CAIS, CAISSI (formerly CAISI), and Societal-Scale Risk](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/22-cais-caisi-societal-risk/docs/en.md)

從研究與評估機構的工作切入，了解人工智慧的影響如何從單一使用者擴展到整個社會。這課討論不同組織負責的問題範圍，以及如何辨識研究結論與政策倡議的差別。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [societal-risk-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/15-autonomous-systems/22-cais-caisi-societal-risk/outputs/skill-societal-risk-review.md)。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
