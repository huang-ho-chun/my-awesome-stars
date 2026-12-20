---
title: SkillOpt
repository: microsoft/SkillOpt
category: AI Agent & 大模型
tags: [框架與引擎, 讓技能指引從失敗案例中改善]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc
tested: false
confidence: 中
score: 77
priority: P3
feature_count: 8
---

# SkillOpt｜讓技能指引從失敗案例中改善

**77 / 100 · P3**　[官方專案](https://github.com/microsoft/SkillOpt) · [回分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [睡眠模式回顧](#睡眠模式回顧)
- [回放與驗證](#回放與驗證)
- [小幅修訂](#小幅修訂)
- [保留驗證集](#保留驗證集)
- [失敗紀錄與整體調整](#失敗紀錄與整體調整)
- [輸出可移用文件](#輸出可移用文件)
- [切換服務與題組](#切換服務與題組)
- [監看進度](#監看進度)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/microsoft/SkillOpt/blob/1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc/README.md) · [專案首頁](https://github.com/microsoft/SkillOpt)  |
| 類型 | 技能文件最佳化與回顧工具 |
| 平台 | Python 套件，另依使用的代理設定 |
| 費用 | 回放與候選測試會耗用模型額度 |
| 中文 | 依模型與測試材料，未見繁中管理介面保證 |
| 離線 | 可讀本機紀錄，回放不保證全離線 |
| 硬體 | 依模型後端，未列統一 GPU 需求 |
| 維護 | [v0.2.0](https://github.com/microsoft/SkillOpt/releases/tag/v0.2.0)加入 Sleep，預覽能力需確認安裝版本 |

## 02. 專案介紹

SkillOpt 是改善 AI Agent Skill 的工具與研究框架。它把寫給 Agent 的 Skill 文件當成可優化的對象：讓 Agent 執行一組任務，根據結果提出文字修改，再以保留的驗證任務決定要不要採用。它不是訓練新的語言模型，也不是一般聊天工具。適合已經在維護 Skills、而且能判斷修改是否帶來改善的人。專案另有 **SkillOpt-Sleep**，從日常 Agent 工作紀錄找重複問題，產生待審核的改善提案。

如果一份筆記整理規則常漏掉來源，可以先留下幾份失敗的範例，再看它建議加了什麼、是否讓下一份筆記也正確附上來源。

## 03. 功能詳細介紹

### 睡眠模式回顧

SkillOpt-Sleep 可從 Claude Code、Codex 或 Copilot 過往工作紀錄找出經常反覆糾正的部分。先限縮到單一類型的任務，避免把某次臨時需求加入所有工作都要遵循的規則。

### 回放與驗證

讓舊版與候選版重做相同工作，比較結果。例如原本只保留標題，修改後能補回來源，還需確認沒有把不相關的網址一併留下。回放需要模型服務和可用材料。

### 小幅修訂

優化模型依已評分的任務提出新增、刪除或替換，並限制單次修改量。把每次改動縮在可讀範圍內，較容易找出哪一條規則影響了結果。

### 保留驗證集

預設論文流程要求候選在保留的驗證資料上嚴格進步才採用。可選不同格式的文件做驗收，避免只記住某一份報告的位置或用字。

### 失敗紀錄與整體調整

遭拒的改法會進入紀錄，另有跨輪次的慢速調整。若新指引反覆增加字數卻沒有改善成績，可回看哪些方向已試過，決定是否應先改評分標準。

### 輸出可移用文件

正式流程產生 `best_skill.md`，原目標模型不變。先和現在的技能指引比對，確認沒有新增只適合實驗環境的命令，再視需要採用，不必每次工作都重新跑完整優化。

### 切換服務與題組

可用直接聊天或執行型代理，支援多種供應商與 OpenAI 相容介面。自訂評測之前先確認要比較的是文件品質還是工具執行成果，兩者需要不同的判定材料。

### 監看進度

選配 WebUI 可在本機 7860 埠查看實驗。從專案環境安裝 `pip install -e ".[webui]"`，執行 `python -m skillopt_webui.app`。對外分享前須設定驗證，個人測試保留預設本機模式即可。

## 04. 實際應用情境

1. 從反覆補來源的工作紀錄找出一條能重用的指引。

2. 選三種表頭不同的報告，檢查候選規則是否仍能完整擷取欄位。

3. 保留先前已通過的任務，確認改進長文整理時沒有破壞短文格式。

## 05. 安裝與使用方式

先在獨立 Python 環境執行 `python -m pip install skillopt`。確認 `skillopt-sleep --help` 可用後，依[回顧模式說明](https://github.com/microsoft/SkillOpt/blob/1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc/docs/sleep/README.md)選擇紀錄來源。
1. 先挑一個你常用且有明確失敗案例的 Skill，保存原版與幾個測試任務。
2. 依 [SkillOpt-Sleep 文件](https://github.com/microsoft/SkillOpt/blob/main/docs/sleep/README.md)了解紀錄擷取、回放、驗證和人工採用的流程。README 指向 `skillopt-sleep` CLI，基本套件可用 Python 套件方式安裝。
3. 先在副本或小範圍任務試跑，檢查它提出了什麼修改、驗證有沒有涵蓋你重視的失敗。
4. 只有你核對結果後才把新 Skill 用到日常工作。完整 SkillOpt 訓練流程可等你有穩定評分方式再研究。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 人工修訂 | 已知哪句需要更改 | 需自己設計回歸測試 |
| [Harness²](google-research--harness2.md) | 同時比較多種代理元件 | 環境與評測成本較高 |
| SkillOpt | 有多份相似失敗紀錄 | 回放前需先整理可用案例 |

## 07. 綜合評價

**優先試一次手動回顧。** 能夠提出有來由、可以撤回的修改才值得保留。只有一份文件的特殊格式時，直接註記例外更省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **77** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/microsoft/SkillOpt/blob/1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc/README.md) · [更新紀錄](https://github.com/microsoft/SkillOpt/commits/1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc/) · [查核版本 1bbd797](https://github.com/microsoft/SkillOpt/tree/1bbd79713ced71f8e1e82a8ece8b55f57f7dcfdc) · 2026-12-19 · [返回收藏](../README.md)
