# Writing Plugins

Plugins extend CellForge with new features: themes, Python helpers,
custom output renderers, toolbar buttons, sidebar panels, keyboard
shortcuts, export formats, cell actions, and status bar items.

---

## Plugin structure

```
my-plugin/
├── plugin.json          ← manifest (required)
├── pylib/               ← Python modules (optional)
│   └── my_helper.py
└── frontend/            ← bundled JS module (optional)
    └── plugin.js
```

Zip the folder and upload via **Settings → Plugins → Upload plugin**.

## Manifest format

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "display_name": "My Plugin",
  "description": "What it does",
  "author": "Your Name",
  "contributes": {
    "themes": [],
    "widgets": [],
    "pylib": [],
    "toolbar_buttons": [],
    "sidebar_panels": [],
    "cell_actions": [],
    "keybindings": [],
    "export_formats": [],
    "status_bar_items": []
  }
}
```

`name` must be lowercase letters, digits, and dashes only (e.g. `my-plugin`).

All `contributes` fields are optional — include only what your plugin provides.

---

## Contribution types

### 1. Themes

See [Writing Themes](Writing-Themes.md) for full details.

```json
"themes": [{
  "id": "my-dark",
  "name": "My Dark",
  "vars": { "--color-bg": "#1a1a2e", "--color-accent": "#ff6600" }
}]
```

### 2. Python modules (`pylib`)

Files in `pylib/` are automatically added to the kernel's `PYTHONPATH`.
Users can `import my_helper` from notebook cells.

```json
"pylib": ["my_helper.py"]
```

```python
# pylib/my_helper.py
def greet(name):
    return f"Hello, {name}!"
```

```python
# In a notebook cell:
import my_helper
my_helper.greet("World")
```

### 3. Custom output renderers (`widgets`)

Register a handler for a custom MIME type to render rich outputs.

**Manifest:**
```json
"widgets": [{
  "tag_name": "my-chart",
  "module": "plugin.js",
  "stateful": false
}]
```

**Python (pylib/my_helper.py):**
```python
class MyChart:
    def __init__(self, data):
        self.data = data
    def _repr_mimebundle_(self, **kwargs):
        return {"application/vnd.my-plugin.chart": {"data": self.data}}
```

**JavaScript (frontend/plugin.js):**
```javascript
export default function register(ctx) {
  ctx.registerMimeRenderer("application/vnd.my-plugin.chart", (container, data) => {
    container.innerHTML = `<div>Chart: ${JSON.stringify(data)}</div>`;
  });
}
```

### 4. Toolbar buttons

Add buttons to the notebook toolbar.

```json
"toolbar_buttons": [{
  "id": "my-action",
  "label": "My Action",
  "command": "my-plugin.do-thing"
}]
```

The `command` must be registered in your JS module:

```javascript
export default function register(ctx) {
  ctx.registerCommand("my-plugin.do-thing", () => {
    alert("Button clicked!");
  });
}
```

### 5. Sidebar panels

Add a custom panel tab to the sidebar.

```json
"sidebar_panels": [{
  "id": "my-panel",
  "title": "My Panel",
  "module": "plugin.js"
}]
```

```javascript
export default function register(ctx) {
  ctx.registerPanelRenderer("my-panel", (container) => {
    container.innerHTML = `<div style="padding:12px">
      <h3>My Panel</h3>
      <p>Custom sidebar content here.</p>
    </div>`;
    // Return a cleanup function (optional):
    return () => { /* cleanup */ };
  });
}
```

### 6. Cell actions

Add buttons to individual cell toolbars (visible on hover).

```json
"cell_actions": [{
  "id": "explain",
  "label": "Explain",
  "command": "my-plugin.explain"
}]
```

```javascript
ctx.registerCommand("my-plugin.explain", (args) => {
  // args = { cellId: "abc123", source: "print('hello')" }
  alert(`Cell ${args.cellId} has ${args.source.split('\n').length} lines`);
});
```

### 7. Keyboard shortcuts

Bind a key combo to a command.

```json
"keybindings": [{
  "key": "ctrl+shift+e",
  "command": "my-plugin.explain",
  "command_mode_only": true
}]
```

Key format: modifiers (`ctrl`, `shift`, `alt`, `meta`) joined with `+`,
followed by the key name (lowercase). Examples: `ctrl+shift+d`,
`alt+p`, `ctrl+enter`.

`command_mode_only` (default `true`): only active when not typing in a
cell editor.

### 8. Export formats

Add custom export formats to the Export dialog.

```json
"export_formats": [{
  "id": "markdown",
  "label": "Markdown",
  "extension": "md",
  "command": "my-plugin.export-md"
}]
```

```javascript
ctx.registerCommand("my-plugin.export-md", (args) => {
  // args = { notebook: { cells: [...] }, filePath: "notebook.ipynb" }
  const cells = args.notebook.cells;
  let md = "";
  for (const cell of cells) {
    if (cell.cell_type === "markdown") md += cell.source + "\n\n";
    else md += "```python\n" + cell.source + "\n```\n\n";
  }
  // trigger download
  const blob = new Blob([md], { type: "text/markdown" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = args.filePath.replace(".ipynb", ".md");
  a.click();
  URL.revokeObjectURL(url);
});
```

### 9. Status bar items

Add text or clickable items to the bottom status bar.

```json
"status_bar_items": [{
  "id": "my-status",
  "label": "My Plugin active",
  "position": "right",
  "command": "my-plugin.show-info"
}]
```

`position`: `"left"` or `"right"` (default: `"right"`).
If `command` is set, the item is clickable.

---

## JavaScript module API

Your `frontend/plugin.js` must export a `register(ctx)` function
(default export or named `register`):

```javascript
export default function register(ctx) {
  // ctx provides:
  ctx.registerMimeRenderer(mimeType, renderFn);
  ctx.registerCommand(name, fn);
  ctx.registerPanelRenderer(panelId, renderFn);
}
```

### `ctx.registerMimeRenderer(mimeType, renderFn)`

- `mimeType`: string like `"application/vnd.my-plugin.chart"`
- `renderFn(container, data)`: receives an HTML element and the MIME payload.
  Can be async (e.g., lazy-load a library from CDN).

### `ctx.registerCommand(name, fn)`

- `name`: string like `"my-plugin.do-thing"`
- `fn(...args)`: called when a button, keybinding, or cell action triggers
  the command. Can be async.

### `ctx.registerPanelRenderer(panelId, renderFn)`

- `panelId`: must match the `id` in `sidebar_panels`
- `renderFn(container)`: mount content into the container div.
  Return a cleanup function to unmount (optional).

---

## Permissions

- **User plugins**: installed per-user in `~/.config/cellforge/users/<name>/plugins/`
- **System plugins**: admin-installed in `~/.config/cellforge/plugins/`, visible to all users
- **Admin toggle**: admins can disable user plugin installation entirely
  via Settings → Plugins → "Allow users to install plugins"

When a user plugin has the same `name` as a system plugin, the user
version wins for that user.

## Plugin pylib injection

Python files in `pylib/` are copied to a per-user kernel pylib directory
on every notebook open. They're prepended to `PYTHONPATH` so `import`
just works — no `sys.path` hacking needed.

## Updating plugins

When you upload a newer version of an installed plugin (e.g. 1.0.0 → 2.0.0),
CellForge replaces the existing plugin directory atomically:

1. The new ZIP is extracted to a staging directory
2. The manifest is validated (name must match the existing plugin)
3. The old plugin directory is removed
4. The staging directory is renamed into place

If extraction or validation fails, the old version stays intact — no
partial upgrades.

**Reload required:** After updating a plugin that has frontend
contributions, refresh the page to load the new JavaScript module.
Python modules (`pylib`) are re-synced on the next kernel launch.

## Plugin crash behavior

If a plugin's JavaScript module throws an error during `register()`:

- The error is logged to the browser console with `[plugins]` prefix
- The plugin's contributions are skipped (no toolbar buttons, no
  sidebar panels, etc. from that plugin)
- All other plugins and the rest of CellForge continue to work normally
- The plugin still appears in Settings → Plugins so it can be removed

A crashing plugin cannot break the notebook editor or other plugins.

## Tips

- **Start small**: a theme-only plugin is one JSON file. Add complexity
  incrementally.
- **Test the manifest**: upload → check Settings → does it show up?
  Fix `name` mismatches, missing fields, etc.
- **Console logs**: your JS module can use `console.log()` — check
  browser devtools for `[plugins]` messages.
- **One module, many contributions**: register all commands and renderers
  in a single `register()` call. CellForge loads one JS module per plugin.
- **MIME type convention**: use `application/vnd.your-name.type` to avoid
  collisions with other plugins.
