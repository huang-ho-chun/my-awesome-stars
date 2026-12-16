---
title: MCP for Blender
repository_id: 944414751
repository: ahujasid/mcp-for-blender
category: 設計與可視化工具
tags:
- Blender
- MCP
- 3D
- 場景預覽
license: GPL-3.0-or-later
research_template_version: '1.0'
research_level: A
research_status: completed
last_reviewed: '2026-12-16'
reviewed_commit: 4cae3ff6fd797c89a04a954a27f837d7dbcebc78
tested: false
score: 91
priority: P1
confidence: 中
---

# MCP for Blender｜讓 Codex 在 Blender 裡搭場景、改材質與試鏡位

**91 / 100　·　P1　·　★★★★★**　 [官方專案](https://github.com/ahujasid/mcp-for-blender) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **中**　｜　維護成本 **中**　｜　文件查核可信度 **中**　｜　未實測

> 想知道同一條街景從人行道或二樓看出去有什麼差別，可以請 AI 在同一份 Blender 場景裡設兩台相機，留下可繼續編輯的構圖。

| 快速了解 | 使用決策 |
|---|---|
| 適合 | 快速搭景、重複調整多個物件、比較構圖 |
| Windows | 需有 Blender、附加元件與能使用 MCP 的 AI 客戶端 |
| 成本 | 先用內建物件與本機預覽。AI 模型、外部生成及雲端算圖另計 |
| 注意 | 工具可以修改開啟中的場景，請先另存測試副本 |
| 本次查核 | 官方使用說明及套件發行資料，未安裝或實測 |

**值得先試一個小場景。** 一次只改相機、材質或燈光其中一項，便能看出工具有沒有遵守限制。角色表演、動作節奏和成品美術仍需人工審看。

<details>
<summary>展開文章目錄</summary>

- [01 專案概覽](#01-專案概覽)
- [02 使用背景](#02-使用背景)
- [03 核心功能](#03-核心功能)
- [04 適用情境](#04-適用情境)
- [05 使用流程](#05-使用流程)
- [06 安裝與使用需求](#06-安裝與使用需求)
- [07 維護狀態](#07-維護狀態)
- [08 授權與風險](#08-授權與風險)
- [09 替代方案](#09-替代方案)
- [10 個人應用價值](#10-個人應用價值)
- [11 Codex 整合](#11-codex-整合)
- [12 研究結論](#12-研究結論)

</details>

## 01. 專案概覽

[MCP for Blender](https://github.com/ahujasid/mcp-for-blender) 是社群開發的第三方整合，與 Blender Foundation 無隸屬關係。它讓支援 MCP 的 AI 助理操作 Blender，能詢問現有場景、建立物件，也能修改材質或擷取視窗畫面供核對。

## 02. 使用背景

若每次換構圖都重新生成一張概念圖，招牌位置、路寬和建築比例可能一起改變，很難判斷是哪項調整讓畫面變好。把街景先搭成簡單的 3D 草模，固定物件，只改相機位置，就能比較視線遮擋、景深和前後景比例。

## 03. 核心功能

| 工作 | 可以提出的要求 | 人要檢查什麼 |
|---|---|---|
| 場景盤點 | 列出相機、主要物件及尺寸 | 名稱和數量是否符合物件清單 |
| 草模配置 | 沿路邊等距排列六個花盆 | 有沒有重疊、穿牆或懸空 |
| 材質調整 | 只把招牌底色改成深藍 | 共用材質有沒有連帶改到其他物件 |
| 畫面回看 | 顯示相機視角，逐一比較 | 主體位置、比例及光線是否符合需求 |

## 04. 適用情境

做動畫前可以先用方塊代替建築、圓柱代替樹木，試拍攝路線是否會穿過障礙物。若路線確定才導入精緻資產，構圖需要重做時，損失的主要是草模時間。另一種用途是反覆調整商品展示台，保留主體比例、相機與背景，只更換燈位。

## 05. 使用流程

```mermaid
flowchart LR
    A[另存測試場景] --> B[讓 Codex 先盤點]
    B --> C[指定可變動的物件]
    C --> D[在 Blender 檢查結果]
    D --> E{符合需求嗎}
    E -->|是| F[另存新版本]
    E -->|否| G[回到副本並縮小任務]
    G --> C
```

第一輪請明講「只讀取、不修改」。當回報與畫面相符，再讓它編輯一個具名物件。單看聊天視窗中的完成訊息，無法確認 Blender 裡的實際結果。

## 06. 安裝與使用需求

專案列出 Blender 3.0 以上、Python 3.10 以上與 uv。Windows 已有 uv 的使用者可參考[快速設定](https://github.com/ahujasid/mcp-for-blender#quickstart)的 `uvx mcp-for-blender setup`。執行前先確認要設定的客戶端，因為它會寫入設定並安裝、啟用 Blender 附加元件。

也能按文件分別加入 MCP 伺服器及附加元件。完整重啟 Codex，開啟 Blender，按 `N` 展開 3D 視窗側欄，在 MCP for Blender 分頁確認服務已啟動。若已有可用連線，不需重複註冊。

## 07. 維護狀態

[PyPI 套件紀錄](https://pypi.org/project/mcp-for-blender/2.6.7/)顯示 2026 年 12 月 16 日發布 2.6.7。舊教學常寫作 `blender-mcp`，新安裝請用 `mcp-for-blender`。專案說明舊設定可繼續用，遇到功能差異先核對伺服器與附加元件版本。

## 08. 授權與風險

專案自 2.4.0 起採 GPL-3.0-or-later，2.3.4 及以前採 MIT。外部模型與素材另查各自條款。工具預設可在 Blender 執行 Python，建議僅限本機連線，啟用 `BLENDER_MCP_SAFE_MODE=1` 做額外檢查，且仍要保留原檔。

專案預設傳送基本匿名用量資訊，另行同意後可包含提示詞和畫面。設定 `DISABLE_TELEMETRY=true` 可關閉該專案的遙測，AI 客戶端及外部服務的資料處理則需另外確認。

## 09. 替代方案

已知單一物件要移動多少，直接在 Blender 輸入數值通常更快。只想請 AI 評論構圖，提供去識別的截圖即可。需要反覆核對場景、變更多個物件，又想保留可編輯的 3D 結果，才值得接入 MCP。

## 10. 個人應用價值

剪輯影片前可先搭一組簡單的桌面或街角，保留全景、中景和特寫三個鏡位。先把預覽畫面排進時間軸，確認切換是否順暢，再決定哪些鏡頭值得精修和算圖。

## 11. Codex 整合

[專案的 Codex 設定](https://github.com/ahujasid/mcp-for-blender#codex)提供一般 MCP 連線及外掛兩種選擇。一般連線就能先試場景操作。若已有 Blender Skill，可把物件命名、鏡位與禁止改動的範圍寫成固定指令，執行後要求回報具體變更。

## 12. 研究結論

**推薦先用空白場景驗收。** 讓 Codex 讀出預設物件，再複製方塊、命名並沿 X 軸移動 3 公尺。確認只增加一件物件、原方塊沒動、燈光與相機保持原樣。最後請它重新讀取尺寸與位置，對照 Blender 面板。

直接操作可編輯的場景是主要加分點。扣分來自兩端設定、執行權限及人工檢查成本。若只是偶爾調色或換鏡位，手動操作更省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **91** | **100** |

分數按本篇使用情境與公開文件估計，未做效能測試。

</details>

## 參考資料

- [專案說明、安裝與可用功能](https://github.com/ahujasid/mcp-for-blender)
- [PyPI 2.6.7 發行資訊與授權](https://pypi.org/project/mcp-for-blender/2.6.7/)
- [安全模式](https://github.com/ahujasid/mcp-for-blender#safe-mode)與[遙測設定](https://github.com/ahujasid/mcp-for-blender#telemetry-control)

查核於 2026-12-16 · [專案快照 4cae3ff](https://github.com/ahujasid/mcp-for-blender/tree/4cae3ff6fd797c89a04a954a27f837d7dbcebc78) · [返回分類清單](../README.md)
