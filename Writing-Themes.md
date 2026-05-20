# Writing Themes

Themes are the simplest type of CellForge plugin — a single JSON file
that overrides CSS variables to change the editor's color scheme.

---

## Quick start

1. Create a folder with a `plugin.json` manifest
2. Define one or more themes in the `contributes.themes` array
3. Zip the folder and upload via **Settings → Plugins → Upload plugin**
4. Select your theme in **Settings → Appearance → Theme**

## Minimal example

```
my-theme/
└── plugin.json
```

```json
{
  "name": "my-theme",
  "version": "1.0.0",
  "display_name": "My Theme",
  "description": "A warm dark theme",
  "author": "Your Name",
  "contributes": {
    "themes": [
      {
        "id": "warm-dark",
        "name": "Warm Dark",
        "vars": {
          "--color-bg": "#1a1410",
          "--color-bg-secondary": "#1e1814",
          "--color-bg-hover": "#2e2620",
          "--color-bg-elevated": "#252018",
          "--color-bg-output": "#1e1814",
          "--color-border": "#4a3f30",
          "--color-text": "#e8e0d0",
          "--color-text-secondary": "#b8a890",
          "--color-text-muted": "#887860",
          "--color-accent": "#e0a050",
          "--color-accent-hover": "#d09040",
          "--color-accent-fg": "#ffffff",
          "--color-success": "#6abf69",
          "--color-warning": "#e0c050",
          "--color-error": "#e06050",
          "--color-cell-active": "#e0a050",
          "--color-cell-stale": "#e0c050",
          "--color-cell-running": "#c090e0"
        }
      }
    ]
  }
}
```

That's it — no JavaScript, no Python, just JSON.

## Available CSS variables

| Variable | Description |
|---|---|
| `--color-bg` | Main background |
| `--color-bg-secondary` | Secondary background (sidebars, panels) |
| `--color-bg-hover` | Hover state background |
| `--color-bg-elevated` | Elevated surfaces (cards, dialogs) |
| `--color-bg-output` | Cell output background |
| `--color-border` | Borders and dividers |
| `--color-border-subtle` | Hairlines for fine dividers (e.g. between cell sections) |
| `--color-text` | Primary text |
| `--color-text-secondary` | Secondary text |
| `--color-text-muted` | Muted / de-emphasized text |
| `--color-accent` | Accent color (buttons, links, active states) |
| `--color-accent-hover` | Accent hover state |
| `--color-accent-fg` | Text on accent-colored backgrounds |
| `--color-success` | Success indicators |
| `--color-warning` | Warning indicators |
| `--color-error` | Error indicators |
| `--color-info` | Info callouts, neutral status badges |
| `--color-cell-active` | Active cell border |
| `--color-cell-stale` | Stale cell indicator |
| `--color-cell-running` | Running cell indicator |

All variables are optional — any variable you omit keeps its value from
the built-in Crisp Dark theme.

## Multiple themes in one plugin

A single plugin can ship several themes:

```json
{
  "name": "solarized-pack",
  "version": "1.0.0",
  "display_name": "Solarized Pack",
  "description": "Solarized Dark and Light themes",
  "author": "Your Name",
  "contributes": {
    "themes": [
      {
        "id": "solarized-dark",
        "name": "Solarized Dark",
        "vars": {
          "--color-bg": "#002b36",
          "--color-text": "#839496",
          "--color-accent": "#b58900"
        }
      },
      {
        "id": "solarized-light",
        "name": "Solarized Light",
        "vars": {
          "--color-bg": "#fdf6e3",
          "--color-text": "#657b83",
          "--color-accent": "#b58900"
        }
      }
    ]
  }
}
```

Each theme appears as a separate entry in the theme picker.

## Built-in themes

CellForge ships two built-in themes:

- **Crisp Dark** — the default dark theme
- **Crisp Light** — a light variant

Selecting a built-in theme clears all CSS variable overrides so the
defaults take effect.

## Tips

- **Start from the built-in Crisp Light** variables if you want a light
  theme. Copy the values and adjust from there.
- **Test contrast**: make sure `--color-text` is readable against
  `--color-bg`, and `--color-accent-fg` is readable against
  `--color-accent`.
- **Combine with other contributions**: a theme plugin can also include
  Python helpers, toolbar buttons, etc. — see
  [Writing Plugins](Writing-Plugins) for the full plugin format.
