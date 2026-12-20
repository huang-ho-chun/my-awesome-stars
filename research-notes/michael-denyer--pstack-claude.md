---
title: "pstack-claude"
repository: michael-denyer/pstack-claude
category: AI Agent & 大模型
tags: [Agent Skills, 讓不同助理執行同一套驗證流程]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: e7a33843782be4657b28b1207c24a51cb722d96e
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 79
priority: P3
confidence: 中
---

# pstack-claude｜讓不同助理執行同一套驗證流程

**79 / 100 · P3**　[官方專案](https://github.com/michael-denyer/pstack-claude) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [安裝預覽](#安裝預覽)
- [任務分流](#任務分流)
- [自動啟動與模型偏好](#自動啟動與模型偏好)
- [追查與修正](#追查與修正)
- [驗證資產](#驗證資產)
- [形式驗證](#形式驗證)
- [移植差異](#移植差異)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/michael-denyer/pstack-claude/blob/e7a33843782be4657b28b1207c24a51cb722d96e/README.md) · [下載快照](https://github.com/michael-denyer/pstack-claude/archive/e7a33843782be4657b28b1207c24a51cb722d96e.zip) |
| 類型 | 跨工具流程外掛 |
| 平台 | Claude Code、Codex、Pi、Copilot 等，npm 途徑需 Node.js 20 以上 |
| 費用 | 模型與多代理用量依宿主 |
| 中文 | 英文文件，可用繁中描述目標，需自行驗收 |
| 離線 | 可離線讀流程，實作依宿主連線 |
| 硬體 | 無固定硬體門檻，視專案測試而定 |
| 維護 | [查核版本 e7a3384](https://github.com/michael-denyer/pstack-claude/tree/e7a33843782be4657b28b1207c24a51cb722d96e) · [歷史紀錄](https://github.com/michael-denyer/pstack-claude/commits/e7a33843782be4657b28b1207c24a51cb722d96e/)，未推定發版週期 |

## 02. 專案介紹

這是 Lauren Tan 的 Cursor pstack Skills 的跨工具移植版。它為不同 Agent 調整工作流程，並提供 open-pstack 安裝器和 poteto-mode 任務入口。可以把驗證方式、規劃習慣與任務分工整理成可重用的流程，減少每次都要重述的要求。

例如管理介面換頁後，原本的日期篩選突然消失。這類問題很容易得到「已經修好」的答覆，卻少了能重複確認的步驟。可以要求它先記錄操作順序與錯誤畫面，再拿相同資料重做一次。日後另一位助理接手，也能根據同一組條件判斷錯誤有沒有復發。

## 03. 功能詳細介紹

### 安裝預覽

`open-pstack` 先偵測環境，`--list` 可看辨識結果，`--dry-run` 列出將執行的步驟。若只打算給其中一套助理使用，以 `--only` 指定名稱。`--yes` 會涵蓋所有偵測到的工具。

### 任務分流

以 `poteto-mode` 描述目標，交代要釐清原因、修復錯誤或確認結果。若只想取得診斷，可指定停在重現與調查階段，先檢查問題是否真的存在。

### 自動啟動與模型偏好

`setup-pstack` 可切換自動分流、調整預設模型和角色推理強度。不同宿主觸發點各異，Codex 另需在 `/hooks` 確認信任，其他環境可查[分流對照](https://github.com/michael-denyer/pstack-claude/blob/e7a33843782be4657b28b1207c24a51cb722d96e/docs/reference.md#automatic-routing)。

### 追查與修正

`how` 追查目前行為，`why` 嘗試找回原本的設計理由。局部錯誤有明確證據時可走較短路線，若跨函式邊界則先由 `architect` 釐清改動範圍。

### 驗證資產

把容易復發的流程整理成專案驗證技能，列出重現資料、執行條件與成功訊號。對多個人共同更新同一份報表的情況，可加上「第二次執行不應多出重複列」的驗收要求。

### 形式驗證

`create-formal-verification-skill` 適合測試難以覆蓋的併發狀態，例如取消和完成同時抵達時只能進入一個結束狀態。先列出不可違反的條件，並確認團隊能重跑留下的工具。

### 移植差異

這個版本追蹤 Cursor 上游，也保留部分明確列出的政策差異。移到另一套宿主前，先確認自動分流、子代理與模型設定是否都能作用，單靠技能名稱無法判斷。

## 04. 實際應用情境

1. 篩選條件消失時，記錄翻頁前後畫面。
2. 週報重跑出現兩列，保存能重現的輸入。
3. 換助理時沿用同一筆測試，對照兩邊提出的證據。

## 05. 安裝與使用方式

1. 在 Windows 終端機確認 `node --version`，先執行 `npx open-pstack --list`。
2. 以 `npx open-pstack --only codex --dry-run` 預覽，確認目標後才移除最後的預覽參數。
3. 新對話明確指定 `poteto-mode`，要求只列出重現步驟，確認沒有直接改檔。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| pstack-claude | 跨宿主統一管理 | 要核對分流設定 |
| backnotprop 的 pstack | 單獨挑技能 | 自行處理相依項目 |
| 手寫驗收單 | 偶發任務 | 需人工持續更新 |

## 07. 綜合評價

**經常換助理又有固定驗收方式時值得試。** 若每次只改一行文案，啟動完整流程的成本可能超過修改本身。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 22 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **79** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/michael-denyer/pstack-claude/blob/e7a33843782be4657b28b1207c24a51cb722d96e/README.md) · [版本 e7a3384](https://github.com/michael-denyer/pstack-claude/tree/e7a33843782be4657b28b1207c24a51cb722d96e) · 查核於 2026-12-19，未安裝或執行。
