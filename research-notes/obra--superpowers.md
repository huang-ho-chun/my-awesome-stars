---
title: "Superpowers"
repository: obra/superpowers
category: AI Agent & 大模型
tags: [代理工作流程, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 522986dabe61efd8bee711a6ffe30df679cf6195
tested: false
confidence: 中
feature_count: 15
score: 88
priority: P2
---

# Superpowers｜讓助理從需求確認一路做到驗收

**88 / 100 · P2 · ★★★★**　[官方專案](https://github.com/obra/superpowers) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 15 項功能索引</summary>

- [了解技能何時生效](#了解技能何時生效)
- [釐清需求與構想](#釐清需求與構想)
- [寫出可驗收的計畫](#寫出可驗收的計畫)
- [隔離工作目錄](#隔離工作目錄)
- [單一對話執行](#單一對話執行)
- [逐項委派與審查](#逐項委派與審查)
- [平行處理獨立任務](#平行處理獨立任務)
- [先看到失敗再修正](#先看到失敗再修正)
- [逐層排錯](#逐層排錯)
- [交付前驗證](#交付前驗證)
- [提出審查需求](#提出審查需求)
- [處理審查意見](#處理審查意見)
- [分支收尾](#分支收尾)
- [診斷技能本身](#診斷技能本身)
- [撰寫自訂技能](#撰寫自訂技能)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/README.md) · [發行頁](https://github.com/obra/superpowers/releases) |
| 類型 | 代理工作流程 |
| 平台 | Codex App、Codex CLI、Claude Code、Cursor 等，安裝方式依宿主而異 |
| 費用 | 文件可直接閱讀，代理、審查與模型用量另計 |
| 中文 | 可用繁中描述任務，技能文件為英文 |
| 離線 | 技能在本機載入，實際代理與可選視覺功能可能連網 |
| 硬體 | 執行環境、測試工具與額外工作目錄依專案而定 |
| 維護 | 查核版本提交於 2026-12-12，可查[變更紀錄](https://github.com/obra/superpowers/commits/522986dabe61efd8bee711a6ffe30df679cf6195/) |

## 02. 專案介紹

請助理替匯出工具補一個欄位，做完才發現舊檔讀不回來。Superpowers 用一組可以逐項查看的技能，把需求確認、規劃、執行、測試與審查串起來。使用者可以先看助理對問題的理解，再決定哪些部分要做、用什麼結果證明沒有弄壞原有流程。

專案愈容易受到多處修改影響，事前先定義驗收條件就愈有價值。如果只是修改標題或整理表格，完整流程帶來的文件與審查成本可能過高。第一次試用可挑一個能明確重現的小問題，對照修正前後的結果，看看多做的步驟有沒有發現真正的遺漏。

## 03. 功能詳細介紹

### 了解技能何時生效

[using-superpowers](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/using-superpowers/SKILL.md) 是整套流程的入口。先確認宿主是否發現技能，然後觀察一個新任務有沒有依情境選對做法。只看到已安裝清單，還不能確認本輪實際使用了哪些規則。

### 釐清需求與構想

[brainstorming](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming/SKILL.md) 先問想解決的問題與限制，將理解寫成可供修正的設計。介面問題另可用視覺輔助。可請助理列出要保留的操作，避免為了加入選項而改動舊流程。

### 寫出可驗收的計畫

[writing-plans](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-plans/SKILL.md) 根據核准的設計拆分小任務，列明會動到的檔案和驗證方式。閱讀計畫時，只要逐條問「做完我看得到什麼」，就容易發現尚未定義的結果。

### 隔離工作目錄

[using-git-worktrees](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/using-git-worktrees/SKILL.md) 在獨立工作目錄和分支進行變更，先確認初始測試狀態。使用者要留意開啟的是哪一個副本，避免在原目錄檢查尚未合併的功能。

### 單一對話執行

[executing-plans](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/executing-plans/SKILL.md) 讓同一段對話依序完成工作，最後安排整體審查。幾個步驟彼此相依、需要保留同一段背景時，可先選這條較節省用量的路。

### 逐項委派與審查

[subagent-driven-development](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/subagent-driven-development/SKILL.md) 為任務安排獨立代理，逐項檢查是否符合規格及品質要求。可在每個成果完成時就找出偏差，代價是多了交接與審查用量。

### 平行處理獨立任務

[dispatching-parallel-agents](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/dispatching-parallel-agents/SKILL.md) 適合彼此沒有先後關係的問題，例如兩種不同格式的匯入失敗。若兩人都要改同一份設定，應先釐清責任範圍。

### 先看到失敗再修正

[test-driven-development](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development/SKILL.md) 要求先用測試重現缺少的行為，看到失敗後才做最小修改，再確認通過並整理。對使用者而言，修正前的失敗證據尤其重要。

### 逐層排錯

[systematic-debugging](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging/SKILL.md) 聚焦找出原因。遇到偶發匯出失敗，可先對照成功與失敗的材料、執行次序和等待條件，找出能反覆重現的差異，再驗證單一假設。

### 交付前驗證

[verification-before-completion](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion/SKILL.md) 要求在宣稱完成前取得本次檢查結果。可請助理列出執行時間、測試範圍與仍未檢查的情境，分辨舊紀錄和最新結果。

### 提出審查需求

[requesting-code-review](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/requesting-code-review/SKILL.md) 適合分支完成、里程碑或合併前對照規格。請審查者按影響程度排列發現，先處理會遺失資料或讓既有工作無法繼續的問題。

### 處理審查意見

[receiving-code-review](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/receiving-code-review/SKILL.md) 協助釐清意見、核對事實再採取行動。例如有人建議拿掉一個舊欄位，先確認下游報表還有沒有讀取它。

### 分支收尾

[finishing-a-development-branch](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/finishing-a-development-branch/SKILL.md) 在確認測試結果後整理下一步，例如保留分支、合併或準備 PR。若還要實機驗收，可先保留可重現的版本。

### 診斷技能本身

[diagnosing-superpowers](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/diagnosing-superpowers/SKILL.md) 能檢視指定對話，找出技能沒觸發、重複執行或偏離計畫的依據。需要回報時可另做移除敏感資訊的資料包，送出前仍應自行檢查。

### 撰寫自訂技能

[writing-skills](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-skills/SKILL.md) 提供建立與測試技能的方法。常用的匯出檢查清單可以做成技能，另準備一個不該觸發的反例，確認它不會干擾單純閱讀或討論。

## 04. 實際應用情境

1. 修改匯出格式前先留一份舊資料，要求助理同時驗證舊版讀取與新版輸出。
2. 把兩個互不相關的錯誤分開處理，最後列出各自的重現步驟與測試結果。
3. 一段工作反覆重來時，請診斷技能指出從哪一輪開始偏離已核准的計畫。

## 05. 安裝與使用方式

1. 在 Codex App 側欄 Plugins 的 Coding 分類找 Superpowers，按加號依提示安裝。CLI 可用 `/plugins` 搜尋並選 Install Plugin。
2. 開新對話，在測試專案中提出「匯出前增加預覽，但原本的直接匯出仍須保留」，先核對設計和驗收方式。
3. 確認要開始後才進入執行。比較原功能的測試結果、預覽內容與實際匯出檔，要求列明沒做的檢查。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 手寫驗收清單|只改一兩項設定|成本低，需要自己維持流程 |
| [Ponytail](DietrichGebert--ponytail.md)|主要困擾是助理把小修改做得太複雜|偏向縮小變更，仍需自己說明完整需求 |

## 07. 綜合評價

**值得選一個有明確驗收條件的小任務試用。** 能在動工前抓到需求差異，或在交付前發現舊功能退步，就有保留的理由。單次問答與純文字校對不必跑完整開發流程。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **88** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/README.md) · [專案快照 522986d](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195) · [回收藏首頁](../README.md)
