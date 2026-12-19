---
title: "AI Engineering from Scratch · Phase 13 工具與協定"
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
lesson_count: 45
---

# AI Engineering from Scratch｜階段 13．工具與協定（45 課）

[回到全課程](../rohitg00--ai-engineering-from-scratch.md) · [原始目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md#phase-13)

## [第 01 課｜The Tool Interface](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/01-the-tool-interface/docs/en.md)

模型要查庫存前，得先知道能用哪些工具、需要哪些欄位和結果會長什麼樣子。這堂課從工具介面介紹如何把自然語言的要求轉成可執行的操作。這課列有 Python, TypeScript 教材，另附配套教材 [tool-interface-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/01-the-tool-interface/outputs/skill-tool-interface-reviewer.md)，方便把相同問題帶回自己的使用情境。

## [第 02 課｜Function Calling Deep Dive](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md)

工具呼叫有提出請求、執行函式和交回結果等階段。比較不同模型提供者的訊息格式，就能理解換了服務以後，為何相同的查詢有時接不上原本的工具。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [provider-portability-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/02-function-calling-deep-dive/outputs/skill-provider-portability-audit.md)。

## [第 03 課｜Parallel and Streaming Tool Calls](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/docs/en.md)

同時查詢不同城市的天氣可以減少等待，但訂票前得先查到班次。這堂課介紹平行呼叫和串流回傳，說明如何區分完整結果與仍在傳送的資料。除了 Python, TypeScript, Go 的課堂材料，也可在 [parallel-call-safety-check](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/outputs/skill-parallel-call-safety-check.md) 查看這一課另行提供的配套教材。

## [第 04 課｜Structured Output](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/04-structured-output/docs/en.md)

助理輸出的日期可能有多種格式，讓後續表格難以排序。本課談如何約定固定欄位、資料型別與缺值表示，並在接收結果時檢查格式是否適用。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [structured-output-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/04-structured-output/outputs/skill-structured-output-designer.md) 收在這堂課的輸出資料夾。

## [第 05 課｜Tool Schema Design](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md)

工具規格要說清楚哪些欄位必填、允許哪些值。以時區和日期為例，含糊的描述可能導致代理傳入看似正確卻無法解析的內容，影響操作結果。這課列有 Python, TypeScript 教材，另附配套教材 [tool-schema-linter](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/05-tool-schema-design/outputs/skill-tool-schema-linter.md)，方便把相同問題帶回自己的使用情境。

## [第 06 課｜MCP Fundamentals: Stateless Requests and JSON-RPC](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md)

透過 JSON-RPC 認識 MCP 的請求、回覆和識別碼。服務不保留前一次對話時，可以檢查單一請求是否已附上足以完成本次工作的必要資訊。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [mcp-handshake-tracer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/06-mcp-fundamentals/outputs/skill-mcp-handshake-tracer.md)。

## [第 07 課｜Building an MCP Server: Stateless Python and TypeScript](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md)

這堂課從服務提供者的角度介紹如何公開工具。可用唯讀文件查詢做例子，追蹤伺服器收到參數後如何回覆內容，以及查無資料時如何清楚表達。除了 Python, TypeScript, Go 的課堂材料，也可在 [mcp-server-scaffolder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/07-building-an-mcp-server/outputs/skill-mcp-server-scaffolder.md) 查看這一課另行提供的配套教材。

## [第 08 課｜Building an MCP Client: Discovery, Routing, and Dual-Era Fallback](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md)

用戶端連上服務時，先探索可用能力，再把要求交給適合的工具。這堂課也談到新舊協定並存時的相容性，幫助判斷服務連得上卻找不到工具的原因。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [mcp-client-harness](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/08-building-an-mcp-client/outputs/skill-mcp-client-harness.md) 收在這堂課的輸出資料夾。

## [第 09 課｜MCP Transports: stdio and Stateless Streamable HTTP](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/09-mcp-transports/docs/en.md)

同一個工具可以透過本機標準輸入輸出或網路 HTTP 接收要求。比較兩種傳輸方式的啟動流程、訊息界線和連線條件，理解何時適合各用哪種方式。這課列有 Python, TypeScript, Go 教材，另附配套教材 [mcp-transport-migrator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/09-mcp-transports/outputs/skill-mcp-transport-migrator.md)，方便把相同問題帶回自己的使用情境。

## [第 10 課｜MCP Resources and Prompts: Addressable Context for Stateless Servers](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md)

MCP 除了能調用工具，也能提供可按位址取得的資料與提示範本。這堂課說明如何分辨讀取既有文件、取得工作指引及執行動作三種不同需求。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [primitive-splitter](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/10-mcp-resources-and-prompts/outputs/skill-primitive-splitter.md)。

## [第 11 課｜MCP Model Input: Sampling Migration and Stateless MRTR](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md)

當工具處理到一半需要模型補充判斷，請求如何往返？這課以取樣機制的演進和多輪請求為主，討論不保留連線狀態時，哪些背景必須隨訊息傳回。除了 Python, TypeScript 的課堂材料，也可在 [sampling-loop-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/11-mcp-sampling/outputs/skill-sampling-loop-designer.md) 查看這一課另行提供的配套教材。

## [第 12 課｜Explicit Scope and Stateless Elicitation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md)

使用者交代的工作若缺了必要資料，服務可以提出補問。這堂課討論補問的可用範圍及上下文傳遞，讓人理解為何一次確認只適用特定任務。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [elicitation-form-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/outputs/skill-elicitation-form-designer.md) 收在這堂課的輸出資料夾。

## [第 13 課｜MCP Tasks Extension: Durable Work on a Stateless Core](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md)

長時間工作不適合一直占用同一條連線。這堂課介紹如何讓服務保留任務編號與狀態，使使用者稍後仍能查詢進度、領取結果或確認工作是否中止。這課列有 Python, TypeScript 教材，另附配套教材 [task-store-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/13-mcp-async-tasks/outputs/skill-task-store-designer.md)，方便把相同問題帶回自己的使用情境。

## [第 14 課｜MCP Apps on the Stateless Protocol](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/14-mcp-apps/docs/en.md)

把工具結果顯示為可互動的小介面，和單純回傳一段文字有何不同？本課介紹 MCP Apps，說明使用者操作介面後，如何將新要求連回相應的工作。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [mcp-apps-spec](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/14-mcp-apps/outputs/skill-mcp-apps-spec.md)。

## [第 15 課｜MCP Security: Poisoned Metadata, Routing, and MRTR State](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md)

工具說明與回傳內容都可能帶有不該被當成指令的文字。這課從防護角度討論如何檢查工具來源、路由和多輪狀態，避免誤把外部內容視為使用者授權。除了 Python, TypeScript 的課堂材料，也可在 [mcp-threat-model](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/outputs/skill-mcp-threat-model.md) 查看這一課另行提供的配套教材。

## [第 16 課｜MCP Authorization: CIMD, Issuer Binding, PKCE, and Step-Up](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md)

透過發行者識別、用戶端資料與進階授權認識 MCP 的存取控制。可以從唯讀查詢轉成寫入動作的例子，看出為何可能需要重新確認權限。課程目錄列出的練習語言為 Python, TypeScript, Go。延伸材料 [oauth-scope-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/outputs/skill-oauth-scope-planner.md) 收在這堂課的輸出資料夾。

## [第 17 課｜Stateless MCP Gateways and Registry Admission](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md)

當團隊有很多工具服務，集中式閘道可以協助管理哪些服務能被找到。這課談服務加入目錄前的條件、轉送請求時的限制，以及服務變更後的重新核對。這課列有 Python, TypeScript, Go 教材，另附配套教材 [gateway-bootstrap](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/17-mcp-gateways-and-registries/outputs/skill-gateway-bootstrap.md)，方便把相同問題帶回自己的使用情境。

## [第 18 課｜MCP Auth in Production: Issuer-Bound Enrollment and Tokens](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md)

正式環境中的服務可能分屬不同身分提供者。本課介紹註冊和存取憑證如何對應正確的發行來源，幫助辨認測試環境能用、正式環境卻被拒絕的情況。原課程以 Python, TypeScript, Go 為例，想看課後如何應用，可一併閱讀配套教材 [mcp-auth](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/18-mcp-auth-production/outputs/skill-mcp-auth.md)。

## [第 19 課｜A2A Protocol](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md)

A2A 讓分開運作的代理交換工作要求與進度。這堂課以代理之間的介面為主，說明如何知道對方能做什麼，以及任務尚未完成時應該怎麼等待結果。除了 Python, TypeScript, Go 的課堂材料，也可在 [a2a-agent-spec](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/19-a2a-protocol/outputs/skill-a2a-agent-spec.md) 查看這一課另行提供的配套教材。

## [第 20 課｜OpenTelemetry GenAI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md)

這堂課介紹如何使用 OpenTelemetry 整理模型與工具的執行紀錄。遇到一次請求耗時異常時，可從不同階段的起訖時間辨認真正拖慢流程的服務。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [otel-genai-instrumentation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/20-opentelemetry-genai/outputs/skill-otel-genai-instrumentation.md) 收在這堂課的輸出資料夾。

## [第 21 課｜LLM Routing Layer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/21-llm-routing-layer/docs/en.md)

要把簡短分類交給小模型，複雜分析轉給大模型，必須先定義分流條件。本課討論如何在品質、回應速度和成本之間選擇合適的模型服務。這課列有 Python, TypeScript, Go 教材，另附配套教材 [routing-config-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/21-llm-routing-layer/outputs/skill-routing-config-designer.md)，方便把相同問題帶回自己的使用情境。

## [第 22 課｜Agent Skills: Portable Contract and Runtime Boundary](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md)

相同技能搬到另一款代理產品不一定能直接使用。這堂課說明技能檔案可攜帶的要求，並區分文字說明、實際工具與執行環境各自承擔的責任。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [SKILL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/22-skills-and-agent-sdks/outputs/skill-contract-reviewer/SKILL.md)。

## [第 23 課｜Capstone: Stateless Tool Ecosystem](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/23-capstone-tool-ecosystem/docs/en.md)

整合前面的服務、用戶端與工具管理概念，組合成不依賴持久連線的工具系統。可檢查每次請求使用的識別資訊是否充分，讓回覆能正確送回原任務。除了 Python, TypeScript 的課堂材料，也可在 [ecosystem-blueprint](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/23-capstone-tool-ecosystem/outputs/skill-ecosystem-blueprint.md) 查看這一課另行提供的配套教材。

## [第 24 課｜Skill Discovery and Progressive Disclosure](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/docs/en.md)

代理如果每次都讀完整技能庫，就會浪費大量上下文空間。這課介紹先列出技能索引、再依當前需求取出詳細內容的方式，並討論描述不清可能造成的誤選。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [SKILL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/outputs/skill-catalog-builder/SKILL.md) 收在這堂課的輸出資料夾。

## [第 25 課｜Skill Invocation and Routing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md)

當多個技能都提到整理資料，代理該選擇哪一個？這堂課從觸發條件和工作路由談起，區分使用者明確指定技能與代理依任務描述自行挑選的情況。這課列有 Python, TypeScript 教材，另附配套教材 [SKILL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/25-skill-invocation-and-routing/outputs/skill-invocation-router/SKILL.md)，方便把相同問題帶回自己的使用情境。

## [第 26 課｜Skill Permissions, Sandboxes, and Trust](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md)

同一份技能可能要求存取本機檔案或遠端服務。這課從隔離與信任界線出發，說明為何要先理解技能來源與允許使用的能力，再決定在哪裡執行。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [SKILL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/outputs/skill-safety-reviewer/SKILL.md)。

## [第 27 課｜Skill Evals, Packaging, and Portability](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/docs/en.md)

一份在自己電腦可用的技能，交給同事後可能缺少必要資源。本課討論如何整理相依項目、保存範例與檢查執行結果，評估這份技能能否跨環境重複使用。除了 Python, TypeScript 的課堂材料，也可在 [SKILL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/outputs/skill-release-gate/SKILL.md) 查看這一課另行提供的配套教材。

## [第 28 課｜MCP Tool Contracts and Content](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md)

MCP 工具可能回傳文字、結構化資料或其他內容。本課聚焦輸入輸出約定，讓讀者了解用戶端如何判定內容形式，以及回傳欄位不符預期時怎麼辨認。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [mcp-contract-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/outputs/skill-mcp-contract-reviewer.md) 收在這堂課的輸出資料夾。

## [第 29 課｜MCP Reliability, Cancellation, and Flow Control](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md)

一個仍在傳送結果的工具突然被使用者取消，服務端還會繼續運算嗎？這課介紹中止、流量調節與失敗處理，協助讀者理解雙方何時能釋放資源。這課列有 Python, TypeScript 教材，另附配套教材 [mcp-reliability-reviewer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/outputs/skill-mcp-reliability-reviewer.md)，方便把相同問題帶回自己的使用情境。

## [第 30 課｜MCP Registry Supply Chain: Admission, Drift, and Rollback](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md)

工具登錄後，日後的新版本可能改變原本審核過的能力。本課介紹如何保存准入紀錄、比對更新帶來的差異，必要時回到已知可用的舊版。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [mcp-registry-admission](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/outputs/skill-mcp-registry-admission.md)。

## [第 31 課｜MCP Conformance Engineering: Versioning, Evidence, and Operations](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md)

如何判斷兩套 MCP 產品真的遵循同一版本的協定？這堂課介紹相容性測試、證據保存和持續維運，協助釐清表面連線成功卻無法交換完整資料的原因。除了 Python, TypeScript 的課堂材料，也可在 [mcp-conformance-release-gate](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/outputs/skill-mcp-conformance-release-gate.md) 查看這一課另行提供的配套教材。

## [第 32 課｜Program Anatomy: An ELF Reader From Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md)

本課以自有範例介紹 ELF 執行檔的組成，認識檔頭、區段及載入資訊各自描述的內容。適合想理解作業系統如何辨認程式格式與平台差異的讀者。課程目錄列出的練習語言為 Python, TypeScript, Rust。延伸材料 [program-anatomy-elf-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/outputs/skill-program-anatomy-elf-from-scratch.md) 收在這堂課的輸出資料夾。

## [第 33 課｜Disassembly and Control Flow: From Bytes to a Graph You Can Check](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md)

從教學範例觀察機器指令及程式可能經過的分支。這堂課介紹控制流程圖如何呈現不同執行路線，也說明圖上的連線與實際執行紀錄各自能證明哪些事情。這課列有 Python, TypeScript, Rust 教材，另附配套教材 [disassembly-and-control-flow](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/33-disassembly-and-control-flow/outputs/skill-disassembly-and-control-flow.md)，方便把相同問題帶回自己的使用情境。

## [第 34 課｜Lifting to Pseudocode: IR, SSA, and Structuring From Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md)

本課從編譯器使用的中間表示談起，介紹變數定義、運算相依與結構化虛擬碼。可藉此理解工具整理出的可讀文字為何未必和原始程式的名稱與排版相同。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [lifting-to-pseudocode](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/34-lifting-to-pseudocode/outputs/skill-lifting-to-pseudocode.md)。

## [第 35 課｜Evidence, Confidence, and Unknowns in Binary Analysis](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/docs/en.md)

分析自己編譯的程式時，有些資訊可由檔案直接確認，有些只能間接推測。這課介紹如何分開標記事實、推論與未知項，讓讀者判斷每項說法有多少證據。除了 Python, TypeScript 的課堂材料，也可在 [evidence-ledger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/outputs/skill-evidence-ledger.md) 查看這一課另行提供的配套教材。

## [第 36 課｜Rebuild and Prove Equal: Differential Tests, Byte Comparison, and the Evidence Loop](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/36-rebuild-and-prove-equal/docs/en.md)

同一份自有範例重新編譯後，檔案可能不同，行為卻相近。這課從差異測試與位元組比較說明如何定義一致性，辨別有限案例通過與完整等價之間的距離。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [rebuild-and-prove-equal](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/36-rebuild-and-prove-equal/outputs/skill-rebuild-and-prove-equal.md) 收在這堂課的輸出資料夾。

## [第 37 課｜The Reverse Engineering Landscape: History, Tool Families, and How a Decompiler Is Built](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/docs/en.md)

這課回顧逆向工程工具的歷史與分類，認識不同工具如何把機器層資訊轉成方便人閱讀的表示。適合釐清編譯器、反組譯器與反編譯器的工作範圍。這課列有 Python, TypeScript 教材，另附配套教材 [the-reverse-engineering-landscape](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/outputs/skill-the-reverse-engineering-landscape.md)，方便把相同問題帶回自己的使用情境。

## [第 38 課｜Calling Conventions and Stack Frames: System V, Windows x64, and AArch64](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/docs/en.md)

一樣的函式在 Windows 與其他平台上可能以不同方式傳遞參數。本課對照幾種常見呼叫慣例，介紹堆疊框架和暫存器在跨平台程式設計中的角色。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [calling-conventions-and-stack-frames](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/outputs/skill-calling-conventions-and-stack-frames.md)。

## [第 39 課｜Compiler Idioms: What Optimization Does to Your Code and How to Read It Back](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/docs/en.md)

編譯器可能省略重複運算、合併迴圈或改變指令順序。這堂課從自己撰寫的簡單範例說明最佳化如何改變最終表示，幫助理解效能與可讀性之間的差異。除了 Python, TypeScript 的課堂材料，也可在 [compiler-idioms-and-optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/outputs/skill-compiler-idioms-and-optimization.md) 查看這一課另行提供的配套教材。

## [第 40 課｜Linking, Loading, and Stripped Binaries: PLT, GOT, Imports, Fixups, and Function Identification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/docs/en.md)

程式使用外部函式庫時，部分名稱與位址要等到連結或載入時才能決定。這堂課介紹不同階段保留的資訊，以及移除符號名稱後讀者還能確認哪些事實。課程目錄列出的練習語言為 Python, TypeScript, Rust。延伸材料 [linking-loading-and-stripped-binaries](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/outputs/skill-linking-loading-and-stripped-binaries.md) 收在這堂課的輸出資料夾。

## [第 41 課｜Recovering Data and Types: Structs, Arrays, C++ Objects, and DWARF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/41-recovering-data-and-types/docs/en.md)

同樣的一段資料可以被解讀成多種型別。本課介紹陣列、結構和類別物件的記憶體表示，說明除錯資訊如何協助核對欄位排列與原本設計的資料型別。這課列有 Python, TypeScript 教材，另附配套教材 [recovering-data-and-types](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/41-recovering-data-and-types/outputs/skill-recovering-data-and-types.md)，方便把相同問題帶回自己的使用情境。

## [第 42 課｜Dynamic Analysis of Your Own Program: Debuggers, Traces, and Confirming Static Claims](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/docs/en.md)

這堂課將分析範圍限定在自己的程式，比較事先閱讀得到的預測與實際執行紀錄。可以理解單次觀察只會涵蓋某些路徑，無法直接推論所有輸入的行為。原課程以 Python, TypeScript 為例，想看課後如何應用，可一併閱讀配套教材 [dynamic-analysis-of-your-own-program](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/outputs/skill-dynamic-analysis-of-your-own-program.md)。

## [第 43 課｜Beyond Native Code: Python, JVM, .NET, and WebAssembly Bytecode](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/43-bytecode-and-managed-formats/docs/en.md)

Python、JVM、.NET 和 WebAssembly 各有不同的中介格式。這課比較位元組碼與原生指令的角色，說明相同邏輯如何由不同的執行環境載入和解讀。除了 Python, TypeScript 的課堂材料，也可在 [bytecode-and-managed-formats](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/43-bytecode-and-managed-formats/outputs/skill-bytecode-and-managed-formats.md) 查看這一課另行提供的配套教材。

## [第 44 課｜Binary Diffing and Symbolic Execution: Matching Functions and Solving for Inputs](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/docs/en.md)

用自有程式的兩個版本認識差異分析和符號執行，理解如何表達輸入條件與可能結果。這課也能幫助區分實際觀察過的行為和依條件推導出的可能情形。課程目錄列出的練習語言為 Python, TypeScript。延伸材料 [binary-diffing-and-symbolic-execution](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/outputs/skill-binary-diffing-and-symbolic-execution.md) 收在這堂課的輸出資料夾。

## [第 45 課｜AI-Assisted Reverse Engineering: LLM Decompilers, Analysis Agents, and Ground Truth](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/docs/en.md)

模型生成的程式說明有時十分流暢，卻會自行猜測變數用途。本課介紹以已知正解的教材檢查模型分析品質，辨別確實有依據的內容與需要另行確認的推測。這課列有 Python, TypeScript 教材，另附配套教材 [ai-assisted-reverse-engineering](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/outputs/skill-ai-assisted-reverse-engineering.md)，方便把相同問題帶回自己的使用情境。

查核於 2026-12-18 · [目錄快照](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 按課程目錄及教材清單整理，舉例為應用說明，未執行範例。
