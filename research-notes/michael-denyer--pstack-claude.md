# pstack-claude｜GitHub 專案導覽

> 來源：[專案 README](https://github.com/michael-denyer/pstack-claude#readme)（查閱日期 2026-12-13）。

## 1. 這是什麼？

這是 Lauren Tan 的 Cursor pstack Skills 的跨工具移植版。它為不同 Agent 調整工作流程，並提供 open-pstack 安裝器和 poteto-mode 任務入口。

## 2. 對我有什麼用？

可以把驗證方式、規劃習慣與任務分工整理成可重用的流程，減少每次都要重述的要求。

## 3. 使用情境

讓 Agent 為一個容易復發的問題保留可重跑的驗證步驟，供下一次修改使用。

## 4. 我要怎麼用？

依 README 使用需要 Node.js 20 以上的 open-pstack，先以 `npx open-pstack --dry-run` 查看預計變更，再選擇要安裝的工具。Claude Code 與 Codex 也有各自的外掛安裝說明。

## 5. 值不值得研究？

若同時使用多種 Coding Agent，值得看看各工具的移植差異。先在小專案驗證觸發方式，確認與現有 Skills 和 hooks 相容。
