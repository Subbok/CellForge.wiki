# Configuration Reference

Every CLI flag and environment variable CellForge v1.0 reads, in one place.

## CLI flags — `cellforge-server`

| Flag | Default | What it does |
|---|---|---|
| `--host <addr>` | `127.0.0.1` | Bind address. Set to `0.0.0.0` to accept LAN connections. |
| `--port <n>` | `8888` | TCP port. |
| `--allow-network` | — | Shortcut: rebinds `--host` to `0.0.0.0`. The Docker ENTRYPOINT sets this automatically so the container actually accepts mapped traffic. |
| `--notebook-dir <path>` | `.` | Root dir for notebooks. Each authenticated user gets a subdir at `<notebook_dir>/users/<username>/notebooks/` once they've registered. |
| `<NOTEBOOK>` (positional) | — | Open a specific `.ipynb` file on startup (desktop app convenience). |
| `--no-update-check` | — | Skip the background GitHub-release check at startup. |

## Environment variables

### Auth & session

| Var | Default | What it does |
|---|---|---|
| `CELLFORGE_ALLOWED_ORIGINS` | `http://localhost:{3000,5173,8888}` + the `127.0.0.1` variants | Comma-separated allowlist for the CSRF origin check on state-changing requests. Same-origin requests (Origin's host:port equals the request's Host header) are auto-allowed without needing an entry here — so you only need this for cross-origin setups like a Cloudflare Tunnel on a custom domain. Parsed once at startup; restart to reload. |
| `CELLFORGE_COOKIE_SECURE` | — | `=1` forces the `Secure` attribute on the JWT cookie regardless of `X-Forwarded-Proto`. Use when TLS is terminated in front of you but your proxy doesn't set `X-Forwarded-Proto: https`. |
| `CELLFORGE_TRUST_XFF` | — | `=1` tells the server to read `X-Forwarded-For` first-hop as the client IP (used for rate-limit keying). Only set this if a trusted proxy (Cloudflare Tunnel, nginx, Traefik) is in front and strips client-supplied XFF. Without this the rate limiter buckets every client behind the proxy together. |

### Kernel sandbox

| Var | Default | What it does |
|---|---|---|
| `CELLFORGE_KERNEL_SANDBOX` | `auto` | Sandbox policy for kernel processes: `auto` (enable if `/usr/bin/bwrap` works), `off` (never sandbox), `required` (hard-fail startup if sandbox can't come up). Full details in [Deployment-Security](Deployment-Security#kernel-sandbox). |
| `CELLFORGE_KERNEL_UID` | `1000` | UID the sandbox drops kernels to in Full mode. Only effective when the deployment has user-namespace support (bare metal, VM, Docker with `--privileged`). |

### Already-existing (pre-v1.0) vars

| Var | Default | What it does |
|---|---|---|
| `CELLFORGE_HOST` | — | Legacy alias for `--host`. Docker image sets this. |
| `CELLFORGE_VERSION` | — | Build-arg for Docker images. Picks which release tag's binary to fetch and verify. |
| `CONDA_EXE` | — | Hint for kernelspec discovery — if you have conda but it's not on `PATH`. |
| `JUPYTER_PATH` | — | Extra directories to search for installed Jupyter kernelspecs. |

## Data paths

| Path | What lives there |
|---|---|
| `~/.config/cellforge/users.db` | SQLite — users, groups, plugin settings, kernel_sessions, file_history, shared_files. |
| `~/.config/cellforge/jwt_secret` | 64-byte CSPRNG-generated HMAC key for JWT signing. `chmod 0600`. |
| `~/.config/cellforge/settings.json` | Global plugin settings (`allow_user_plugins`, ...). |
| `~/.config/cellforge/pylib/` | Built-in Python helpers (`cellforge_ui`, `cellforge`). Re-written on every server start if stale. |
| `~/.config/cellforge/users/<user>/plugins/` | Per-user installed plugins. |
| `~/.config/cellforge/users/<user>/kernel-pylib/` | Per-user plugin pylib exposed on the kernel PYTHONPATH. |
| `<notebook_dir>/users/<user>/notebooks/` | Per-user notebooks. |

On Docker, `~/.config/cellforge` is inside the container at `/root/.config/cellforge`.
Mount a host dir at that path to persist auth and plugin state across container restarts.
