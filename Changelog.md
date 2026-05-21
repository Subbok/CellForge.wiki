# Changelog

Release notes back to v1.2.5. Older releases live in the
[Releases page](https://github.com/Subbok/CellForge/releases) only —
this changelog captures the things worth flagging for upgraders.

For per-commit detail: `git log --oneline v1.X.Y..v1.X.Z` in the main
repo.

## v1.4.6 — admin panel: empty Members list in non-hub mode

Regression from 1.4.0's admin-router split. `AdminPanel.refresh()`
batched stats + users with hub-only groups + kernels in one
`Promise.all`; when the hub-only calls 403'd (because the server
wasn't started with `--hub`), the whole batch rejected and the
Members table never populated even though `/admin/users` itself
returned 200 fine. Net effect: non-hub admins saw "GET /admin/groups:
403" banner and an empty users list — couldn't see or manage anyone.

Fix: gate the hub-only fetches on `hubMode` (the store value was
already imported in the component since 1.4.0, just not used by
`refresh()`). Hub admins are unaffected.

Drop-in from 1.4.5. No DB / env / template changes.

## v1.4.5 — frontend wires up restart + dev-mode Monaco drag crash fix

After 1.4.4 the backend was tearing kernels down correctly, but the
UI still drove restart through bare `ws.reconnect()` — which never
told the new backend handler to run. Two changes here close the loop,
plus an unrelated dev-mode crash that drag-and-drop kept hitting.

### Restart actually restarts (from the UI)

- `App.tsx` / `TopBar.tsx`: the restart command now
  `ws.send('restart_kernel')` first (hits the 1.4.4 handler), waits
  250 ms so the message lands before we drop the socket, then
  `ws.reconnect()`.
- `clearQueue(abortRunning)` (executionQueue.ts) gained an
  `abortRunning` flag. The restart path passes `true`, which flips
  the in-flight cell back to `idle`, clears the kernel store's
  `executingCell`, and resets the queue's internal `running` flag.
  Without this the UI stayed stuck on "Running…" forever — the killed
  kernel never sends `execute_reply`, so nothing flips the cell back.

### Monaco drag-and-drop crash (dev-only)

Dragging a code cell would throw `InstantiationService has been
disposed` and trip the error boundary. Root cause: React 19's
`<StrictMode>` double-invokes passive effects in dev to test
idempotency, and `@monaco-editor/react` v4.7.0's internal ref-based
hook (`He`) doesn't handle that — the simulated cleanup disposes the
editor, then the simulated re-mount fires the path-change effect
which calls `editor.setModel(...)` on the now-disposed instance.

Fix: removed the `<StrictMode>` wrapper in `main.tsx`. Production
builds never double-invoke, so this only affects dev. Belt-and-braces:
added `key="cell"` to `CellContainer` in `Notebook.tsx` (so React
doesn't reconcile the drop-indicator + cell siblings positionally
when the indicator appears mid-drag) and a stable
`path={cf://cell/${cell.id}}` in `CodeCell.tsx` so each editor has
its own URI even if a stray `setModel` still fires.

No DB / env / template changes. Drop-in from 1.4.4.

## v1.4.4 — server: RESTART_KERNEL tears the kernel down fully

`RESTART_KERNEL` was a one-liner: `km.restart()` (stop + start). The
problem was every session-level mapping kept pointing at the OLD
kernel id. The frontend's ws stayed bound to a kernel that no longer
existed, the shared-notebook map kept claiming the dying kernel was
authoritative for that language, and the dashboard's kernels list
never caught up. Net effect: "restart didn't actually do anything"
from the user's perspective — the running cell would happily finish
on the old kernel before anything else changed.

The handler now runs the full teardown:

1. Aborts all forwarding tasks (stale iopub from the dying kernel
   never reaches the client).
2. Drops `sess.kernels[lang]` and `sess.kernel_states[lang]`.
3. Drops the `notebook_kernels[nb_key][lang]` shared mapping so the
   next subscriber lazy-spawns instead of reusing the dying id.
4. Stops the kernel via control-channel shutdown (the wire path
   added in 1.4.3 — important because the kernel might be mid-execute
   and the shell socket is busy).
5. Removes the kernel-session DB row.
6. Sends `kernel_status: idle` to the client so the UI flips cleanly
   while the next execute lazy-spawns the replacement.

Backend-only change. The frontend wire-up that actually triggers
this handler arrives in 1.4.5.

No DB / env / migration / template changes. Drop-in from 1.4.3.

## v1.4.3 — interrupt and restart actually interrupt and restart

The Interrupt button and Restart Kernel button were both essentially
no-ops for the case people care about most: a cell stuck in a long
compute. Restart waited for the running cell to finish on its own,
interrupt didn't kill it at all. Two related root causes, one fix.

### Wire-level: use the control channel

ipykernel exposes a separate ZMQ DEALER socket for `interrupt_request`
and `shutdown_request` precisely so they can fire mid-execute. Sending
those messages on shell instead — which is what `KernelClient` was
doing — queues them behind whatever the kernel is currently running.
You get to wait for the cell to finish before the kernel notices you
asked it to stop.

- `client.rs`: the control DEALER was being connected at startup and
  then immediately dropped (architectural bug — the socket went out
  of scope the moment `connect()` returned). Now there's a dedicated
  control task running alongside the shell task, with its own
  `mpsc::Sender<WireCmd>` on the `KernelClient` struct.
- New methods: `send_control()`, `interrupt()` (sends
  `interrupt_request` on control), `shutdown(restart)` (sends
  `shutdown_request` on control). Shape mirrors `send_shell()`.
- `manager.rs`: `stop()` now calls `client.shutdown(false)` instead of
  the shell-side `shutdown_request`. `interrupt()` calls
  `client.interrupt()` first, then keeps the SIGINT-to-process
  fallback as a safety net (cheap to send both, harmless duplicate).

### Why SIGINT alone wasn't enough

Even before adding the wire path, `interrupt` was sending SIGINT to
the `bwrap` sandbox wrapper's PID — not the ipykernel python process
inside it. `bwrap` doesn't forward signals to its child, so the
interrupt just bounced. The wire path bypasses the sandbox entirely
(it's a TCP/IPC message, not a UNIX signal) and reaches ipykernel's
main loop directly.

Observable effect: pressing Interrupt on a `time.sleep(60)` cell now
returns within ~100 ms with KeyboardInterrupt instead of running for
the full minute. Restart on a long cell terminates the kernel
immediately instead of waiting for the cell to finish.

No DB / env / migration / template changes. Drop-in from 1.4.2.

## v1.4.2 — PDF code cell rendered as one card + exec time actually reaches PDF

Two follow-ups to 1.4.1.

### Code cell rendered as one card

The PDF language/exec-time header from 1.4.1 landed as a separate box
floating above the code block instead of glued to it — visual seam,
not what 1.4.1 was supposed to deliver.

- Template's raw-block show rule now has `radius: (bottom: 4pt)` +
  `above: 0pt` (square top, zero spacing above).
- convert.rs header above the raw block now has `radius: (top: 4pt)`
  + `below: 0pt` (square bottom, zero spacing below).

Together the two halves meet on a flat edge and render as one
continuous card per code cell. Both `blank` and `lab-report` templates
updated; `ensure_default_template` re-writes them on every export, so
existing users pick up the new template on next PDF export with no
manual step.

### Exec time actually reaches the PDF backend

1.4.1 added the header strip but every PDF still showed bare
`python` with no time. Root cause: the PDF/plugin export paths in
`ExportModal` were sending `c.metadata` raw, never injecting the
in-memory `execTimeMs` into `metadata.cellforge.exec_time_ms` before
shipping the notebook off to the backend. HTML export worked because
it clones the live DOM (already showing the chip from the store).

Extracted a `cellToIpynb(c)` helper into `frontend/src/lib/serialize.ts`
that does the metadata merge in one place. Save path (`TopBar.save`),
PDF export, and plugin export formats now all go through the helper.
The wire shape is identical to before for vanilla ipynb consumers;
the only addition is the CellForge metadata namespace that's been
round-tripping through the save path since 1.4.0.

Caveat unchanged: if the chip still shows just the language, the cell
hasn't been re-executed on a 1.4.x server. Run the cell + save once
and the time lands in the metadata.

## v1.4.1 — export polish (HTML + PDF)

Five fixes against HTML and PDF exports that had gone unnoticed because
exports got eyeballed less often than the live UI.

### HTML

- "pythonDone" was rendering jammed together in the cell header — the
  exported HTML didn't carry Tailwind's `flex` / `gap-*` utility classes
  so the language badge and status pill collapsed back to inline text
  with no separator. Mini-Tailwind utility set (flex, gap, items-center,
  truncate, etc.) now ships inline in the export's `<style>` block.
- Wide outputs (long stdout lines, fat tables) were getting clipped by
  inherited `overflow:hidden` from cell containers. Strip the inline
  declaration during export so the box renders as `overflow: visible`.
- Execution-time chip ("Done · 42 ms") now appears in the export header
  too, because the underlying `execTimeMs` now persists through
  save→reload (the 1.4.0 metadata round-trip fix).

### PDF

- Code blocks now show the notebook's language in the fenced-block
  header instead of always saying `python` — the value comes from
  `notebook.metadata.language_info.name` with a fallback to
  `kernelspec.language`. An R or Julia notebook renders with the right
  syntax-highlighted language badge.
- Per-cell header strip above each code block now shows `language ·
  42 ms` when the cell's `metadata.cellforge.exec_time_ms` is set —
  same source the live UI uses, persisted by the 1.4.0 metadata fix.
- `image/png` and `image/svg+xml` outputs (matplotlib figures, generated
  diagrams) now wrap in a `#block(width: 100%)` so they stretch to the
  full content width instead of rendering at their natural pixel-DPI
  size. Confusion matrices and similar plots used to come out at ~50%
  page width.

No DB changes, no env vars, no migration. Drop-in upgrade from 1.4.0.

## v1.4.0 — hub mode actually means something, forced password change, proxy shortcut

The `--hub` flag previously did almost nothing — the Admin panel, groups,
and resource limits were all available to any admin, with or without
the flag. This release wires it up properly so deployments can pick
between "small workspace, admin still needs basic user CRUD" and
"production-with-quotas". Plus two security UX items operators kept
asking for.

### `--hub` does something now

- Admin panel stays visible to admins in any mode (you still need a way
  to add a coworker and reset their password without a JupyterHub).
- **Hub-only sections** (hidden without `--hub`, 403 on the API):
  groups CRUD, per-group resource limits, running-kernels monitor with
  force-stop, idle-kernel reaper trigger.
- `/admin/groups/*` and `/admin/kernels/*` gated by new `require_hub`
  middleware on the backend; `/api/config` exposes `hub_mode` so the
  frontend matches.
- WS `is_active` check on connect no longer hub-gated — an
  admin-disabled account is now blocked from launching kernels in any
  deployment mode (was a bug; only enforced with `--hub` before).

See [Hub-Mode](Hub-Mode) for the full matrix.

### Force password change on first login

- New `must_change_password` column in the `users` table (migration
  10, additive). Set to `1` when an admin creates an account or
  resets someone else's password; cleared the moment the user changes
  their own.
- `/auth/me` and `/auth/login` return the flag.
- Frontend opens a non-dismissable modal post-login whenever the flag is
  set — user can't reach any other UI until they pick a real password.

### `CELLFORGE_BEHIND_PROXY` shortcut

Every reverse-proxy deployment was setting `CELLFORGE_COOKIE_SECURE=1`
and `CELLFORGE_TRUST_XFF=1` together. The new umbrella var sets both at
once; individual vars still win when explicit. Plus the server image
ships `CELLFORGE_KERNEL_SANDBOX=required` as the default — fail-loud at
startup instead of silently running every kernel as root when the
container doesn't have `--privileged`.

Compose for a public-facing deployment goes from:

```yaml
environment:
  CELLFORGE_COOKIE_SECURE: "1"
  CELLFORGE_TRUST_XFF: "1"
  CELLFORGE_ALLOWED_ORIGINS: "https://cf.yourdomain.com"
  CELLFORGE_KERNEL_SANDBOX: required
```

to:

```yaml
environment:
  CELLFORGE_BEHIND_PROXY: "1"
  CELLFORGE_ALLOWED_ORIGINS: "https://cf.yourdomain.com"
```

### Fix — execution-time counter survives save→reload

`execTimeMs` is now persisted into `cell.metadata.cellforge.exec_time_ms`
on save and read back on load. Previously it lived only in memory, so
the "Done · 42ms" chip would disappear the moment you reopened a
notebook. The metadata key is a no-op for any other Jupyter-compatible
tool that doesn't recognise the namespace.

### Migration notes

- DB schema bumps `user_version` 9 → 10. Lazy migration on first boot;
  existing accounts get `must_change_password = 0` so nobody is locked
  out unexpectedly.
- `cellforge-server[-ai]:1.4` Docker tag now defaults to
  `CELLFORGE_KERNEL_SANDBOX=required`. If you were running with
  `--privileged` already (recommended for multi-user), no change. If
  you were on a non-privileged container, the server now exits at
  startup — opt out with `CELLFORGE_KERNEL_SANDBOX=off`.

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
