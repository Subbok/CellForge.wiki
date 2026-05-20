# Deployment Security

What CellForge defends against, what the threat model assumes, and how to
pick configuration for your scenario.

## Threat model

Three attacker classes matter in practice:

1. **Anonymous internet** — can hit any HTTP endpoint exposed by the server.
   Defended by: auth-gating on every endpoint except `/auth/*` and `/health`,
   rate limiting on `/auth/login`, CSRF origin check on state-changing routes.
2. **Authenticated non-admin user** (multi-user deployment) — has a valid JWT.
   Defended by: admin-only gates on `/admin/*` and `/plugins/*` system-scope,
   per-user workspace isolation in the filesystem, per-kernel sandbox
   so one user's notebook code can't read another user's files.
3. **Authenticated admin user** — has full access to the app's data.
   Not defended against — admin is trusted with the server binary's privilege.
   The assumption is: admins are known operators, not random users.

What CellForge does **not** defend against (by design):
- A compromised admin account.
- A vulnerability in the Rust server or in axum/tokio dependencies giving
  RCE to the server process. The per-kernel sandbox isolates kernels from
  each other but doesn't protect the server itself.
- Filesystem attacks from users who already have SSH or equivalent access
  to the host running the container.

## Security layers

From outside in:

1. **Docker container security** (if deployed on Docker) — seccomp, AppArmor,
   capabilities, device cgroup. Default flags keep the container boxed; these
   are **disabled** by `--privileged`. See [Docker-Reference](Docker-Reference).
2. **Network** — `--host 127.0.0.1` default. Reverse proxy (Cloudflare Tunnel,
   nginx, Traefik) for TLS termination in production.
3. **CSRF origin check** — POST/PUT/DELETE/PATCH requests must be
   same-origin with the server OR have an `Origin` header in
   `CELLFORGE_ALLOWED_ORIGINS`. GETs are not gated (but `SameSite=Strict`
   cookies handle cross-site-read cases).
4. **Auth middleware** — every authenticated route checks the JWT's
   embedded `token_version` against the DB value; bumped on password
   change / deactivation. Also checks `is_disabled` on every request.
5. **Login rate limit** — 5 failures per (username, client_ip) per 15
   minutes before 429. Requires `CELLFORGE_TRUST_XFF=1` behind a proxy
   to key on real client IP.
6. **Per-kernel sandbox** — bubblewrap wraps every kernel
   process. Filesystem is read-only except the user's workspace;
   `jwt_secret`, `users.db`, other users' data are tmpfs-shadowed.
7. **Frontend XSS isolation** — cell `text/html` output renders in a
   `sandbox="allow-scripts"` iframe with null origin. Scripts can run
   but can't `fetch('/api/...')` against the CellForge origin.

## Per-scenario recommendations

### Local dev (yourself only, `scripts/dev.sh`)

Defaults are fine. The `Origin`/`Host` auto-match covers the vite-on-3000 →
backend-on-8888 proxy case.

### Single-user Docker on your laptop

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server:1.3
    ports: ["8888:8888"]
    volumes:
      - ./notebooks:/data
      - ./cellforge-config:/root/.config/cellforge  # persists auth + plugins
    # Not privileged — you're the only user, kernel sandbox is noise.
    # CELLFORGE_KERNEL_SANDBOX=off silences the "bwrap probe failed"
    # warning if you don't want it in your logs.
    environment:
      CELLFORGE_KERNEL_SANDBOX: "off"
```

### Multi-user, public-facing behind TLS (e.g. Cloudflare Tunnel)

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server-ai:1.3  # or :server for CPU-only
    ports: ["8888:8888"]
    volumes:
      - ./notebooks:/data
      - ./cellforge-config:/root/.config/cellforge
    # Required for the kernel sandbox to actually run. See Docker-Reference
    # for why less-broad alternatives (cap_add/security_opt) are more fragile.
    privileged: true
    environment:
      # `BEHIND_PROXY` is shorthand for COOKIE_SECURE=1 + TRUST_XFF=1 —
      # the two settings every reverse-proxy deployment wants together.
      CELLFORGE_BEHIND_PROXY: "1"
      CELLFORGE_ALLOWED_ORIGINS: "https://cf.yourdomain.com"
      # CELLFORGE_KERNEL_SANDBOX is `required` by default in the image
      # since 1.4.0 — included here only for visibility.
```

### Multi-user, not publicly exposed (LAN, VPN)

Same as above minus the TLS-related envs:

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server:1.3
    ports: ["8888:8888"]
    volumes: [./notebooks:/data, ./cellforge-config:/root/.config/cellforge]
    privileged: true
    # CELLFORGE_KERNEL_SANDBOX=required is now the image default — no env
    # block needed for the LAN case unless you want to opt out of the sandbox.
```

## Kernel sandbox

### What it does

Every kernel process spawns under `bwrap` (bubblewrap) with:

- `--unshare-user` (Full mode) or just PID/IPC/UTS (FilesystemOnly mode) — new namespaces
- `--uid 1000 --gid 1000` (Full mode only) — drops to unprivileged uid
- `--ro-bind / /` — read-only root filesystem
- `--tmpfs /root/.config/cellforge` — shadows the server's config dir so
  kernels can't read `jwt_secret`, `users.db`, `settings.json`, or other
  users' workspaces
- `--ro-bind <user_pylib> ...` — user's own plugin pylibs are re-exposed
  read-only
- `--bind <workspace> ...` — only the user's own notebook dir is writable
- `--die-with-parent`, `--new-session` — cleanup on server death

### Three runtime modes

The launcher probes bubblewrap at first use and picks:

- **Full** — user namespace + uid drop. Strongest isolation. Works on
  bare metal, VMs, and Docker with `--privileged`.
- **FilesystemOnly** — PID/IPC/UTS + filesystem overlays. Kernel stays
  as server UID but can't read the config dir. Fallback when user
  namespaces are blocked but other namespaces work.
- **None** — no sandbox. Logged as a warning. Falls here when bwrap
  probe fails entirely (default Docker flags — see [Docker-Reference](Docker-Reference#kernel-sandbox-privileged-and-alternatives)).

Use `CELLFORGE_KERNEL_SANDBOX=required` in production to hard-fail
startup if the probe falls to `None`. Otherwise silent degradation
leaves you unsandboxed without noticing.

### What it doesn't cover

- **Network namespace is shared.** Kernels talk to the server over ZMQ
  on 127.0.0.1. A kernel can still open a socket to any localhost service
  in the container's network namespace, and the AI proxy's localhost
  allowlist is the separate defense there.
- **Server-process-as-root.** The server itself still runs as root
  inside the container. Moving the server to a non-root `USER` in the
  Dockerfile is on the roadmap.

## Troubleshooting

- **`403 origin check failed`** on POST/PUT from browser — Origin header
  doesn't match Host and isn't in `CELLFORGE_ALLOWED_ORIGINS`. Check
  DevTools Network tab; add the Origin to the allowlist via env var.
- **`401 account disabled`** after admin toggle — expected; admin
  deactivated the account. Admin reactivates via `PUT /api/admin/users/<u>`
  with `{"is_active": true}`.
- **`401 session invalidated — please log in again`** — happens after
  password change. User needs to log in fresh. Old cookies are now
  poison globally thanks to the `token_version` bump.
- **`429 too many failed attempts, retry in Xs`** — 5+ wrong logins on
  the same (user, IP) in the last 15 min. Genuine users hit this if
  they forget their password; wait or reset.
- **`kernel sandbox: bwrap probe failed ... running unsandboxed`** — in
  Docker, means default seccomp/apparmor blocked bwrap. Add
  `privileged: true` or switch to `off` to silence.
