# Canvas Forge — HowTo

How to install the plugin manually and how to author canvases that
actually render. Read this end-to-end the first time; after that use it
as a reference.

---

## 1. Manual install (desktop & mobile)

The plugin folder must contain exactly three files:

```
canvas-forge/
├── manifest.json
├── main.js
└── styles.css
```

### Desktop

1. Close Obsidian.
2. Copy the `canvas-forge/` folder into
   `<your-vault>/.obsidian/plugins/canvas-forge/`.
3. Start Obsidian → **Settings → Community plugins** → enable *Restricted
   mode: off* if needed → toggle **Canvas Forge** on.

### iPhone / iPad

1. On a Mac or PC, place the folder at
   `<vault>/.obsidian/plugins/canvas-forge/` and let iCloud/Obsidian Sync
   push it to the phone. Direct file drop via the Files app also works
   if you can see the `.obsidian` folder.
2. In mobile Obsidian → **Settings → Community plugins** → enable
   **Canvas Forge**.

### Android

1. Copy the folder to
   `Android/data/md.obsidian/files/<vault>/.obsidian/plugins/canvas-forge/`.
2. Restart Obsidian → enable **Canvas Forge**.

### Verify

- Ribbon shows the four-square Canvas Forge icon.
- Command palette lists **Create new canvas (pick template)**.
- Running that command opens a template gallery.

If nothing shows up, check that all three files are present and that the
plugin folder name is exactly `canvas-forge` (matches `manifest.json`'s
`id`).

---

## 2. File formats

Canvas Forge opens four extensions:

| Extension       | What it is                                          |
| --------------- | --------------------------------------------------- |
| `.tsx`          | Native — a React component (recommended)            |
| `.canvas.json`  | Native — validated JSON spec                        |
| `.kanvas`       | Legacy TSX (still opens read/write)                 |
| `.cursorcanvas` | Legacy (still opens)                                |

Format detection is automatic. To pin it, add a header comment to a
`.tsx` file:

```tsx
// @kanvas tsx
```

or force raw (no allowlist check):

```tsx
// @kanvas raw
```

---

## 3. Writing a renderable TSX canvas — the rules

The plugin evaluates your TSX in a sandbox. There is **no module
resolver, no bundler, no filesystem lookup**. Follow these rules or the
Debug panel will tell you what broke.

### 3.1 No `import` statements

Remove every `import` line. Built-ins are injected as globals — using an
import for them shadows the global and breaks resolution.

```tsx
// ❌ wrong
import { Canvas, Grid, Metric } from "canvas-forge";
import React, { useState } from "react";

// ✅ right
export default function Dashboard() {
  const [n, setN] = useState(0);
  return <Canvas title="Ops"><Metric label="Users" value={n} /></Canvas>;
}
```

### 3.2 Default-export a component

The canvas must `export default` a React component (function or arrow):

```tsx
export default function MyCanvas() { return <Canvas>…</Canvas>; }
```

### 3.3 Use only built-in components

Available out of the box (unknown JSX tags surface as errors in the
Debug panel):

- **Layout:** `Canvas`, `Section`, `Grid`, `Row`, `Col`, `Stack`,
  `Spacer`, `Divider`, `Card`
- **Text:** `Heading`, `Text`, `Markdown`, `Callout`, `Quote`, `Code`,
  `Badge`, `Tag`, `Link`
- **Data:** `Metric`, `Stat`, `Table`, `DataGrid`, `Progress`,
  `Sparkline`
- **Charts:** `LineChart`, `AreaChart`, `BarChart`, `PieChart`
- **Interactive:** `Button`, `Input`, `Todo`, `Kanban`, `Timeline`
- **Diagrams:** `Diagram`, `FlowDiagram`, `Graph`, `computeDAGLayout`

### 3.4 Available globals (no import needed)

- **React hooks:** `useState`, `useEffect`, `useMemo`, `useCallback`,
  `useRef`, `useReducer`
- **Theming:** `palette` (semantic color tokens),
  `CHART_COLORS` (categorical palette)
- **Vault (read-only):**
  ```ts
  vault.listFiles("**/*.md")
  vault.readMarkdown("Notes/Roadmap.md")
  vault.readJson("Data/kpis.json")
  vault.metadata("Meetings/2026-07-10.md")
  // → { mtime, size, tags }
  ```

### 3.5 No network, no writes

- `fetch`, `XMLHttpRequest`, `WebSocket` are not available.
- `vault` has no `write`, `create`, or `delete` — only read.
- Do all data prep with pure JS inside the component.

### 3.6 Reading vault data safely

Vault calls are async — always guard with `useState`/`useEffect`:

```tsx
export default function VaultReport() {
  const [files, setFiles] = useState<string[] | null>(null);
  useEffect(() => {
    let alive = true;
    vault.listFiles("**/*.md").then((f) => alive && setFiles(f));
    return () => { alive = false; };
  }, []);
  if (!files) return <Callout tone="muted">Loading…</Callout>;
  return (
    <Canvas title={`Vault (${files.length} notes)`}>
      <Table columns={["Path"]} rows={files.map((p) => [p])} />
    </Canvas>
  );
}
```

---

## 4. JSON canvases

For AI-generated or purely declarative dashboards, prefer
`.canvas.json`:

```json
{
  "version": 1,
  "title": "Ops",
  "nodes": [
    { "id": "m1", "type": "metric", "x": 40, "y": 40, "w": 220, "h": 130,
      "label": "Open Incidents", "value": 3, "delta": "+1", "trend": "up" }
  ],
  "edges": []
}
```

Node types: `table`, `chart`, `diagram`, `metric`, `markdown`, `todo`,
`box`, `text`, `link`, `group`. The full schema lives in
`src/lib/canvas/schema.ts` inside the source repo.

---

## 5. Customization

### 5.1 Theme colors (works today, no rebuild)

Every built-in reads CSS custom properties. Override them in your
Obsidian **snippets** (`<vault>/.obsidian/snippets/canvas-forge.css`)
and enable the snippet under **Settings → Appearance → CSS snippets**:

```css
.canvas-forge-root {
  --cc-bg:      #0f1115;
  --cc-surface: #171922;
  --cc-border:  #262a35;
  --cc-text:    #e6e8ee;
  --cc-muted:   #8a90a2;
  --cc-accent:  #7c9cff;
  --cc-accent2: #4ade80;
  --cc-warn:    #f59e0b;
  --cc-danger:  #ef4444;
}
```

Individual canvases can also override inline:

```tsx
<Canvas style={{ ["--cc-accent" as any]: "#ff5a5f" }} title="Brand">
  …
</Canvas>
```

### 5.2 Plugin settings

**Settings → Canvas Forge**:

- **Default view mode** — `Render`, `Split`, `Code`, or `Debug`.
- **Auto-open `.tsx` files** — turn off if you also edit React source
  inside Obsidian and don't want every `.tsx` to hijack the view.
- **Default template** — used by "Create canvas from default template"
  and for blank files.
- **New canvas folder** — vault-relative folder for new canvases (blank
  = vault root).

### 5.3 Custom components (raw TSX)

To bypass the built-in allowlist, add `// @kanvas raw` at the top of the
file. You can then declare local components:

```tsx
// @kanvas raw
function KPI({ label, v }: { label: string; v: number }) {
  return (
    <Card>
      <Text muted>{label}</Text>
      <Heading level={2}>{v.toLocaleString()}</Heading>
    </Card>
  );
}
export default function Dash() {
  return <Canvas title="Custom"><Grid cols={3}>
    <KPI label="MAU" v={12430} /><KPI label="DAU" v={2110} /><KPI label="NPS" v={62} />
  </Grid></Canvas>;
}
```

Raw mode still forbids `import`, network, and vault writes.

### 5.4 Rebuilding the plugin from source

If you want to change built-ins or ship your own fork:

```bash
git clone <this-repo>
cd <repo>
bun install
node obsidian-plugin/esbuild.config.mjs
```

Output: `obsidian-plugin/main.js`. Copy `manifest.json`, `main.js`, and
`styles.css` to your vault as in §1.

Edit built-ins in `src/lib/canvas/library.tsx`; edit the schema in
`src/lib/canvas/schema.ts`; edit templates in
`src/lib/canvas/templates.ts`. Rebuild after every change.

---

## 6. Troubleshooting

| Symptom                                    | Fix                                                                 |
| ------------------------------------------ | ------------------------------------------------------------------- |
| `TSX runtime not loaded`                   | Reload the note — the runtime preloads on mount.                    |
| `Can't find variable: X`                   | Remove the `import`; if `X` isn't a built-in, rename or stub it.    |
| Unknown JSX tag `<Foo/>`                   | Debug panel offers **Insert stub for `<Foo/>`** — click it.         |
| Nothing renders, no error                  | Check you `export default` a component, not a plain expression.     |
| Vault call throws `File not found`         | Paths are vault-relative and case-sensitive.                        |
| Mobile: extension not recognized on import | Use **Paste Source** in the web studio, or rename to `.tsx`.        |
| iOS copy-paste doesn't work                | Use the **Paste** button in the mobile action bar (bottom toolbar). |

Switch the toolbar to **Debug** mode to see the exact list of
unresolved identifiers, unknown JSX tags, and stray import lines the
compiler found.
