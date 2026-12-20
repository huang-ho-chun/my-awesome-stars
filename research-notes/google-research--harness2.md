---
title: Harness²
repository: google-research/harness2
category: AI Agent & 大模型
tags: [框架與引擎, 用任務結果決定代理的工作方式]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 6868817518876de8fd170c6a8354daca273b6191
tested: false
confidence: 中
score: 59
priority: P5
feature_count: 8
---

# Harness²｜用任務結果決定代理的工作方式

**59 / 100 · P5**　[官方專案](https://github.com/google-research/harness2) · [回分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [可調整的工作元件](#可調整的工作元件)
- [當次任務的改進](#當次任務的改進)
- [多路比較](#多路比較)
- [依序修正](#依序修正)
- [跨任務經驗](#跨任務經驗)
- [選題與執行環境](#選題與執行環境)
- [評分與報告](#評分與報告)
- [保存與續跑](#保存與續跑)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/README.md) · [專案首頁](https://github.com/google-research/harness2)  |
| 類型 | Google Research 代理實驗框架 |
| 平台 | Linux、Python 3.12、uv。Windows 原生支援未確認 |
| 費用 | 本機示範免模型憑證，正式模型呼叫計費 |
| 中文 | 實驗文件以英文為主，未確認繁中支援 |
| 離線 | 示範可不調用模型，正式評測需雲端設定 |
| 硬體 | 未見統一顯示卡門檻，完整實驗另需 Node 20 以上與 Google Cloud CLI |
| 維護 | 提供[實驗手冊](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/docs/EXPERIMENTS.md)與續跑規則，使用前核對相容版本 |

## 02. 專案介紹

Harness² 是 Google Research 發布的 **Agent Harness 改進研究框架**。模型權重保持固定，改的是模型周邊的 system prompt、guardrails、memory、工具指引、subagent、skills、scripts 與 plugins。它讓 Agent 對手上的任務提出候選改法、實際試跑、根據結果整合。也會保存已採用的改法與證據，供後續任務參考。

它適合有可重複測試任務的人研究「Agent 工作方式是否真的變好」，並非安裝後就能自動改善日常聊天的工具。

## 03. 功能詳細介紹

### 可調整的工作元件

選擇要驗證的工具指引、系統提示、記憶或技能。例如摘要中反覆漏掉表格時，可測試增加一條輸出前核對欄位的指示。模型保持相同，才比較容易追查差異來自哪裡。

### 當次任務的改進

一次循環會提出改法、用任務試跑，再整合執行證據。`--k 1` 適合先確認輸出包含修改後的做法和真正交付的成果。若只得到一段計畫文字，還無法判斷工作品質。

### 多路比較

`--mode parallel` 搭配預算 K，分別測試 K 組一般改法與 K 組領域改法，再產生 K 組整合結果。K 代表探索規模，實際模型呼叫次數可能更多，應先看單輪費用。

### 依序修正

`--mode sequential` 會讓下一輪沿用已修訂的做法與前一輪證據。適合先解決讀不到資料，再處理缺少欄位這類有先後關係的問題。比較兩種模式時要固定題目與模型。

### 跨任務經驗

完成後保存被採用的做法與有依據的經驗，供後續改進參考。要知道一條規則能否移用，可另選未看過的題目，對照沿用經驗和從空白開始的結果。

### 選題與執行環境

可依 LAB、JobBench 等評測挑選領域和任務數，用 `--dry-run` 預覽。預設使用 OpenCode，另有 `--substrate cx`。文件提醒後者會停用沙箱，正式評測需另外隔離並限制網路。

### 評分與報告

用 `harness2-judge` 和 `harness2-report` 查結果。兩者的執行器、題組、模式、隨機種子和預算要和原批次相符，否則報表可能沒有涵蓋剛完成的工作。

### 保存與續跑

`runs/` 下保留交付檔、反思、採用的版本與評分。中斷可重複原指令，改模型或選題時另設 `HARNESS2_RUNS_DIR`，避免把舊答案當成新實驗。

## 04. 實際應用情境

1. 同一份筆記故意省去一欄，觀察兩個候選流程誰先找出缺項。

2. 用相同題目比較並行與連續修正，記下重試次數和用量。

3. 換一批陌生文件驗證保留的經驗，檢查是否把先前專案名稱帶進答案。

## 05. 安裝與使用方式

若只是想理解，先看 README 的 Harness components 與 Experiments，再試官方不需模型憑證的本機 demo。README 指定 Linux、Python 3.12、uv。在 repo 根目錄建立環境、安裝 `.[render]`，執行 `harness2-demo --output runs/demo --k 2`，就能看到兩種遞迴模式的示範結果。

需要正式結果時，依[執行說明](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/README.md#run-a-benchmark)設定 Vertex AI，執行 `harness2-setup lab` 和 `harness2-check --bench lab`，先預覽一題，完成後查看產物、評分與報告能否互相對照。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 手動對照 | 兩種指引、少量文件 | 省設定，需自己保留紀錄 |
| [SkillOpt](microsoft--SkillOpt.md) | 只想修改單一技能 | 要準備驗證條件 |
| Harness² | 多種元件一起調整 | 多輪試跑成本高 |

## 07. 綜合評價

**先看免憑證示範。** 若手上已有一組可以重複評分的工作，再投入正式實驗。偶爾修訂提示時，直接比對兩份輸出較省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 15 | 30 |
| 功能實用 | 15 | 20 |
| 工作流程整合 | 8 | 15 |
| 操作便利 | 4 | 10 |
| 使用成本 | 5 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **59** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/README.md) · [更新紀錄](https://github.com/google-research/harness2/commits/6868817518876de8fd170c6a8354daca273b6191/) · [查核版本 6868817](https://github.com/google-research/harness2/tree/6868817518876de8fd170c6a8354daca273b6191) · 2026-12-19 · [返回收藏](../README.md)
