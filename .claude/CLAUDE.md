# EDCC 文檔開發方法論 - 互動式報告

## 專案概述

這是一個單頁互動式網頁應用，用來展示 EDCC（Enterprise Document Collaborative Creation）文檔開發方法論。該方法論描述如何以人類專家為核心、AI 為輔助，高效建構企業級產品文檔。

## 技術棧

- HTML5 單頁應用
- Tailwind CSS（透過 CDN 引入）
- Chart.js（效率對比圖表）
- Google Fonts（Noto Sans TC）
- 無後端、無建構工具

## 程式碼慣例

- 使用繁體中文（zh-Hant）撰寫內容
- CSS 動畫使用 `cubic-bezier` 緩動函數
- 遵循語意化 HTML 結構
- 互動功能使用原生 JavaScript（無框架）

## 檔案結構

- `index.html` - 主要應用程式（包含 HTML、CSS、JS）

## 注意事項

- 修改樣式時注意保持漸層色彩的一致性（主色：cyan-600 / #0891b2）
- Chart.js 圖表在滾動到可視範圍時才渲染（Intersection Observer）
- 所有動畫都使用 CSS transitions 和 keyframes，確保效能
