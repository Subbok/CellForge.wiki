# Changelog

Release notes back to v1.2.5. Older releases live in the
[Releases page](https://github.com/Subbok/CellForge/releases) only —
this changelog captures the things worth flagging for upgraders.

For per-commit detail: `git log --oneline v1.X.Y..v1.X.Z` in the main
repo.

## v1.3.1 — responsive UI

Mobile and split-screen layouts. Until now the UI assumed a desktop-sized
viewport — header crammed on phones, sidebars overlapped on narrow
screens, modals overflowed.

- Mobile-first layout pass across 8 screens + modals + nav.
- New `useMediaQuery` hook for one-line responsive logic.
- Drawer-style sidebar with backdrop on widths < 768 px (replaces the
  forced-open sidebar that ate half the viewport).
- Modals clamped to `min(600 px, calc(100vw - 2 rem))` instead of fixed
  width.
- Files / Members tables collapse to card layout on narrow viewports
  instead of horizontal-scrolling 6–8 columns.
- TopBar collapses 12 inline items into a hamburger on `<md`.
- Removed `zoom: 1.15` from 5 layout containers (was eating 13% of
  mobile viewport).

No API or DB changes. Pure frontend; nothing to migrate.

## v1.3.0 — security hardening, atomicity, doc cleanup

The big one. Backend auth posture overhaul, write-path atomicity, plus
a sweep through the docs that had drifted from reality. After this
release the binary went 80 MB → 60 MB on `strip`/`lto`.

### Security

- **`require_auth` middleware** on every private route. Previously the
  comment `// everything below needs auth (enforced by frontend for now)`
  let `/api/notebooks`, `/admin/*`, `/files/history`, `/export/pdf`,
  `/ai/chat` and others answer 200 to anonymous callers. Now they 401
  before the handler runs.
- **`/auth/me` returns 200 with `{ok:false}` on no-cookie** instead of
  401. The endpoint is informational; the 401 was just polluting browser
  consoles on the login screen.
- **JWT secret install is atomic.** Short or unreadable secret files now
  panic at startup with a clear message instead of silently regenerating
  (which used to invalidate every live session). Two concurrent server
  starts won't race-overwrite each other's secret.
- **`delete_user`** returns `Result<bool>` so the auth route can tell
  "removed" from "no-op"; admin-deletion of admin users now returns
  409 Conflict instead of a silent 204.
- **HMAC frame check** in `cellforge-kernel/src/client.rs` now uses
  `Mac::verify_slice` on hex-decoded bytes (constant-time) instead of
  comparing hex strings.
- **Login rate limit** documentation correction: it is 5 failures per
  `(username, client_ip)` per 15 minutes, was always — Configuration
  Reference now reflects this accurately.

### Atomicity / correctness

- **Atomic notebook writes.** `write_notebook` now stages a sibling
  temp file and renames it onto the target. A crash mid-write can never
  leave a half-written `.ipynb` behind.
- **WS `ref_count` race fix.** The disconnect path now holds
  `state.kernels` across decrement → decision → stop. Previously a
  fresh subscribe between `fetch_sub` and `km.stop()` would have its
  kernel killed under it.
- **`now_ish()`** in the Jupyter wire returns `chrono::Utc::now()` with
  millisecond precision instead of a hardcoded `2025-01-01T00:00:00.000Z`.
- **Cell history truncation.** `compute_cell_changes` caps per-cell
  source preview at 4 KiB — large notebooks were ballooning
  `file_history.changed_cells` rows to tens of MiB per save.
- **Empty cell unblocks Run All.** The WS handler now sends a synthetic
  `execute_reply` for empty-source cells; before, the cell stayed
  pinned on "Running…" and the queue stalled.

### Frontend

- **`pickColor` validates** hex/rgb/hsl/named/`var(--token)`. Unknown
  strings fall back to the palette — closes the path where a notebook
  cell's color could break out of `fill="…"` into an attribute
  injection.
- **`formatCode` uses a per-request `crypto.randomUUID()` nonce** for
  its marker. A compromised kernel can no longer hand back arbitrary
  text and have it written into a user's cell.
- **Stable cell-output keys** (`${execution_count}-${type}-${i}`)
  replace `key={i}`. Rerunning a cell now actually swaps the iframe
  instead of reusing stale `srcDoc`.
- **Monaco editor key** drops the `index` suffix — reorders no longer
  rebuild the model, undo history survives, focus survives.
- **TopBar selectors** instead of full-store destructure — the toolbar
  no longer re-renders on every keystroke.
- **Plugin loader gated on `user`** so `/api/plugins{,/config}` don't
  fire on the login screen.

### Dev / build

- **Release profile** now `strip = "symbols"` + `lto = "thin"` +
  `codegen-units = 1`. Drops `cellforge-server` from ~80 MB → ~60 MB.
- **Dependabot bumps** applied:
  - Rust: `sysinfo 0.38 → 0.39`, `zeromq 0.5 → 0.6`.
  - Frontend: 18 npm packages including ESLint 9 → 10, `@types/node`
    24 → 25, TypeScript 6.0.2 → 6.0.3, plus minor bumps on React,
    Vite, Playwright, Tailwind, lucide-react.
- **react-hooks v7.1.1** added `set-state-in-effect` and `purity` rules
  that flagged 9 pre-existing anti-patterns. All fixed (derived values,
  inline loaders so `setState` lives behind `await`, `useId()`).
- **LoginPage a11y fix** — `useId` binds `<label htmlFor>` to `<input
  id>` for username/password/display-name. Screen readers and
  `getByRole('textbox', { name: '…' })` now resolve.

## v1.2.5 — Data Viewer

Tabular file preview straight from the Files browser. CSV / TSV / JSONL
/ JSON-array / Parquet open in a typed table with sort, filter, hide,
and on-demand per-column stats. See [Data-Viewer](Data-Viewer) for the
full reference.

New crate: `cellforge-data` (~1000 LOC, all in-tree, no extra deps
besides `parquet` for the Parquet path).

Also lands in this release: user avatars + Gravatar fallback chain,
HTML output iframe scrollbar theming for null-origin srcdocs, png 0.18
compatibility for the desktop app's window icon.

## Upgrading

CellForge stores its state in `~/.config/cellforge/` (Linux),
`~/Library/Application Support/cellforge/` (macOS), `%APPDATA%\cellforge\`
(Windows). No migration scripts — the auth DB schema is forward-only
and the server runs `PRAGMA journal_mode=WAL` + lazy migrations on
boot.

For Docker, bump the tag in your compose file from `:1.2` to `:1.3` and
restart. Persistent volumes keep auth + plugin state intact across the
bump.
