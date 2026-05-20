# Troubleshooting

Things people hit, and what to do about them. Issues are grouped by
category — `Ctrl-F` is your friend.

## Install / startup

### Server starts but `localhost:8888` shows "connection refused"

The server defaults to `--host 127.0.0.1`. If you're connecting from
another machine (LAN, another container, a VM), bind to all interfaces:

```bash
./cellforge-server --allow-network
# or equivalently
./cellforge-server --host 0.0.0.0
```

The Docker images set this automatically.

### "no kernels found" in the picker

You need at least one Jupyter kernelspec installed. The fastest path:

```bash
python3 -m pip install --user ipykernel
python3 -m ipykernel install --user
```

CellForge re-scans on `Refresh` in the picker. Conda envs are discovered
automatically — they don't need `ipykernel install`, just `pip install
ipykernel` inside the env is enough.

### Conda envs missing from the picker

CellForge looks for `python` + `ipykernel` inside each conda env. If
your `conda` binary isn't on `PATH`, set the env var:

```bash
export CONDA_EXE=/opt/miniconda3/bin/conda
./cellforge-server
```

## Auth

### `403 origin check failed` on POST/PUT

Your browser sent an `Origin` header that doesn't match the server's
`Host` and isn't in the allowlist. Two fixes:

- **Dev**: you're probably running vite on `:3000` and the backend on
  `:8888`. The default allowlist covers this case. If you changed the
  vite port, add the origin:

  ```bash
  CELLFORGE_ALLOWED_ORIGINS="http://localhost:3001,http://localhost:8888" \
    ./cellforge-server
  ```

- **Prod** behind a reverse proxy: add your public origin.

  ```bash
  CELLFORGE_ALLOWED_ORIGINS="https://notebooks.example.com" \
    ./cellforge-server
  ```

### `401 session invalidated — please log in again`

Your `token_version` got bumped on the server. Happens after a password
change, account deactivation, or an admin demoting your role. Log in
again; cookies issued before the bump are now permanently rejected.

### `429 too many failed attempts, retry in Xs`

5 wrong passwords in 15 minutes on the same `(username, client_ip)`
pair triggers a lockout. Wait it out, or — if you're the admin — reset
the affected user's password from `Admin → Members → ...`.

### Forgot the bootstrap admin password

There's no email-based reset. Three options, ascending in destructiveness:

1. **Add a second admin** — if you have one, ask them to reset yours
   via the Admin panel.
2. **Edit `users.db` directly**:

   ```bash
   sqlite3 ~/.config/cellforge/users.db \
     "UPDATE users SET password_hash = '' WHERE id = 1;"
   # then log in once with any password — the empty hash will fail
   # bcrypt check, BUT if you delete the row entirely you can re-bootstrap:
   sqlite3 ~/.config/cellforge/users.db "DELETE FROM users;"
   # restart server; first registration becomes the new super-admin.
   ```

3. **Wipe and restart** — `rm -rf ~/.config/cellforge` and start over.
   You lose all accounts, plugin settings, and the JWT secret (so every
   live session dies too).

## Kernels

### Cell stuck on "Running…" forever

Three usual causes:

- **The code is actually slow** — e.g. a sklearn fit on a million rows.
  Click `Restart` in the toolbar if you need to abort.
- **The kernel died mid-execution** — check `Admin → Kernels` (hub
  mode) or restart from the toolbar. Common after OOM kills on a
  memory-tight box.
- **A Run All hit an empty cell on an old version** — fixed in v1.3.0
  (the WS handler used to drop empty-code requests on the floor without
  acking them). Update.

### `matplotlib` / `huggingface` / `torch` crashes with `Read-only file system: '/root/.config/...'`

The kernel sandbox does `--ro-bind / /` and only mounts a tmpfs over
`/tmp`, `/var/tmp`, `/run`, and the CellForge config dir. Anything that
tries to write to `~/.config/<lib>` or `~/.cache/<lib>` (matplotlib,
huggingface datasets, torch hub, IPython history) hits the read-only
overlay.

CellForge ≥ 1.3.2 redirects these caches into `/tmp/.cache/<lib>` and
`/tmp/.config/<lib>` automatically when it spawns the kernel. On older
versions, set the env vars on the *server* process — `cmd.spawn()`
inherits parent env, so passing them through Docker reaches the kernel:

```yaml
environment:
  MPLCONFIGDIR: /tmp/.cache/matplotlib
  XDG_CACHE_HOME: /tmp/.cache
  XDG_CONFIG_HOME: /tmp/.config
  HF_HOME: /tmp/.cache/huggingface
  TORCH_HOME: /tmp/.cache/torch
  IPYTHONDIR: /tmp/.ipython
```

These caches are ephemeral per-kernel — they live in tmpfs and disappear
on kernel restart. If you want HuggingFace model cache to persist across
sessions, bind-mount a writable host dir into the container and point
`HF_HOME` at *that* path instead.

### `torch.cuda.is_available()` returns False even though the host has a GPU

Same sandbox class as the matplotlib problem above. `--dev /dev` ships
only the standard minimal device set (null/zero/random/tty/…) — every
GPU device node (`/dev/nvidia*`, `/dev/dri`, `/dev/kfd`) is invisible
inside the sandbox even when the host has them and Docker was started
with `--gpus all`.

CellForge ≥ 1.3.2 enumerates `/dev` and bind-mounts every GPU-related
node into the sandbox automatically. On older versions:

- **Single-user GPU box** — disable the sandbox:
  `CELLFORGE_KERNEL_SANDBOX=off`. Acceptable because you trust your own
  notebook code.
- **Multi-user** — wait for 1.3.2 or rebuild the binary from `main`.
  Disabling the sandbox in a multi-user deployment loses kernel-to-kernel
  isolation across users.

To verify GPU is reaching the kernel after the fix:

```python
import torch
print(torch.cuda.is_available(), torch.cuda.device_count())
# True 1   (or more)
```

If still False with sandbox off, check the container has the device:

```bash
docker exec <container> ls -la /dev/nvidia*
# nvidia0, nvidiactl, nvidia-uvm — all should be present
```

If those aren't there, your Docker run is missing `--gpus all` (or the
compose `deploy.resources.reservations.devices` block), not a CellForge
problem.

### "kernel sandbox: bwrap probe failed ... running unsandboxed"

In Docker, the default seccomp/AppArmor profile blocks bubblewrap's
namespace creation. Three fixes:

- **Single user, you trust yourself**: silence the warning with
  `CELLFORGE_KERNEL_SANDBOX=off`.
- **Multi-user, you want isolation**: add `--privileged` to the Docker
  run, or `privileged: true` in compose. See
  [Docker-Reference](Docker-Reference#kernel-sandbox-privileged-and-alternatives)
  for less-broad alternatives.
- **Force the failure to be loud**: `CELLFORGE_KERNEL_SANDBOX=required`
  hard-fails server startup if the sandbox can't come up. Use in prod
  so you don't silently degrade.

### Kernel uses too much memory and OOM-kills the host

If you're in **hub mode**, set a per-user memory cap on the group:
`Admin → Groups → <name> → max_memory_mb_per_user`. Kernels exceeding
the cap are killed automatically.

Without hub mode, use Docker `--memory <N>g` or systemd
`MemoryHigh=` on the service unit. CellForge doesn't enforce
per-kernel limits in non-hub mode.

## Notebooks

### "save failed" but file looks fine on disk

Two known causes:

- **Disk full / quota exceeded** — check `df -h`. Hub mode also enforces
  per-user storage quotas (`Admin → Members → storage`).
- **Permissions** on the workspace dir — `chmod +w ~/.config/cellforge`
  fixes the common case where the server runs as a different user than
  who created the folder.

CellForge writes notebooks atomically (sibling temp file + rename), so a
failed save never produces a half-written `.ipynb` — you either have the
old version or the new one.

### Where are my notebooks on disk?

| Scenario | Path |
|---|---|
| Single user, default | `<--notebook-dir>` (just where you ran the server) |
| Multi-user / hub | `<--notebook-dir>/users/<username>/notebooks/` |
| Docker | inside container at `/data` — mount a host dir to persist |

### "this notebook is read-only" without an obvious reason

Either (a) the file lives in another user's workspace and was shared
with you read-only — re-share with write access if intended — or (b) the
process can't write to the file. Check `ls -l` and group membership.

## PDF export

### "compile failed" with a Typst error message

Templates are user-supplied Typst — syntax errors in your template
surface as compile errors. Two ways forward:

- Roll back to the default template (`Settings → PDF Export Templates →
  default`) and try again.
- Open the failing template in any text editor (`~/.config/cellforge/templates/<name>/template.typ`)
  and find the line in the error. Typst's error messages are usually
  precise about the offending construct.

### Polish characters render as boxes

The default Typst font set doesn't ship with full Polish glyph
coverage. Add a font with PL support to the template's `assets/`
directory and reference it: `#set text(font: "Inter")`. Inter has
complete PL coverage.

## Collaboration

### Two users see different versions of the same notebook

Yjs (the CRDT) should keep them in sync. If they diverge:

- Both refresh — the persistent doc state is on the server, refresh
  re-syncs.
- If still diverged, the file on disk wins. One side's edits since the
  last save are lost (the convergence guarantee is to whichever side
  presses `Save` last).

This shouldn't happen in normal use; if you can reproduce, please open
an issue with reproduction steps.

### Live cursors not showing up

Awareness updates fire over the `/collab` WebSocket. Check:

- DevTools → Network → WS for an open `/collab` connection.
- Reverse proxy timeout — Cloudflare cuts WebSocket connections at 100 s
  idle by default. Bump the per-zone setting or use a tunnel
  (Cloudflare Tunnel keeps long-lived WS open).

## Performance

### UI feels sluggish typing in a cell

If you're seeing every keystroke take >100 ms to register, the most
likely cause is a runaway extension (browser-side) or a kernel busy
with introspection. Check:

- Disable browser extensions one by one (uBlock with broken rules has
  done this before).
- Switch kernel from Restart → Restart — clears any stuck introspection
  request.

### Slow startup on big notebooks

Notebooks over a few MB take time to load. Two improvements available:

- Drop notebook output cells if you're not actively reviewing them
  (`Clear` in the toolbar).
- If you're not iterating on the outputs, save the notebook without
  outputs (planned setting, not yet shipped — workaround: `jupyter
  nbconvert --to notebook --ClearOutputPreprocessor.enabled=True`).

## Still stuck

[Open an issue](https://github.com/Subbok/CellForge/issues) with:

- OS + version, browser + version
- `./cellforge-server --version`
- The bottom 50 lines of the server log
- Steps to reproduce

For security issues that shouldn't be public, the email in the repo's
`SECURITY.md` (or just open a private security advisory on GitHub).
