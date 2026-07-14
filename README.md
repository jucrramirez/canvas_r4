# Canvas Forge — Obsidian plugin

Render and edit interactive canvases (dashboards, tables, charts, diagrams,
metrics, todos, notes) in Obsidian. Canvases are portable `.kanvas` files:
either **JSON** (validated spec) or **TSX** (real React components). No AI
keys or network access — you generate/edit files yourself, the plugin
renders them.

Works on **desktop and mobile** (`isDesktopOnly: false`).

## Two formats, one file

- **JSON** — a validated `{ version, nodes, edges }` spec. Ideal when an AI
  generates the canvas for you.
- **TSX (curated)** — a React component using the built-in library
  (`Canvas`, `Grid`, `Card`, `Metric`, `Table`, `LineChart`, `AreaChart`,
  `PieChart`, `BarChart`, `Kanban`, `Timeline`, `Todo`, `Diagram`,
  `computeDAGLayout`, `Markdown`, `Callout`, `Badge`, `Progress`, `Button`,
  `Input`, and more). Unknown JSX tags surface a friendly error.
- **TSX (raw)** — any TSX; define your own components. The built-in
  library is still available, but there's no allowlist check.

The plugin sniffs the format automatically. Pin it with a header comment:

```tsx
// @kanvas tsx
export default function Dashboard() {
  return <Canvas title="Ops"><Grid cols={3}><Metric label="Users" value={2430} /></Grid></Canvas>;
}
```

## Install (manual)

1. Download the prebuilt zip or build the plugin. The plugin folder must contain
   `manifest.json`, `main.js`, and `styles.css`.
2. Copy the `canvas-forge` folder to `<vault>/.obsidian/plugins/canvas-forge/`.
3. Restart Obsidian, then enable **Canvas Forge** under Settings → Community plugins.

### Mobile install

Place the `canvas-forge` folder in your vault on the mobile device:

- **iPhone / iPad:** Use the Files app or iCloud Drive to put the plugin folder
  at `<vault>/.obsidian/plugins/canvas-forge/`. If you already sync from a Mac,
  install on the Mac first and iCloud will sync it over.
- **Android:** Place the folder at
  `Android/data/md.obsidian/files/.obsidian/plugins/canvas-forge/` inside your
  vault path. Restart Obsidian and enable the plugin.

## Usage

- Ribbon icon or command **Create new canvas** opens a template gallery
  (Dashboard, Project board, Flow diagram, Vault report, blanks). Pick one
  and edit live — no guessing the format.
- Toggle **Render / Split / Code** in the toolbar; the dropdown next to it
  chooses Auto / JSON / TSX / Raw TSX.
- Right-click a native `.canvas` file → **Open in Canvas Forge** to import it.

## Vault access (read-only)

TSX canvases receive a sandboxed `vault` global:

```ts
vault.listFiles("**/*.md")
vault.readMarkdown("Notes/Roadmap.md")
vault.readJson("Data/kpis.json")
vault.metadata("Meetings/2026-07-10.md")
```

No write, no delete, no network. Shared `.kanvas` files can read your notes
to build reports, but cannot damage the vault.

## Canvas JSON format

```json
{
  "version": 1,
  "title": "My Canvas",
  "nodes": [
    { "id": "m1", "type": "metric", "x": 40, "y": 40, "w": 220, "h": 130,
      "label": "Open Incidents", "value": 3, "delta": "+1", "trend": "up" }
  ],
  "edges": []
}
```

Node types: `table`, `chart`, `diagram`, `metric`, `markdown`, `todo`, `box`,
`text`, `link`, `group`. See `src/lib/canvas/schema.ts`.

## Develop

Schema, library, and TSX runtime are shared with the web studio in
`src/lib/canvas/`. Build the plugin bundle with:

```bash
node obsidian-plugin/esbuild.config.mjs
```
