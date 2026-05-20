# Hub mode (`--hub`)

A flag that flips CellForge from "one person on a laptop" to "team
deployment" without standing up a separate JupyterHub.

```bash
./cellforge-server --hub --notebook-dir /srv/cellforge/notebooks
```

## What hub mode actually gates (since 1.4.0)

The Admin panel itself is **always** available to admins — basic user
CRUD (add / disable / delete / reset password) needs a UI even in
small deployments, otherwise admins would be reaching for `curl` to
manage accounts. Hub mode adds the advanced layer on top:

| Feature | Without `--hub` | With `--hub` |
|---|---|---|
| Admin button in nav | Visible to admins | Visible to admins |
| Members section (add / disable / delete / reset password) | ✅ | ✅ |
| Toggle admin role / promote | ✅ | ✅ |
| Groups CRUD | hidden | ✅ |
| Per-group resource limits (kernels / memory / storage) | hidden | ✅ |
| Running kernels monitor + force-stop | hidden | ✅ |
| `/admin/groups/*` and `/admin/kernels/*` API | 403 | available |
| Plugin scope: user vs system | `multi_user = users_count > 1` | `multi_user = true` |
| `is_active` enforcement on WS connect | ✅ (since 1.4.0) | ✅ |

`--hub` is the right flag for production multi-user deployments where
you want quotas and live kernel monitoring. For a 2-person workspace
where you trust each other, run without it — admin can still create
the second account and reset their password if they forget.

## What turns on

| Feature | Off (default) | With `--hub` |
|---|---|---|
| Admin button in nav | Hidden | Visible to admins |
| `/admin/*` API | Returns 403 | Available to admin users |
| User groups | One implicit "default" | Multiple, with per-user limits |
| Per-user kernel quota | Unlimited | Enforced via group limits |
| Per-user memory quota | Unlimited | Enforced (kernels killed at cap) |
| Per-user storage quota | Unlimited | Enforced at file write time |
| Plugin scope (system vs user) | Distinct | Distinct, admin controls system scope |

The non-hub variant of the same multi-user-ish scenario (two friends
sharing a CellForge instance, no resource enforcement) just works
without `--hub` — bootstrap an admin, register a second user from the
Admin panel, done. Use `--hub` once you want **quotas** or **groups**.

## Groups

A group is a named bundle of limits. Every user belongs to exactly one
group. Defaults shipping with the bootstrap admin:

| Group | `max_kernels_per_user` | `max_memory_mb_per_user` | `max_storage_mb_per_user` |
|---|---|---|---|
| `default` | 4 | 4096 | 5120 |

Create more from `Admin → Groups → New`. Suggested templates:

| Use case | kernels | memory MB | storage MB |
|---|---|---|---|
| Read-only viewers | 1 | 1024 | 512 |
| Students | 2 | 2048 | 2048 |
| Researchers | 8 | 16384 | 51200 |
| GPU users (AI image) | 2 | 24576 | 102400 |

`0` for any limit means unlimited (use sparingly).

## Resource enforcement

- **Kernel count** — checked at kernel spawn. Exceeding returns 429
  with `{"error":"kernel quota exceeded"}`; the kernel is not started.
- **Memory** — sampled every 15 s. A kernel that pushes the user past
  their group cap is killed; user sees the cell flip to `error` with
  `MemoryError: kernel exceeded the group memory budget`.
- **Storage** — checked at notebook save and file upload. Exceeding
  returns 413 Payload Too Large.

Quota usage is visible in the **Admin → Members** table (per-user
columns: `kernels`, `mem`, `storage`).

## Bootstrap and first admin

1. Start the server: `./cellforge-server --hub`
2. Open `http://localhost:8888` — registration form appears
   (no users yet → bootstrap mode).
3. The first registered user is the **super-admin** — only this account
   can demote other admins or delete admin accounts. Their group is
   `default` and limits are unlimited (`0`).
4. Subsequent users register through `Admin → Members → Add user`. They
   inherit the default group unless you assign another at create-time.

The super-admin distinction is permanent — promoting another user to
admin gives them most powers, but only the super-admin can demote them
or remove them. There's intentionally no "remove the super-admin"
button anywhere; if you really need to do it, edit `users.db` directly
or restore from backup with a different account at `id = 1`.

## What hub mode does NOT do

- Doesn't authenticate against external IdP (no SSO yet — local accounts
  only).
- Doesn't ship analytics or usage logging beyond the `activity_events`
  table (which Admin → Activity reads). For external observability, scrape
  the SQLite directly or wire `tracing-subscriber` to a remote backend.
- Doesn't enforce CPU limits per user (only kernel-count and memory).
  Use Docker `--cpus` if you need that.

## Useful pages

- [Deployment-Security](Deployment-Security) — compose snippets for
  multi-user behind TLS.
- [Configuration-Reference](Configuration-Reference) — every flag and
  env var.
