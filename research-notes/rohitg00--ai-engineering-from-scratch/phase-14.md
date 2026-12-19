---
title: "AI Engineering from Scratch · Phase 14 代理工程"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 54
---

# AI Engineering from Scratch｜階段 14．代理工程（54 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-14)

## [第 01 課｜The Agent Loop](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/01-the-agent-loop/docs/en.md)

這堂課從代理如何接收問題、決定動作、取得工具結果再繼續判斷開始。可以拿查詢一份缺頁文件當例子，觀察它怎麼知道該再找資料或結束任務。這課列有 Python, TypeScript 教材，另附配套教材 [agent-loop](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/01-the-agent-loop/outputs/skill-agent-loop.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜ReWOO and Plan-and-Execute](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md)

先拆解工作和使用工具後再調整計畫，會導致不同的等待時間與資料需求。本課對照 ReWOO 和規劃執行模式，說明相依的步驟如何安排。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [rewoo-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/02-rewoo-plan-and-execute/outputs/skill-rewoo-planner.md)。

## [第 03 課｜Reflexion and Verbal Reinforcement Learning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md)

一次工作失敗後，可以把觀察到的問題和改進建議寫成文字，交給下一次嘗試使用。這課介紹 Reflexion，討論回饋是否真的改善後續選擇。除了 Python, TypeScript 的課堂材料，也可在 [reflexion-buffer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/03-reflexion-verbal-rl/outputs/skill-reflexion-buffer.md) 查看這一課另行提供的配套教材。

## [第 04 課｜Tree of Thoughts and LATS](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md)

解一道題目不一定只能沿著單一路徑進行。本課介紹以樹狀結構保留多個候選方向，再透過觀察和評估決定優先探索哪一條，並思考額外成本。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [search-policy](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/04-tree-of-thoughts-lats/outputs/skill-search-policy.md) 收在這堂課的輸出資料夾。

## [第 05 課｜Self-Refine and CRITIC](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md)

模型自行修改回答和查過外部資料再修訂，有哪些差別？這一課比較自行修訂與借助工具檢查的方式，可以用數字引用錯誤來觀察何時需要獨立證據。這課列有 Python, TypeScript 教材，另附配套教材 [refine-loop](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/05-self-refine-and-critic/outputs/skill-refine-loop.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜Tool Use and Function Calling](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md)

代理如何從工具描述挑選適合的函式，並把自然語言轉成合用的參數？本課追蹤一次呼叫的往返過程，說明為何收到模型的請求不代表動作已經成功。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [tool-registry](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/06-tool-use-and-function-calling/outputs/skill-tool-registry.md)。

## [第 07 課｜Agent Memory — Virtual Context and Memory Paging](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md)

對話空間有限時，部分記憶可以先保存到外部，需要時再讀回來。本課用分頁的概念說明長期記憶管理，討論哪些背景應持續保留在當前工作中。除了 Python, TypeScript 的課堂材料，也可在 [virtual-memory](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/07-memory-virtual-context-memgpt/outputs/skill-virtual-memory.md) 查看這一課另行提供的配套教材。

## [第 08 課｜Memory Blocks and Sleep-Time Compute](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md)

這堂課介紹如何把偏好、工作狀態和事實分成不同記憶區塊，並利用空閒時間重新整理紀錄。可以比較整理前後哪些資訊更容易找回，哪些細節可能遺失。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [memory-blocks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/outputs/skill-memory-blocks.md) 收在這堂課的輸出資料夾。

## [第 09 課｜Hybrid Memory — Vector + Graph + KV](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md)

向量搜尋適合找相近內容，關係圖可以追蹤事物之間的連結，鍵值查詢則能讀取確切紀錄。這堂課討論三種記憶的分工，以及如何為不同問題選擇入口。這課列有 Python, TypeScript 教材，另附配套教材 [hybrid-memory](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/09-hybrid-memory-mem0/outputs/skill-hybrid-memory.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜Skill Libraries and Lifelong Learning (Voyager)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md)

Voyager 等系統會把先前學會的做法保存在技能庫。這課介紹如何讓代理在遇到新工作時重用過去經驗，並思考當執行環境改變，舊技能是否仍然適用。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [skill-library](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/10-skill-libraries-voyager/outputs/skill-skill-library.md)。

## [第 11 課｜Planning with HTN and Evolutionary Search](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md)

階層式任務網路能把大目標拆成更小的工作，演化搜尋則可比較多個候選計畫。本課討論如何結合既有任務規則和探索機制，安排複雜工作的處理順序。除了 Python, TypeScript 的課堂材料，也可在 [hybrid-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/11-planning-htn-and-evolutionary/outputs/skill-hybrid-planner.md) 查看這一課另行提供的配套教材。

## [第 12 課｜Anthropic's Workflow Patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md)

本課從 Anthropic 整理的常見工作模式認識串接、分流、平行處理與檢查修訂。可將同一個文件任務畫成不同流程，觀察哪些步驟可以預先確定。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [workflow-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/12-anthropic-workflow-patterns/outputs/skill-workflow-picker.md) 收在這堂課的輸出資料夾。

## [第 13 課｜Stateful Graph Orchestration — Durable Execution and Checkpoints](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md)

有狀態的流程圖可以在每個節點保存進度。本課介紹如何讓一項中途停止的工作從檢查點接續，並確認已經完成的外部動作是否應該再次執行。這課列有 Python, TypeScript 教材，另附配套教材 [state-graph](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/13-langgraph-stateful-graphs/outputs/skill-state-graph.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜The Actor Model for Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/14-autogen-actor-model/docs/en.md)

行動者模型把各成員的狀態分開，以訊息交換來協調工作。這堂課討論收到訊息的順序如何影響決策，以及為何多人同時修改資料會使結果難以預期。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [actor-runtime](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/14-autogen-actor-model/outputs/skill-actor-runtime.md)。

## [第 15 課｜Role-Based Agent Teams — Roles, Tasks, Processes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/15-crewai-role-based-crews/docs/en.md)

角色、任務和協作流程分別描述誰負責、要完成什麼及如何交接。本課以團隊工作為主題，說明如何設定角色之間的界線，減少重複處理和無人接手的工作。除了 Python 的課堂材料，也可在 [crew-or-flow](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/15-crewai-role-based-crews/outputs/skill-crew-or-flow.md) 查看這一課另行提供的配套教材。

## [第 16 課｜OpenAI Agents SDK — Handoffs, Guardrails, Tracing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md)

透過 OpenAI Agents SDK 的交接、檢查與追蹤功能認識多代理流程。可觀察一項請求從接待角色轉到專門角色時，哪些背景和操作紀錄會隨之傳遞。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [agents-sdk-scaffold](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/16-openai-agents-sdk/outputs/skill-agents-sdk-scaffold.md) 收在這堂課的輸出資料夾。

## [第 17 課｜The Harness as a Library — Subagents and Session Store](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/17-claude-agent-sdk/docs/en.md)

將代理運行的控制流程整理成可重複使用的元件，可以讓不同任務共用工作階段和子代理管理。本課說明哪些紀錄適合持久保存，哪些只屬於當前工作。這課列有 Python, TypeScript 教材，另附配套教材 [claude-agent-scaffold](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/17-claude-agent-sdk/outputs/skill-claude-agent-scaffold.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜Production Agent Runtimes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md)

從桌面示範走到持續提供服務，代理還需要管理多個工作階段、保存狀態和處理異常。本課介紹正式執行環境的責任，協助比較不同平台的工作管理能力。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [runtime-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/18-agno-and-mastra-runtimes/outputs/skill-runtime-picker.md)。

## [第 19 課｜Benchmarks — SWE-bench, GAIA, AgentBench](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md)

SWE-bench、GAIA 和 AgentBench 評估的任務範圍不同。這課介紹如何閱讀各類基準測試，從輸入、允許的工具和成功條件判斷分數適合用來回答哪些問題。除了 Python, TypeScript 的課堂材料，也可在 [benchmark-harness](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/19-benchmarks-swebench-gaia/outputs/skill-benchmark-harness.md) 查看這一課另行提供的配套教材。

## [第 20 課｜Benchmarks — WebArena and OSWorld](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md)

WebArena 和 OSWorld 使用網頁或桌面環境測試代理操作。本課比較畫面理解、操作順序和最後狀態的判定，讓讀者了解完成一連串動作和真正達成任務的差別。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [web-desktop-harness](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/20-benchmarks-webarena-osworld/outputs/skill-web-desktop-harness.md) 收在這堂課的輸出資料夾。

## [第 21 課｜Computer Use — Claude, OpenAI CUA, Gemini](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/21-computer-use-agents/docs/en.md)

電腦操作代理需要根據畫面選擇按鈕、輸入文字，再確認畫面有沒有改變。這一課比較幾種代表性系統，討論視窗焦點或頁面變動如何影響正確性。這課列有 Python, TypeScript 教材，另附配套教材 [computer-use-safety](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/21-computer-use-agents/outputs/skill-computer-use-safety.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜Voice Agents — Pipecat and LiveKit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/22-voice-agents-pipecat-livekit/docs/en.md)

語音代理得把聽取聲音、辨識內容、決定回應和播放語音串在一起。本課以 Pipecat 與 LiveKit 為例，討論即時互動中的延遲和使用者插話如何影響流程。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [voice-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/22-voice-agents-pipecat-livekit/outputs/skill-voice-pipeline.md)。

## [第 23 課｜OpenTelemetry GenAI Semantic Conventions](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md)

不同服務如果使用相同的欄位描述模型請求和工具動作，就更容易比對一次任務中的各個環節。本課介紹 OpenTelemetry 的生成式 AI 紀錄慣例及用途。除了 Python, TypeScript, Go 的課堂材料，也可在 [otel-genai](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/23-otel-genai-conventions/outputs/skill-otel-genai.md) 查看這一課另行提供的配套教材。

## [第 24 課｜Agent Observability — Langfuse, Phoenix, Opik](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/24-agent-observability-platforms/docs/en.md)

本課比較 Langfuse、Phoenix 和 Opik 等代理觀測工具。若一次回答同時經過搜尋、模型和外部服務，可以從它們的追蹤方式判斷哪一步最需要改善。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [obs-platform-wiring](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/24-agent-observability-platforms/outputs/skill-obs-platform-wiring.md) 收在這堂課的輸出資料夾。

## [第 25 課｜Multi-Agent Debate and Collaboration](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/25-multi-agent-debate/docs/en.md)

多個代理針對同一個問題提出理由，可能協助找出原先漏掉的條件。本課介紹辯論式協作，討論如何讓不同角色各自提出證據，並在意見不一致時決定下一步。這課列有 Python, TypeScript 教材，另附配套教材 [debate](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/25-multi-agent-debate/outputs/skill-debate.md)，方便把相同問題帶回自己的使用情境。

## [第 26 課｜Failure Modes — Why Agents Break](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md)

代理可能選錯工具、忘記先前的條件、重複執行或太早結束。本課分辨常見的失敗類型，練習從紀錄找出第一次偏離任務的位置，判斷應該調整哪個環節。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [failure-detector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/26-failure-modes-agentic/outputs/skill-failure-detector.md)。

## [第 27 課｜Prompt Injection and the PVE Defense](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md)

這堂課從防護角度認識提示注入，討論外部內容如何影響代理對任務的理解。重點是辨別資料與操作要求，並在代理準備採取行動時確認其範圍仍符合原意。除了 Python, TypeScript 的課堂材料，也可在 [injection-defense](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/27-prompt-injection-defense/outputs/skill-injection-defense.md) 查看這一課另行提供的配套教材。

## [第 28 課｜Orchestration Patterns — Supervisor, Swarm, Hierarchical](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/28-orchestration-patterns/docs/en.md)

集中管理、群體協作與階層分工對溝通方式有不同要求。這課比較三種編排模式，說明團隊規模變大後，如何避免主管成為瓶頸或子任務逐漸偏離目標。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [orchestration-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/28-orchestration-patterns/outputs/skill-orchestration-picker.md) 收在這堂課的輸出資料夾。

## [第 29 課｜Production Runtimes — Queue, Event, Cron](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/29-production-runtimes/docs/en.md)

代理可以由工作佇列、外部事件或時間條件觸發。這堂課比較三種執行方式，討論哪些任務適合收到新資料就處理，哪些適合累積到固定時間再一起完成。這課列有 Python, TypeScript, Go 教材，另附配套教材 [runtime-shape](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/29-production-runtimes/outputs/skill-runtime-shape.md)，方便把相同問題帶回自己的使用情境。

## [第 30 課｜Eval-Driven Agent Development](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md)

先決定哪些案例能反映代理品質，再依測試結果逐步修改工作方法。本課介紹評估驅動的開發流程，幫助分辨看起來更順暢和真正減少錯誤之間的差異。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [eval-suite](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/30-eval-driven-agent-development/outputs/skill-eval-suite.md)。

## [第 31 課｜Agent Workbench: Why Capable Models Still Fail](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/31-agent-workbench-why-models-fail/docs/en.md)

再強的模型也可能因資料散落、環境缺少工具或沒有驗收方式而失敗。本課把焦點移到工作環境，介紹如何從代理取得的資訊和回饋找出阻礙。除了 Python, TypeScript 的課堂材料，也可在 [workbench-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/31-agent-workbench-why-models-fail/outputs/skill-workbench-audit.md) 查看這一課另行提供的配套教材。

## [第 32 課｜The Minimal Agent Workbench](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/32-minimal-agent-workbench/docs/en.md)

一個最小可用的代理工作環境需要能找到任務、使用基本工具並核對結果。這課討論先準備哪些材料最能減少代理猜測，再逐步加入真正用得上的功能。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [minimal-workbench](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/32-minimal-agent-workbench/outputs/skill-minimal-workbench.md) 收在這堂課的輸出資料夾。

## [第 33 課｜Agent Instructions as Executable Constraints](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/33-instructions-as-executable-constraints/docs/en.md)

「不要改到其他檔案」這類自然語言規則可以轉成核對清單或自動檢查。本課說明如何辨認能客觀確認的要求，使代理完成後能提供直接的遵循證據。這課列有 Python, TypeScript 教材，另附配套教材 [rule-set-builder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/33-instructions-as-executable-constraints/outputs/skill-rule-set-builder.md)，方便把相同問題帶回自己的使用情境。

## [第 34 課｜Repo Memory and Durable State](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md)

代理下次回到同一個專案，需要知道哪些決定已經做過。這課介紹保存專案背景與長期狀態的方法，並討論如何避免已經過期的紀錄持續影響新任務。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [state-schema](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/34-repo-memory-and-state/outputs/skill-state-schema.md)。

## [第 35 課｜Initialization Scripts for Agents](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/35-initialization-scripts/docs/en.md)

每次開啟工作環境都要先查看版本、依賴和可用資源。本課說明哪些準備步驟適合整理成固定的初始化程序，讓代理能辨認環境不完整或設定已改變的情況。除了 Python, TypeScript 的課堂材料，也可在 [init-script](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/35-initialization-scripts/outputs/skill-init-script.md) 查看這一課另行提供的配套教材。

## [第 36 課｜Scope Contracts and Task Boundaries](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/36-scope-contracts/docs/en.md)

工作邊界包含可修改的資料、應保留的內容和交付方式。這堂課討論如何在開始前先對齊範圍，以免代理處理一個局部需求時，連帶調整了其他使用者的工作。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [scope-contract](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/36-scope-contracts/outputs/skill-scope-contract.md) 收在這堂課的輸出資料夾。

## [第 37 課｜Runtime Feedback Loops](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/37-runtime-feedback-loops/docs/en.md)

代理需要看見操作後的狀態，才能修正下一步判斷。本課介紹把測試訊息、執行結果與環境變化送回工作流程的方式，並討論哪些回饋最能幫忙定位問題。這課列有 Python, TypeScript 教材，另附配套教材 [feedback-runner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/37-runtime-feedback-loops/outputs/skill-feedback-runner.md)，方便把相同問題帶回自己的使用情境。

## [第 38 課｜Verification Gates](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/38-verification-gates/docs/en.md)

驗證關卡能在工作進入下一階段前檢查必要條件。這堂課討論如何選擇可靠的檢查項目，例如核對檔案數量與內容，再決定能否交付，而非單靠完成訊息。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [verification-gate](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/38-verification-gates/outputs/skill-verification-gate.md)。

## [第 39 課｜Reviewer Agent: Separate Builder from Marker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/39-reviewer-agent/docs/en.md)

負責製作成果的代理容易沿用原本的假設。這課討論讓另一個角色獨立審閱，提供原始要求和客觀證據，觀察它是否能發現製作者忽略的問題。除了 Python, TypeScript 的課堂材料，也可在 [reviewer-agent](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/39-reviewer-agent/outputs/skill-reviewer-agent.md) 查看這一課另行提供的配套教材。

## [第 40 課｜Multi-Session Handoff](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/40-multi-session-handoff/docs/en.md)

跨工作階段交接需要保存已完成項目、待處理清單與可以重現結果的資料。這堂課介紹怎麼撰寫下一位助理能接手的紀錄，避免重新探索已經確認過的問題。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [handoff-generator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/40-multi-session-handoff/outputs/skill-handoff-generator.md) 收在這堂課的輸出資料夾。

## [第 41 課｜The Workbench on a Real Repo](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/41-workbench-for-real-repos/docs/en.md)

將工作環境放回實際專案後，原本的理想流程可能和現有規則衝突。這課討論如何找出專案已有的操作慣例、測試入口及交付要求，再決定需要補足的部分。這課列有 Python, TypeScript 教材，另附配套教材 [workbench-benchmark](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/41-workbench-for-real-repos/outputs/skill-workbench-benchmark.md)，方便把相同問題帶回自己的使用情境。

## [第 42 課｜Capstone: Ship a Reusable Agent Workbench Pack](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/42-agent-workbench-capstone/docs/en.md)

這堂整合練習把指令、環境準備、驗證方式與交接資訊整理成可重複使用的一組材料。讀者可以用第二個專案檢查哪些設定可以沿用，哪些必須另外調整。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [AGENTS](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/AGENTS.md)。

## [第 43 課｜Frame the Task Before the Agent Writes Code](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md)

代理開始修改之前，先把要處理的問題與使用者能看到的結果說清楚。例如「搜尋不方便」可能指找不到既有內容，也可能只是搜尋欄太難發現。這課練習從現況、目標與限制界定工作範圍，避免投入大量時間卻只修到表面問題。除了 Python, TypeScript 的課堂材料，也可在 [task-frame](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/43-frame-the-task-before-code/outputs/task-frame.md) 查看這一課另行提供的配套教材。

## [第 44 課｜Build an Evidence-Backed Execution Plan](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/44-plan-from-evidence/docs/en.md)

代理的執行計畫若建立在錯誤假設上，後面的安排就不可靠。這堂課介紹如何將每個步驟連回實際觀察到的資料，並把還需要確認的疑問另外列出。可用搬移文件作例子，先核對來源數量與既有連結，再決定批次順序和檢查方式。

## [第 45 課｜Delegate Agent Work with Isolation and Merge Contracts](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md)

多人同時進行工作時，要先訂好各自能修改的區域，以及最後如何把結果合併。這課介紹工作隔離與合併條件，適合拿分組編輯同一套筆記的情境理解。可以檢查每個人是否使用相同格式，交付後有沒有漏掉共用導覽或留下重複項目。

## [第 46 課｜Turn Every Agent Correction into a System Improvement](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/46-turn-feedback-into-system/docs/en.md)

如果每次都需要提醒代理同一件事，值得找出問題為何反覆發生。這堂課討論如何把一次修正轉換成可持續使用的規則、範例或檢查。以日期格式不一致為例，可以在範本裡明列正確寫法，再挑另一筆資料確認新規則是否發揮作用。

## [第 47 課｜Define the Outcome Before You Choose the Output](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/47-outcomes-before-output/docs/en.md)

開始之前先想清楚要改善的結果，再選擇交付形式。以學習資源整理來說，真正需求可能是快速找到某一堂課，未必需要額外製作一份長報告。這堂課練習從使用者要完成的工作反推最合適的成品，並找出能驗證改善效果的具體方法。

## [第 48 課｜Discover the Workflow People Actually Perform](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/48-discover-the-real-workflow/docs/en.md)

正式文件記載的工作流程，可能和人們實際完成工作的方式有落差。本課介紹如何追蹤一次真實操作，找出人工補救、私下交流與等待他人確認的環節。可以從一份報表追溯每個數字來自哪裡，了解自動化時最容易忽略哪些步驟。

## [第 49 課｜Map Assumptions and Resolve the Riskiest One First](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/49-map-assumptions-and-risk/docs/en.md)

新計畫通常隱含不少假設，例如資料能否取得、舊系統是否能接收新格式，或使用者願不願意改變習慣。這堂課教你按影響程度與不確定性整理假設，優先用小規模測試確認最可能改變決定的部分，讓後續投入有可依據的證據。

## [第 50 課｜Choose the Smallest Slice That Can Change the Decision](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/50-choose-the-smallest-testable-slice/docs/en.md)

要判斷一項工具是否值得採用，可以先挑足以影響決策的最小工作範圍。本課介紹如何選擇具有代表性的樣本。若常處理跨頁表格，只測一份純文字文件很難回答問題，反而應先測最容易出錯的那張表，記下哪些資料仍須人工補正。

## [第 51 課｜Write Specifications That Preserve Judgment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/docs/en.md)

規格文件除了描述固定條件，也需要讓執行者知道哪些部分可以依情境判斷。本課討論如何記下重要取捨與例外，避免將一次性的決定寫成永久規則。以摘要長度為例，可以明確要求保留所有決議，再依內容多寡決定適合的段落長度。

## [第 52 課｜Design Success Metrics Before the Result Exists](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/52-design-success-metrics/docs/en.md)

在結果出現前先訂好成功標準，可以減少事後只挑有利數據的情況。本課介紹如何選擇主要指標和不可犧牲的條件。以文件整理工具為例，除了計時，也要同步檢查遺漏率和引用是否可回查，才能判斷節省的時間是否值得承擔品質變化。

## [第 53 課｜Choose Prototype, Pilot, or Production Deliberately](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md)

製作原型用來回答可不可行，小規模試用能觀察真實工作中的效果，正式服務還需要持續維護。本課比較三個階段各自應該提供的證據。可以先問目前的決定需要多少可靠性、多少使用者參與，再安排相稱的測試規模與支援工作。

## [第 54 課｜Build a Feedback Ratchet with Ownership and Retirement](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/54-build-the-feedback-ratchet/docs/en.md)

收到回饋後，誰負責修改、怎麼確認問題不再出現，以及什麼時候能移除舊規則，都是長期維護的一部分。這堂課介紹如何追蹤改善事項的生命週期，讓有效的經驗能保留下來，過時的做法也有機會經過查核後退出工作流程。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [career-delivery-evidence](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/14-agent-engineering/54-build-the-feedback-ratchet/outputs/career-delivery-evidence.md)。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
