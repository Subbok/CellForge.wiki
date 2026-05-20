# CellForge Wiki

Documentation for [CellForge](https://github.com/Subbok/CellForge) —
the notebook IDE that ships as a single binary. The
[README](https://github.com/Subbok/CellForge/blob/main/README.md) covers
what CellForge is and the install one-liner; this wiki goes deeper.

<img width="952" height="652" alt="CellForge in action" src="https://github.com/user-attachments/assets/bd663515-6d15-4421-b921-7d2e2e214e21" />

## Start here

- [Getting Started](Getting-Started) — download, install, first
  notebook in five minutes.
- [Built-in Library](Built-in-Library) — `import cellforge as cf` —
  bar, line, pie, hbar, stat, callout, progress, sliders, dropdowns.
  No `pip install`.
- [Reactive Cells](Reactive-Cells) — edit a variable, downstream cells
  re-run by themselves. What's tracked, when to turn it off.
- [Data Viewer](Data-Viewer) — open CSV / JSONL / JSON / Parquet
  files straight from the Files browser. Sort, filter, per-column
  stats.

## Operate

- [Configuration Reference](Configuration-Reference) — every CLI flag
  and env var in one place.
- [Docker Reference](Docker-Reference) — image variants, required
  flags, the sandbox-vs-`--privileged` story.
- [Deployment Security](Deployment-Security) — threat model, per-scenario
  compose snippets. Read before exposing CellForge to more than yourself.
- [Hub Mode](Hub-Mode) — `--hub` flag, admin panel, per-group resource
  limits. Multi-user without JupyterHub.

## Extend

- [Writing Plugins](Writing-Plugins) — Python helpers, custom MIME
  renderers, toolbar buttons, sidebar panels, keybindings, export
  formats, status bar items.
- [Writing Themes](Writing-Themes) — color themes as CSS-variable
  overrides. Simplest plugin type — just a JSON file.
- [Writing Typst Templates](Writing-Typst-Templates) — custom PDF
  export templates with variables and asset references.

## Help

- [Troubleshooting](Troubleshooting) — common issues and what to do
  about them. `Ctrl-F` is your friend.
- [Changelog](Changelog) — release notes back to v1.2.5. Per-commit
  detail in `git log`.

## Develop

The repo's [README](https://github.com/Subbok/CellForge/blob/main/README.md)
covers local dev (`scripts/dev.sh`), the 10-crate layout, and the
frontend stack. The [GitHub repo](https://github.com/Subbok/CellForge)
is the canonical source — this wiki is operator and user facing.
