---
title: "Claude Code Game Studios"
repository: Donchitos/Claude-Code-Game-Studios
category: AI Agent & 大模型
tags: [遊戲製作範本, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: abc0de79d6ceb0b5d7aa693945849b3937afbe6a
tested: false
confidence: 中
feature_count: 10
score: 75
priority: P3
---

# Claude Code Game Studios｜從一個玩法原型安排美術、測試與交付

**75 / 100 · P3 · ★★★**　[官方專案](https://github.com/Donchitos/Claude-Code-Game-Studios) · [分類導覽](../dashboard/ai.md)

上手門檻 **中高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [起步與縮小範圍](#起步與縮小範圍)
- [引擎與現有專案](#引擎與現有專案)
- [工作嚴謹度](#工作嚴謹度)
- [玩法設計](#玩法設計)
- [美術與介面](#美術與介面)
- [製作計畫](#製作計畫)
- [協同製作](#協同製作)
- [品質檢查](#品質檢查)
- [階段驗收與發行](#階段驗收與發行)
- [自訂流程](#自訂流程)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/Donchitos/Claude-Code-Game-Studios/blob/abc0de79d6ceb0b5d7aa693945849b3937afbe6a/README.md) · [發行頁](https://github.com/Donchitos/Claude-Code-Game-Studios/releases) |
| 類型 | 遊戲製作範本 |
| 平台 | Claude Code、Git 與 Bash，Windows 需 Git for Windows |
| 費用 | 模型、引擎和素材成本分開 |
| 中文 | 官方工作流程以英文為主，繁中產出需確認 |
| 離線 | 可本機保存遊戲，模型協作另需可用服務 |
| 硬體 | 小型網頁原型可從瀏覽器起步，3D 需求依引擎與資產 |
| 維護 | 查核版本提交於 2026-11-09，可查[變更紀錄](https://github.com/Donchitos/Claude-Code-Game-Studios/commits/abc0de79d6ceb0b5d7aa693945849b3937afbe6a/) |

## 02. 專案介紹

同樣是做一個小遊戲，有時只想知道操作好不好玩，有時已經要分工處理關卡、美術與發行。這個範本把兩種工作量放在同一個專案裡。初期可以先做一個能玩的網頁原型，等核心操作成立，再加入設計文件、素材規格和測試要求。

最有用的地方是能把抽象的意見拆成可驗收的修改。像是「跳躍太飄」，可以先記錄落地時間、按鍵反應和試玩回饋，再決定要調哪個參數。官方列出 75 個技能，以下依工作用途分組，完整名稱見[指令表](https://github.com/Donchitos/Claude-Code-Game-Studios/blob/abc0de79d6ceb0b5d7aa693945849b3937afbe6a/README.md#slash-commands)。

## 03. 功能詳細介紹

### 起步與縮小範圍

`/start` 依目前階段提供入口，`/prototype` 把一句玩法描述變成可試玩的雛形。若目標是驗證操作，先限制一個畫面、一種動作和一個過關條件，必要時用 `/cut` 縮減內容。

### 引擎與現有專案

預設從 Web 起步，另支援 Godot 4、Unity 和 Unreal Engine 5。`/setup-engine` 記錄選擇與版本，`/adopt` 用於既有作品。正式導入前先在副本核對資料夾配置。

### 工作嚴謹度

`/project-settings` 查看目前設定，可切換團隊共用與個人設定，也能只讓特定系統採用更完整的審閱。簡單原型可先降低文件負擔，核心存檔功能再提高驗收要求。

### 玩法設計

`/brainstorm` 收集想法，`/map-systems` 畫出關係，`/design-system` 定義規則。若角色速度改變，透過設計變更檢查同步找出受影響的跳台距離和計時條件。

### 美術與介面

`/art-bible` 統一風格，`/asset-spec` 描述素材需求，`/asset-audit` 核對缺漏。`/ux-design` 和 `/ux-review` 另看玩家是否知道下一步，避免畫面漂亮卻難以操作。

### 製作計畫

架構決策、工作拆分和進度追蹤各有指令。`/create-stories` 可把功能切成小任務，再用 `/story-readiness` 與 `/story-done` 檢查需求和完成標準。

### 協同製作

團隊指令能依戰鬥、敘事、關卡、介面、音效等主題安排協作。先挑一個關卡測試，要求各角色共用相同的角色速度與場地尺寸，避免成果彼此衝突。

### 品質檢查

提供平衡、範圍、效能和一致性檢查。`/smoke-check` 先看能否開局，`/soak-test` 看長時間運作，`/regression-suite` 再驗證舊功能。報告應附實際試玩或測試證據。

### 階段驗收與發行

`/vertical-slice` 聚焦一段完成度較高的體驗，`/playtest-report` 整理回饋，後續可製作在地化、發布清單、修補紀錄和版本說明。完成清單不表示已實際上架。

### 自訂流程

`/skill-test` 有靜態檢查、分類評量、規格驗證及覆蓋報告，`/skill-improve` 可反覆調整。若只做一次性作品，先使用現成流程，不必維護整套角色配置。

## 04. 實際應用情境

1. 做一個黃昏才會出現稀有魚的釣魚原型，確認時間變化能被玩家察覺。
2. 選同一段跳躍關卡，比較兩種重力設定的落點和操作感。
3. 發行前檢查新手教學、音量設定和重新開始是否都能運作。

## 05. 安裝與使用方式

1. 透過 GitHub 範本建立獨立專案，Windows 先確認 Git Bash 和 Claude Code 可用。
2. 在含 CLAUDE.md 與 project.yaml 的根目錄開啟 `claude`，從子目錄啟動可能漏掉專案規則。
3. 使用 `/start` 或 `/prototype` 加上一句原創玩法，開啟成品實際玩一輪，再決定是否擴充。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 直接請助理製作單頁遊戲|一次性驗證|後續規格需自己整理 |
| 引擎官方範例|專注學習特定操作|缺少跨角色的工作安排 |

## 07. 綜合評價

**先用最小原型試一輪。** 需要反覆協調美術和玩法時，再增加專案文件與分工。若第一輪只有設計書，要求先交付能實際操作的場景。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 10 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **75** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/Donchitos/Claude-Code-Game-Studios/blob/abc0de79d6ceb0b5d7aa693945849b3937afbe6a/README.md) · [專案快照 abc0de7](https://github.com/Donchitos/Claude-Code-Game-Studios/tree/abc0de79d6ceb0b5d7aa693945849b3937afbe6a) · [回收藏首頁](../README.md)
