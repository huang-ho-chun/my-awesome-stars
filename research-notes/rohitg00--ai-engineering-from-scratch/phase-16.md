---
title: "AI Engineering from Scratch · Phase 16 多代理與群體協作"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 25
---

# AI Engineering from Scratch｜階段 16．多代理與群體協作（25 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-16)

## [第 01 課｜Why Multi-Agent](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/01-why-multi-agent/docs/en.md)

多位代理共同工作會增加通訊與管理成本，何時仍值得採用？本課透過能否獨立分工、是否需要不同專長和結果能否驗證等條件，比較單一助理與多人合作的適用情境。這課列有 TypeScript 教材，另附提示範本 [multi-agent-decision](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/01-why-multi-agent/outputs/prompt-multi-agent-decision.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜FIPA-ACL Heritage and Speech Acts](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/docs/en.md)

一則訊息可能是在詢問、提出要求，也可能代表承諾完成某項工作。本課從早期代理通訊語言談起，說明怎麼區分話語的功能，避免把單純收到訊息誤當成已接受任務。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [fipa-mapper](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/outputs/skill-fipa-mapper.md)。

## [第 03 課｜Communication Protocols](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md)

多個代理要互相理解，除了溝通內容，也需要約定訊息格式、回覆順序和任務識別。這堂課討論如何把請求和對應的結果配在一起，避免不同工作的訊息互相混淆。除了 TypeScript 的課堂材料，也可在 [protocol-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/03-communication-protocols/outputs/prompt-protocol-selector.md) 查看這一課另行提供的提示範本。

## [第 04 課｜The Multi-Agent Primitive Model](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/04-primitive-model/docs/en.md)

本課從角色、狀態、訊息和動作等基本組成建立多代理模型。可把兩人合作整理一份報告的情境畫成簡圖，辨認誰可以看到資料、誰做決定以及誰負責交付結果。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [primitive-mapper](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/04-primitive-model/outputs/skill-primitive-mapper.md) 收在這堂課的輸出資料夾。

## [第 05 課｜Supervisor / Orchestrator-Worker Pattern](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md)

主管代理負責理解需求、分派工作和整合結果。這堂課說明集中式管理如何減少成員之間的協調，同時也會讓負責分派的角色承擔較多決策與等待壓力。工作量事先不確定時，可以先由協調者依資料量決定需要多少執行者。本課介紹動態拆分和彙整的方式，並討論如何確認每份子工作都已取得相應的結果。這課列有 Python, TypeScript 教材，另附配套教材 [supervisor-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/outputs/skill-supervisor-designer.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜Hierarchical Architecture and Decomposition Drift](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md)

大型工作一層層拆解後，最後執行的人可能已經看不出原本的目的。這堂課介紹階層式架構和目標偏移，說明如何利用共同驗收條件檢查下層成果是否仍符合需求。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [hierarchy-fitness](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/06-hierarchical-architecture/outputs/skill-hierarchy-fitness.md)。

## [第 07 課｜Society of Mind and Multi-Agent Debate](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md)

多位助理各自提出意見，再相互指出證據缺口，有機會找出單一回答看不到的問題。本課討論分工思考與辯論的價值，也提醒多個相似模型可能犯下同樣的錯誤。除了 Python, TypeScript 的課堂材料，也可在 [debate-configurator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/07-society-of-mind-debate/outputs/skill-debate-configurator.md) 查看這一課另行提供的配套教材。

## [第 08 課｜Role Specialization — Planner / Critic / Executor / Verifier](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md)

把規劃、質疑、執行和驗證分給不同角色，能清楚界定每個人應交付什麼。本課用這些職責比較合作方式，並說明負責驗證的人為什麼需要看到原始要求與實際結果。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [role-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/08-role-specialization/outputs/skill-role-designer.md) 收在這堂課的輸出資料夾。

## [第 09 課｜Parallel Swarm and Networked Architectures](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md)

有些代理團隊同時各自工作，有些會依關係網路傳遞訊息。本課比較兩種設計在通訊量、結果彙整和等待時間上的差異，讓讀者能判斷何時需要直接協商。這課列有 Python, TypeScript, Go 教材，另附配套教材 [swarm-fit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/outputs/skill-swarm-fit.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜Group Chat and Speaker Selection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/docs/en.md)

群組討論如果沒有發言安排，很容易反覆確認同一件事。這課介紹如何依角色、問題類型或目前進度選擇下一位回覆者，並考慮什麼情形下應該結束討論。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [groupchat-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/outputs/skill-groupchat-selector.md)。

## [第 11 課｜Handoffs and Routines (Stateless Orchestration)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/11-handoffs-and-routines/docs/en.md)

客服從帳務問題轉到技術支援時，下一位助理需要取得哪些資訊？這課討論工作交接和固定流程，說明不保留內部狀態的協調者如何透過明確訊息傳遞必要背景。除了 Python, TypeScript 的課堂材料，也可在 [handoff-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/11-handoffs-and-routines/outputs/skill-handoff-designer.md) 查看這一課另行提供的配套教材。

## [第 12 課｜A2A — The Agent-to-Agent Protocol](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md)

A2A 提供代理之間描述能力、提交工作與追蹤結果的共同方式。本課從跨服務合作談起，幫助區分交給另一位代理處理一項任務，和直接使用一個已知功能的差異。課程目錄列出的練習語言為 Python, TypeScript, Go。延伸材料 [a2a-integrator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/12-a2a-protocol/outputs/skill-a2a-integrator.md) 收在這堂課的輸出資料夾。

## [第 13 課｜Shared Memory and Blackboard Patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/docs/en.md)

共享記憶像一塊所有人都能讀寫的工作白板。這一課介紹多人如何留下中間成果與待處理問題，並討論同時修改相同欄位或使用舊資料時，可能出現哪些矛盾。這課列有 Python, TypeScript 教材，另附配套教材 [memory-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/outputs/skill-memory-auditor.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜Consensus and Byzantine Fault Tolerance](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/14-consensus-and-bft/docs/en.md)

當部分成員失去回應，甚至提供互相衝突的結果時，系統仍需要決定能否達成共識。本課介紹拜占庭容錯的基本問題，並說明採用不同假設會如何影響可信程度。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [consensus-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/14-consensus-and-bft/outputs/skill-consensus-designer.md)。

## [第 15 課｜Voting, Self-Consistency, and Debate Topology](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/15-voting-debate-topology/docs/en.md)

多數決、同一模型多次作答和分組辯論都能產生多個候選答案。本課比較資訊是否互通、回答是否彼此獨立等條件，說明為何票數最多的答案仍可能缺乏足夠證據。除了 Python, TypeScript 的課堂材料，也可在 [topology-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/15-voting-debate-topology/outputs/skill-topology-picker.md) 查看這一課另行提供的配套教材。

## [第 16 課｜Negotiation and Bargaining](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md)

兩名代理都需要同一時段的設備時，如何協調使用順序？本課介紹協商、讓步與交換條件，討論哪些限制不能改變，哪些偏好可以在雙方都受益的情況下調整。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [bargainer-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/16-negotiation-bargaining/outputs/skill-bargainer-designer.md) 收在這堂課的輸出資料夾。

## [第 17 課｜Generative Agents and Emergent Simulation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md)

給多位模擬角色各自的日程、記憶和偏好，再觀察互動後形成的整體現象。本課介紹生成式代理與群體模擬，也提醒模擬故事合理並不代表能預測真實人群。這課列有 Python, TypeScript 教材，另附配套教材 [simulation-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/17-generative-agents-simulation/outputs/skill-simulation-designer.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜Theory of Mind and Emergent Coordination](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/docs/en.md)

合作時除了知道自己的目標，也要估計其他人看過哪些資訊、正在處理什麼。這堂課從心智理論與協調行為切入，說明猜錯隊友狀態時為何容易重複做工或留下空缺。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [tom-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/outputs/skill-tom-auditor.md)。

## [第 19 課｜Swarm Optimization (PSO, ACO)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md)

粒子群與蟻群演算法借用群體行為的概念探索候選解。本課比較個體保留經驗與群體共享線索的方式，觀察如何兼顧嘗試不同方向和集中改善已找到的好方案。除了 Python, TypeScript, Julia 的課堂材料，也可在 [swarm-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/outputs/skill-swarm-optimizer.md) 查看這一課另行提供的配套教材。

## [第 20 課｜MARL — MADDPG, QMIX, MAPPO](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md)

多個代理同時學習時，每個成員面對的環境也會隨他人行為改變。這一課比較幾種多代理強化學習的方法，說明團隊獎勵和個別貢獻之間的關係為何難以判斷。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [marl-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/outputs/skill-marl-picker.md) 收在這堂課的輸出資料夾。

## [第 21 課｜Agent Economies, Token Incentives, Reputation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md)

代理之間若以報酬或聲譽分配工作，評分規則就會影響它們願意接下哪些任務。本課討論如何觀察獎勵帶來的行為變化，例如大家都挑容易得分的工作而忽略難題。這課列有 Python, TypeScript 教材，另附配套教材 [economy-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/21-agent-economies/outputs/skill-economy-designer.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜Production Scaling — Queues, Checkpoints, Durability](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md)

當工作數量突然增加，代理團隊需要用佇列管理未處理任務，並保存中途進度。這課討論如何在成員離線後重新分派工作，同時辨認已交付的部分，避免重複執行。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [scaling-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/outputs/skill-scaling-advisor.md)。

## [第 23 課｜Failure Modes — MAST, Groupthink, Monoculture](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md)

多名代理一致同意一項錯誤結論，可能是因為共用資料來源或過度依賴主管的判斷。本課介紹多代理常見失敗類型，幫助讀者分辨問題來自分工、溝通還是個別推理。除了 Python, TypeScript 的課堂材料，也可在 [mast-auditor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/outputs/skill-mast-auditor.md) 查看這一課另行提供的配套教材。

## [第 24 課｜Evaluation and Coordination Benchmarks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md)

怎麼知道多位代理真的合作得更好？這堂課介紹協作評測，可從任務正確率、交換訊息次數和額外成本來比較不同架構，並檢查移除某位成員後的結果是否仍然相近。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [benchmark-reader](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/outputs/skill-benchmark-reader.md) 收在這堂課的輸出資料夾。

## [第 25 課｜Case Studies and 2026 State of the Art](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md)

最後一課回顧教材收錄的多代理案例與研究進展，討論如何把研究條件和日常需求放在一起比較。閱讀時可特別留意每個案例的工具環境、可用資源和評估範圍。這課列有 Python, TypeScript 教材，另附配套教材 [case-study-mapper](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/outputs/skill-case-study-mapper.md)，方便把相同問題帶回自己的使用情境。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
