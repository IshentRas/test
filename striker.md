# agentsh TCP connect (getfd) patch — shared notes

## Goal

Enforce existing **`network_rules`** (CIDR + ports for now) on **raw TCP `connect()`** under `agentsh wrap`, using the **same** seccomp `NEW_LISTENER` (no second listener / no gate trampoline).

Allow path: **`pidfd_getfd` + supervisor `connect`** (never `CONTINUE`).

## Upstream to fork / patch

Clone and work in **agentsh itself**, not this lab repo:

```bash
git clone https://github.com/canyonroad/agentsh.git   # or your org fork
cd agentsh
```

Local scratch copy of the same changes (for reference only):

`spike-middle/vendor/agentsh/`

## Files changed (3)

| File | Change |
|------|--------|
| `internal/netmonitor/unix/connect_emulate_linux.go` | **New** (~150 LOC) — parse inet sockaddr, `CheckNetworkIP` / `CheckNetworkCtx`, deny or getfd+connect |
| `internal/netmonitor/unix/handler.go` | **+5** — call handler from `ServeNotifyWithExecve` |
| `internal/netmonitor/unix/addfd_linux.go` | **+22** — `NotifRespondReturn` (emulated syscall return, no CONTINUE) |

Gate: env **`AGENTSH_SECCOMP_TCP_CONNECT=1`** (server + wrap environment).

## What you must ship

| Binary | Role |
|--------|------|
| **`agentsh`** | Server owns notify mediation + policy |
| **`agentsh-unixwrap`** | Child installs filter / hands notify fd to server |

Both must be the **patched** build and on `PATH` for the server (wrap-init resolves `agentsh-unixwrap` via `LookPath`).

## `make build` — what it does

From upstream `Makefile`, `make build` compiles **three** binaries:

1. `bin/agentsh`
2. `bin/agentsh-shell-shim`  ← extra; **not required** for this TCP-connect patch
3. `bin/agentsh-unixwrap`

So yes, you compile — and `make build` is fine; it just also builds the shell shim.

**Minimal build (only what this feature needs):**

```bash
# Linux, matching target arch; needs CGO + libseccomp-dev
export CGO_ENABLED=1
go build -o bin/agentsh ./cmd/agentsh
go build -o bin/agentsh-unixwrap ./cmd/agentsh-unixwrap
```

Lab Docker helper: `scripts/build-linux.sh`.

## Runtime / K8s (outside agentsh source)

RuntimeDefault **blocks** `pidfd_getfd` unless `CAP_SYS_PTRACE`. Prefer a **Localhost** profile based on RuntimeDefault that unconditionally allows:

- `pidfd_getfd`
- `process_vm_readv` (and we also allow `process_vm_writev` in the lab profile)

Lab profile: `seccomp/agentsh-getfd.json`  
Install on kind node: `scripts/install-seccomp-profile.sh` → `localhostProfile: profiles/agentsh-getfd.json`

Pod: drop `ALL` caps; **no** `SYS_PTRACE` required if that profile is used.

## Policy (CIDR for now)

```yaml
network_rules:
  - name: allow-smb-good
    cidrs: ["10.x.x.x/32"]
    ports: [445]
    decision: allow
  - name: deny-rest
    domains: ["*"]
    decision: deny
```

Hostname/`domains:` on raw TCP can be added later (connect sees an IP).

## Kind verify (done)

With patched binaries + Localhost `agentsh-getfd` profile:

- wrap → connect **smb-good:445** → **PASS**
- wrap → connect **smb-bad:445** → **PASS** (denied)

```bash
SKIP_BUILD=1 ./scripts/run-kind.sh
```
