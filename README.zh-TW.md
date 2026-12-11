<!-- 翻譯自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章節，英文版更新時一起改。 -->

<div align="center">

<h1>blueprint</h1>

<p><strong>像在方格紙上畫平面圖：拖出房間、畫牆，角落會自動吸附。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx1121/blueprint/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx1121/blueprint/actions)
[![Live](https://img.shields.io/badge/live-blueprint.zyx1121.winlab.tw-000000?style=flat-square)](https://blueprint.zyx1121.winlab.tw)
[![License](https://img.shields.io/github/license/zyx1121/blueprint?style=flat-square)](LICENSE)

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

</div>

![Blueprint hero](docs/hero.png)
<sub>兩個用矩形畫的房間，第三個由三條線圍成，還有一面吸附在共用角落的隔間牆。</sub>

排版工具通常不是完整的 CAD，就是沒有比例尺的白板。Blueprint 介於兩者之間：無限的 SVG 畫布、真實的比例尺，以及會互相吸附的形狀，四面牆就成為一個房間。

## 功能

- **畫矩形與線**：在無限畫布上以公分為單位，附即時比例尺。
- **吸附角落、邊與格線**：拖曳時吸附，並顯示對齊參考線。
- **自動圍成面**：圍成一圈的線變成多邊形，穿過面的線會把它切開，刪除共用的牆會把兩個面合併。
- **用數字編輯**：選取頂點、牆或房間，以 0.1 公分為單位輸入精確尺寸。
- **一起畫**：每位訪客編輯同一張圖，每次修改會立刻出現在其他開著的頁面。

## 快速開始

打開 [blueprint.zyx1121.winlab.tw](https://blueprint.zyx1121.winlab.tw)。

在本機執行：

```sh
bun install
bun dev
```

頁面開在 `http://localhost:3000`。單純的 `bun dev` 沒有伺服器，所以圖只存在那個分頁。

## 使用方式

用按鍵選工具，再在畫布上拖曳。

| 按鍵        | 動作       |
| ----------- | ---------- |
| `V`         | 選取與移動 |
| `R`         | 矩形       |
| `L`         | 線         |
| `H`、空白鍵 | 平移       |
| 滾輪        | 平移       |
| Ctrl+滾輪   | 縮放       |
| `⌫`         | 刪除選取   |
| `⌘Z`、`⇧⌘Z` | 復原、重做 |

## 設定

| 參數       | 作用                              | 預設   |
| ---------- | --------------------------------- | ------ |
| `PORT`     | 伺服器的 port                     | `3000` |
| `WEB_DIR`  | 靜態輸出所在的資料夾              | `web`  |
| `DATA_DIR` | `doc.json` 與每日備份所在的資料夾 | `data` |

## 運作方式

```mermaid
flowchart LR
  A[Browser] -- POST /api/ops --> B[server/main.ts]
  B -- server-sent events --> A
  B --> C[(data/doc.json)]
```

編輯器是 Next.js 的靜態輸出，用純 SVG 繪圖。`server/main.ts` 編譯成一個 Bun 執行檔，提供靜態檔並保存共用的圖。頁面把修改送到 `/api/ops`，伺服器再透過 `/api/events` 送給其他頁面。伺服器寫入 `doc.json`，每天另存一份備份。沒有任何機密。

## 其他

給 AI agent 的結構化資訊與開發說明在[英文版](README.md#for-ai-agents)。

## 授權

[MIT](LICENSE)
