# minimal-concept-diagrams｜GitHub 專案導覽

> 來源：[專案 README](https://github.com/longhaiqwe/minimal-concept-diagrams#readme)（查閱日期 2026-12-29）。

## 1. 這是什麼？

這套 Agent Skill 將文章中的因果、分類或比較整理成中文概念圖。它以手機閱讀為出發點，控制圖上的文字密度，並提供可編輯的 SVG 和可直接插入文章的 PNG。

## 2. 對我有什麼用？

寫教學筆記時，可以把一段需要反覆說明的關係畫清楚。後續要修文字、移動標籤或改配色，能直接調整 SVG 再匯出。

## 3. 使用情境

- 用短因果鏈說明一項改變如何影響結果。
- 把兩種條件交叉形成的四種情況畫成四象限。
- 把前後測資料放在同一比例尺上，方便讀者比較變化。

## 4. 我要怎麼用？

可依 README 執行 `npx skills add longhaiqwe/minimal-concept-diagrams`，再交給 Agent 一段原文，說明讀者應從圖中看懂什麼。需要自行轉成 PNG 時，可用專案的 `scripts/render_svg.py`，需要 Python 3 和 Chrome、Chromium 或 Edge。匯出後用手機預覽，核對縮小後的標籤和數字。

## 5. 值不值得研究？

適合經常替中文文章做小圖解的人。可先拿一段已有明確比較或因果關係的筆記試用，看看圖能否在一個畫面內說清楚，以及輸出的 SVG 是否方便後續編輯。
