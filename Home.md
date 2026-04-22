# CellForge Wiki

Welcome to the CellForge documentation.

<img width="952" height="652" alt="wiki" src="https://github.com/user-attachments/assets/bd663515-6d15-4421-b921-7d2e2e214e21" />

## Getting started

- **[Getting Started](Getting-Started)** — download, install, first notebook in 5 minutes
- **[README](https://github.com/Subbok/CellForge/blob/main/README.md)** — install, architecture, highlights

## Built-in features

- **[Built-in Library](Built-in-Library)** — `import cellforge as cf` — charts, diagrams, widgets, progress bars, callouts, stat tiles. Full API reference.

## Extensibility

- **[Writing Themes](Writing-Themes)** — create color themes (CSS variable overrides). Simplest plugin type — just a JSON file.
- **[Writing Plugins](Writing-Plugins)** — full plugin development: Python helpers, custom renderers, toolbar buttons, sidebar panels, keybindings, export formats, status bar items.
- **[Writing Typst Templates](Writing-Typst-Templates)** — custom PDF export templates with variables and assets.

## For operators

- **[Deployment-Security](Deployment-Security)** — threat model, security
  layers, per-scenario recommendations. Start here if you're about to
  expose CellForge to more than yourself.
- **[Docker-Reference](Docker-Reference)** — image variants, Docker flags,
  `compose.yml` examples, why `--privileged` sometimes shows up.
- **[Configuration-Reference](Configuration-Reference)** — every CLI flag
  and env var in one place.

## For developers

The repo's `README.md` covers local dev (`scripts/dev.sh`), the crate
layout, and the frontend stack. The [CellForge GitHub repo](https://github.com/Subbok/CellForge)
is the canonical source — this wiki is operator-facing.
