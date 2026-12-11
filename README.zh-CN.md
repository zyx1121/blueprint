<!-- 翻译自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章节，英文版更新时一起改。 -->

<div align="center">

<h1>blueprint</h1>

<p><strong>像在方格纸上画平面图：拖出房间、画墙，角落会自动吸附。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx1121/blueprint/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx1121/blueprint/actions)
[![Live](https://img.shields.io/badge/live-blueprint.zyx1121.winlab.tw-000000?style=flat-square)](https://blueprint.zyx1121.winlab.tw)
[![License](https://img.shields.io/github/license/zyx1121/blueprint?style=flat-square)](LICENSE)

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

</div>

![Blueprint hero](docs/hero.png)
<sub>两个用矩形画的房间，第三个由三条线围成，还有一面吸附在共用角落的隔间墙。</sub>

排版工具通常不是完整的 CAD，就是没有比例尺的白板。Blueprint 介于两者之间：无限的 SVG 画布、真实的比例尺，以及会互相吸附的形状，四面墙就成为一个房间。

## 功能

- **画矩形与线**：在无限画布上以公分为单位，附实时比例尺。
- **吸附角落、边与格线**：拖曳时吸附，并显示对齐参考线。
- **自动围成面**：围成一圈的线变成多边形，穿过面的线会把它切开，删除共用的墙会把两个面合并。
- **用数字编辑**：选取顶点、墙或房间，以 0.1 公分为单位输入精确尺寸。
- **一起画**：每位访客编辑同一张图，每次修改会立刻出现在其他开着的页面。

## 快速开始

打开 [blueprint.zyx1121.winlab.tw](https://blueprint.zyx1121.winlab.tw)。

在本机运行：

```sh
bun install
bun dev
```

页面开在 `http://localhost:3000`。单纯的 `bun dev` 没有服务器，所以图只存在那个分页。

## 使用方式

用按键选工具，再在画布上拖曳。

| 按键        | 动作       |
| ----------- | ---------- |
| `V`         | 选取与移动 |
| `R`         | 矩形       |
| `L`         | 线         |
| `H`、空白键 | 平移       |
| 滚轮        | 平移       |
| Ctrl+滚轮   | 缩放       |
| `⌫`         | 删除选取   |
| `⌘Z`、`⇧⌘Z` | 复原、重做 |

## 设置

| 参数       | 作用                              | 预设   |
| ---------- | --------------------------------- | ------ |
| `PORT`     | 服务器的 port                     | `3000` |
| `WEB_DIR`  | 静态输出所在的文件夹              | `web`  |
| `DATA_DIR` | `doc.json` 与每日备份所在的文件夹 | `data` |

## 运作方式

```mermaid
flowchart LR
  A[Browser] -- POST /api/ops --> B[server/main.ts]
  B -- server-sent events --> A
  B --> C[(data/doc.json)]
```

编辑器是 Next.js 的静态输出，用纯 SVG 绘图。`server/main.ts` 编译成一个 Bun 可执行文件，提供静态档并保存共用的图。页面把修改送到 `/api/ops`，服务器再透过 `/api/events` 送给其他页面。服务器写入 `doc.json`，每天另存一份备份。没有任何机密。

## 其他

给 AI agent 的结构化信息与开发说明在[英文版](README.md#for-ai-agents)。

## 授权

[MIT](LICENSE)
