<div align="center">

<h1>blueprint</h1>

<p><strong>Sketch a floor plan like on graph paper: drag out rooms, draw walls, and corners snap.</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx1121/blueprint/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx1121/blueprint/actions)
[![Live](https://img.shields.io/badge/live-blueprint.zyx1121.winlab.tw-000000?style=flat-square)](https://blueprint.zyx1121.winlab.tw)
[![License](https://img.shields.io/github/license/zyx1121/blueprint?style=flat-square)](LICENSE)

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

</div>

![Blueprint hero](docs/hero.png)
<sub>Two rooms drawn as rectangles, a third closed from three lines, and a partition wall snapped to the shared corner.</sub>

A layout tool is usually a full CAD suite or a whiteboard with no scale. Blueprint sits between them: an infinite SVG canvas and a real scale bar. Its shapes snap together, so four walls become a room.

## Features

- **Draw rectangles and lines** in centimetres on an infinite canvas with a live scale bar.
- **Snap corners, edges and grid** while dragging, with alignment guides.
- **Close faces**: lines that form a loop become a polygon, a line across a face splits it, and deleting a shared wall merges the two.
- **Edit by number**: select a vertex, wall or room and type exact sizes in 0.1 cm steps.
- **Draw together**: every visitor edits the same drawing, and each change reaches the other open pages at once.

## Quick start

Open [blueprint.zyx1121.winlab.tw](https://blueprint.zyx1121.winlab.tw).

To run it locally:

```sh
bun install
bun dev
```

The page opens at `http://localhost:3000`. Plain `bun dev` has no server, so the drawing stays in that tab.

## Usage

Pick a tool by key, then drag on the canvas.

| Key         | Action           |
| ----------- | ---------------- |
| `V`         | Select and move  |
| `R`         | Rectangle        |
| `L`         | Line             |
| `H`, Space  | Pan              |
| Wheel       | Pan              |
| Ctrl+Wheel  | Zoom             |
| `⌫`         | Delete selection |
| `⌘Z`, `⇧⌘Z` | Undo, redo       |

## Configuration

| Key        | Sets                                        | Default |
| ---------- | ------------------------------------------- | ------- |
| `PORT`     | Port of the server                          | `3000`  |
| `WEB_DIR`  | Folder of the static export                 | `web`   |
| `DATA_DIR` | Folder for `doc.json` and the daily backups | `data`  |

## How it works

```mermaid
flowchart LR
  A[Browser] -- POST /api/ops --> B[server/main.ts]
  B -- server-sent events --> A
  B --> C[(data/doc.json)]
```

The editor is a static Next.js export that draws with plain SVG. `server/main.ts` compiles to one Bun binary that serves the export and holds the shared drawing. A page sends its edits to `/api/ops`, and the server sends them to every other page over `/api/events`. The server writes `doc.json` and one backup a day. There is no secret.

## For AI agents

Facts for coding agents and LLM tools. The rules for changing the code are in [AGENTS.md](AGENTS.md).

- **Summary**: Next.js floor plan editor on an infinite SVG canvas, with snapping, automatic face closing and one shared drawing on a Bun server.
- **Type**: web
- **Interfaces**: HTTP `https://blueprint.zyx1121.winlab.tw`, `GET /api/doc`, `POST /api/ops`, `GET /api/events` (server-sent events)
- **Install**: `bun install`
- **Run**: `bun run build && bun build --compile server/main.ts --outfile blueprint && mv out web && ./blueprint`
- **Verify**: `bun run build` exits 0 and writes `out/`
- **Config**: `PORT`, `WEB_DIR`, `DATA_DIR`
- **Secrets**: none
- **Limits**: one shared drawing for every visitor, with no sign-in.

## Development

```sh
git clone https://github.com/zyx1121/blueprint && cd blueprint
bun install
bun run lint && bun run format:check && bun run typecheck && bun run build
```

CI runs lint, Prettier, the typecheck and the build. A merge to main deploys through Carrel (`.github/workflows/carrel.yml`).

## License

[MIT](LICENSE)
