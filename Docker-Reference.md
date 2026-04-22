# Docker Reference

Everything Docker about CellForge v1.0.

## Image variants

Published on GHCR as `ghcr.io/subbok/cellforge-server{,-ai}:<tag>`.

| Image | Size | Architectures | What's in it |
|---|---|---|---|
| `cellforge-server` (lean) | ~1 GB | `linux/amd64`, `linux/arm64` | Python 3.12 venv with numpy/pandas/scipy/matplotlib/scikit-learn/plotly/polars/duckdb/etc. Pinned via `server-requirements.lock` with `--require-hashes`. One Jupyter kernelspec: `python3`. |
| `cellforge-server-ai` | ~8 GB | `linux/amd64` only | Layers on top of lean. Adds two more kernelspecs: `torch` (PyTorch + HuggingFace stack, CUDA 12.6) and `tf` (TensorFlow + Keras + tf-text/datasets/hub). Requires `nvidia-container-toolkit` on the host if you want actual GPU. |

Both are multi-stage: the builder stage has `gcc`, `uv`, `curl`, `build-essential`;
the runtime stage has **only** Python + `ca-certificates` + `bubblewrap`.
So a kernel cell can't `!pip install`, `!gcc ...`, or `!apt-get` against
the host package manager — there's nothing there to invoke.

Images are signed via [Sigstore cosign](https://docs.sigstore.dev/) keyless
OIDC in the publish workflow. To verify:

```bash
cosign verify \
  --certificate-identity-regexp 'https://github.com/Subbok/CellForge/.+' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/subbok/cellforge-server:1.0
```

## Required Docker flags

| Flag | When you need it | Why |
|---|---|---|
| `-p 8888:8888` | Always (unless on `network_mode: host`) | Server listens on container :8888. |
| `-v <host>:/data` | Always if you want notebooks to persist | `/data` is the default `--notebook-dir` inside the container. |
| `-v <host>:/root/.config/cellforge` | Any serious deployment | Auth DB, JWT secret, plugin settings. Without this, logging out of the container loses every account. |
| `--gpus all` | AI image + you want GPU | Otherwise torch/tf fall back to CPU (works but slow). |

## Optional flags that matter

### Kernel sandbox (`--privileged` and alternatives)

Per-kernel bubblewrap sandbox needs permissions Docker blocks by
default. Three practical configurations:

**No sandbox** (default Docker):
```yaml
services:
  cellforge:
    # Default flags — bwrap probe fails, server logs
    # "kernel sandbox: bwrap probe failed in both modes — running unsandboxed"
    # Kernel isolation is NOT active. Fine for single-user laptop setup.
```

**Full sandbox, maximum isolation-inside-container**:
```yaml
services:
  cellforge:
    privileged: true
```
`--privileged` disables **everything**:
- Seccomp syscall filter (default blocks ~60 syscalls including `CLONE_NEWUSER`)
- All Linux capabilities added (default drops 24 of 38)
- AppArmor profile disabled
- Full `/dev/*` access (including `/dev/sda`, `/dev/mem`)
- Device cgroup opened up

Trade-off: if the CellForge server process itself is ever compromised
(e.g. hypothetical Rust RCE), the attacker has near-root on the host.
The kernel sandbox protects *kernels from each other* at the cost of less
protection *server → host*.

**Narrower fallback**:
```yaml
services:
  cellforge:
    cap_add: [SYS_ADMIN]
    security_opt:
      - seccomp=unconfined
      - apparmor=unconfined
```
Drops `CAP_SYS_MODULE` and a few others vs `--privileged`, so an attacker
with code execution in the container can't load kernel modules or write
to `/dev/mem`. But `CAP_SYS_ADMIN` is "new root" and covers most escape
techniques anyway. In practice this is only marginally safer than `privileged`
and uses more moving parts that can break across Docker versions. Prefer
`privileged` unless your org has policy against it.

Verified empirically in v1.0 testing:
```
# default: FAIL
bwrap: Creating new namespace failed: Operation not permitted
# --cap-add SYS_ADMIN only: FAIL on pivot_root
bwrap: pivot_root: Operation not permitted
# --security-opt seccomp=unconfined only: FAIL (apparmor blocks too)
bwrap: Creating new namespace failed: Operation not permitted
# --privileged: OK
# cap_add SYS_ADMIN + seccomp=unconfined + apparmor=unconfined: OK
```

### Other flags

| Flag | Use |
|---|---|
| `--restart unless-stopped` | Auto-restart on crash; skip on manual stop. |
| `--name cellforge` | Fixed name for `docker logs` / `docker exec`. |
| `--read-only` | **Don't** — the server writes to `/root/.config/cellforge` and `/tmp`. You can `--read-only` + `--tmpfs /tmp --tmpfs /root/.config/cellforge` but you lose persistence. Use bind mounts instead. |
| `--network host` | Skip port mapping; server binds directly on host. Simpler for single-machine but bypasses Docker networking. |
| `-u <uid>:<gid>` | **Don't** — the image runs as root inside (required for kernelspec install paths + bubblewrap pivot). v1.0 still assumes root-in-container. Post-v1.0 tracks a non-root USER. |

## Full compose examples

### Home lab, single user, no TLS

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server:1.0
    ports: ["8888:8888"]
    volumes:
      - ./notebooks:/data
      - ./cellforge-config:/root/.config/cellforge
    restart: unless-stopped
    environment:
      CELLFORGE_KERNEL_SANDBOX: "off"   # mute warnings, you're alone
```

### Small team, LAN only, kernel isolation wanted

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server:1.0
    ports: ["8888:8888"]
    volumes:
      - ./notebooks:/data
      - ./cellforge-config:/root/.config/cellforge
    privileged: true
    restart: unless-stopped
    environment:
      CELLFORGE_KERNEL_SANDBOX: required
```

### Public-facing behind Cloudflare Tunnel, GPU

```yaml
services:
  cellforge:
    image: ghcr.io/subbok/cellforge-server-ai:1.0
    ports: ["8888:8888"]
    volumes:
      - ./notebooks:/data
      - ./cellforge-config:/root/.config/cellforge
    privileged: true
    restart: unless-stopped
    environment:
      CELLFORGE_COOKIE_SECURE: "1"
      CELLFORGE_TRUST_XFF: "1"
      CELLFORGE_ALLOWED_ORIGINS: "https://cf.yourdomain.com"
      CELLFORGE_KERNEL_SANDBOX: required
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  # Cloudflare Tunnel as sidecar — adjust to your setup
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel --no-autoupdate run --token ${CF_TUNNEL_TOKEN}
    restart: unless-stopped
```

## Image contents (lean, for reference)

Runtime stage contains:

- `/usr/bin/python3.12` + stdlib + venv module
- `/usr/bin/bwrap` (bubblewrap, setuid? **no** in Debian bookworm — see [Deployment-Security](Deployment-Security#kernel-sandbox) why this forces `--privileged`)
- `ca-certificates` for outbound HTTPS
- `/opt/venv/` — the full scientific Python stack (numpy, pandas, scipy, sklearn, matplotlib, plotly, polars, duckdb, statsmodels, sympy, networkx, rich, tqdm, pillow, ipykernel, jupyter-client, ipywidgets, pytest, black, ruff, requests, httpx)
- `/usr/local/share/jupyter/kernels/python3/` — kernelspec
- `/usr/local/bin/cellforge-server` — the Rust binary (SHA256-verified against
  `SHA256SUMS` published alongside each release)
- User `cellforge-kernel` (uid 1000) so the sandbox has an unprivileged
  uid to drop to
- **Not** present: gcc, curl, git, apt-get, pip (these live only in the
  builder stage)

## Debugging

```bash
# See sandbox probe result at kernel start
docker logs <container> 2>&1 | grep -i sandbox

# Shell into the runtime to inspect
docker exec -it <container> bash

# Verify bubblewrap actually works under your flags
docker exec <container> bwrap --ro-bind / / -- /bin/true
# Should print nothing + exit 0. If it errors, the sandbox can't come up.

# Check what uid a kernel runs as
docker exec <container> ps -eo pid,user,cmd | grep ipykernel
# With Full sandbox mode + --privileged: uid=1000 (cellforge-kernel)
# Without sandbox: uid=0 (root)
```
