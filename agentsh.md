# Coder + agentsh + LiteLLM→Bedrock — Spike Presentation

**Self-contained briefing** from the Nov 2026 local lab  
(`spike-middle/agentsh-coder-poc`). Audience: FO / platform / security.

| | |
| --- | --- |
| Goal | Persona sandbox for Claude Code / OpenCode on Coder without wrapping interactive bash |
| Runtime | Laptop Docker + Coder; **AWS Bedrock API only** (no EKS/EC2 required) |
| Image | UBI 9 (`Dockerfile.ubi`, UBI 8 via build-arg) |
| agentsh | 0.20.5 RPM; server + wrap in the **same** container |
| Proven | `.env` FUSE deny + OTEL ALERT; L7 GET allow / POST deny; Claude+OpenCode via LiteLLM |

---

## 1. One-slide story

```mermaid
flowchart LR
  subgraph eng [Engineer on Coder]
    bash[Native bash]
    claude[claude wrapper]
    oc[opencode wrapper]
  end

  subgraph ws [UBI workspace container]
    agentsh[agentsh server]
    otel[otel observer :4318]
    claude --> agentsh
    oc --> agentsh
    agentsh -->|OTLP / ALERT| otel
  end

  litellm[LiteLLM :4000]
  bedrock[AWS Bedrock]

  claude -->|ANTHROPIC_BASE_URL| litellm
  oc -->|Anthropic /v1| litellm
  litellm --> bedrock
```

**Punchline:** Claude thinks it talks Anthropic Messages API. LiteLLM translates to Bedrock. agentsh enforces file/network/L7 policy around the agent process. Bash stays native.

---

## 2. Why this shape

| Decision | Choice | Why |
| --- | --- | --- |
| Shell UX | Native `/bin/bash` (no shim) | Interactive terminal stays usable |
| Agent control | PATH wrappers → `agentsh wrap` | Only Claude / OpenCode enter the sandbox |
| LLM | LiteLLM gateway, **not** `CLAUDE_CODE_USE_BEDROCK` | Claude stays on `/v1/messages`; Bedrock is LiteLLM’s problem |
| Compute | Local Docker + host AWS keys | Spike needs Bedrock API access, not AWS compute |
| Runtime state | emptyDir `/var/run/agentsh` | Socks, sessions, audit are ephemeral |
| Code / home | PVC `/home/coder` = `--root` | FUSE file policy on engineer tree |
| Visibility | otel-sidecar → `ALERT` / `NOTIFY` | Denies are demo-visible without a full collector |

**FO “hard” alternative (not this spike’s default):** wrap PID 1 / whole Coder agent tree when pristine bash UX is not required.

---

## 3. Container internals

```mermaid
flowchart TB
  subgraph image [agentsh-ubi:local]
    entry[workspace-entrypoint.sh]
    server[agentsh server :18080]
    otel2[otel-sidecar :4318]
    wrapC["/usr/local/bin/claude"]
    wrapO["/usr/local/bin/opencode"]
    realC["/usr/local/libexec/claude.real"]
    realO["/usr/local/libexec/opencode.real"]
    managed["/etc/claude-code/managed-settings.json"]
    policies["/opt/agentsh/configs/policies/*"]
  end

  entry --> server
  entry --> otel2
  wrapC -->|agentsh wrap --root /home/coder| realC
  wrapO -->|agentsh wrap --pty optional| realO
  wrapC -.-> managed
  server --> policies
  realC -->|OTLP| otel2
```

### Volumes

```mermaid
flowchart LR
  pvc["PVC /home/coder<br/>--root + engineer files"]
  run["emptyDir /var/run/agentsh<br/>sessions · sock · audit · otel log"]
  fuse["/dev/fuse + SYS_ADMIN<br/>Docker Desktop only"]
  pvc --- wrap[agentsh wrap]
  run --- server[agentsh server]
  fuse --- wrap
```

| Mount | Role |
| --- | --- |
| `/home/coder` | PVC; wrap `--root`; demo `.env` + `hello.txt` |
| `/var/run/agentsh` | emptyDir stand-in; sessions, events, logs |
| `/dev/fuse` | FUSE file policy (real K8s: device plugin + `hostUsers: false`, usually no `SYS_ADMIN`) |

### Path remapping in audit

Under wrap, FUSE presents the root as a session mount. Events often show **`/workspace/...`** even when `--root` is `/home/coder`:

| Event path | On disk |
| --- | --- |
| `/workspace/.env` | `/home/coder/.env` |
| `/workspace/hello.txt` | `/home/coder/hello.txt` |

---

## 4. Defense layers (table + flow)

```mermaid
flowchart TB
  req[Agent tries to read .env / call API / POST]
  L1[1 PATH wrappers — only claude/opencode enter wrap]
  L2[2 Claude managed-settings — optional Read deny]
  L3[3 agentsh FUSE file_rules]
  L4[4 agentsh network_rules + session proxy]
  L5[5 L7 http_services method/path]
  L6[6 OTEL ALERT / NOTIFY]
  L7[7 Cluster NetworkPolicy — next / prod]

  req --> L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

| # | Layer | Mechanism | Spike status |
| --- | --- | --- | --- |
| 1 | Process | `/usr/local/bin/{claude,opencode}` → wrap; reals off-PATH | Proven |
| 2 | Product policy | `/etc/claude-code/managed-settings.json` | Toggleable for demos |
| 3 | File | FUSE `deny-dotenv` on `**/.env` | Proven + OTEL |
| 4 | Network | Allow LiteLLM host; vendor rules in profiles | Proven |
| 5 | L7 | `http_services` GET allow / POST deny | Proven |
| 6 | Observe | otel-sidecar `:4318` | Proven |
| 7 | Cluster | NetworkPolicy | Documented next |

**Honest residual:** absolute path outside FUSE view, or VS Code extension’s **own** native binary (bypasses PATH wrapper unless replaced). Spike goal = close normal IDE/CLI paths, not rootkit-proof.

---

## 5. LLM path — LiteLLM, not Bedrock mode

```mermaid
sequenceDiagram
  participant C as Claude Code
  participant W as claude wrapper
  participant A as agentsh
  participant L as LiteLLM :4000
  participant B as Bedrock

  C->>W: claude -p / TUI
  W->>A: wrap --root /home/coder
  A->>C: FUSE + seccomp + HTTPS_PROXY
  C->>L: POST /v1/messages<br/>model=claude-sonnet-4-6
  Note over C,L: ANTHROPIC_BASE_URL + AUTH_TOKEN<br/>Do NOT set CLAUDE_CODE_USE_BEDROCK
  L->>B: bedrock/us.anthropic.claude-sonnet-4-6
  B-->>L: completion
  L-->>C: Anthropic Messages response
```

| Do | Don’t |
| --- | --- |
| `ANTHROPIC_BASE_URL=http://host.docker.internal:4000` | `CLAUDE_CODE_USE_BEDROCK=1` (InvokeModel format ≠ LiteLLM `/v1/messages`) |
| `ANTHROPIC_AUTH_TOKEN` = LiteLLM master key | Set both `AUTH_TOKEN` and `API_KEY` (Claude warns) |
| Pin `ANTHROPIC_MODEL=claude-sonnet-4-6` (LiteLLM alias) | Rely on Claude’s picker IDs that aren’t in `litellm/config.yaml` |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | Expect interactive TTY to never probe `api.anthropic.com` without that +/or allowlist |

Docker Desktop cannot read mode-600 `~/.aws` mounts → use `litellm/run.sh` (injects keys from `aws configure get`).

---

## 6. Policies (flip for demos)

```mermaid
stateDiagram-v2
  [*] --> Open: toggle-agentsh-policy.sh open
  Open --> Sandbox: toggle-agentsh-policy.sh sandbox
  Sandbox --> L7: --policy profile-l7
  L7 --> Sandbox
  Sandbox --> Open

  state Open {
    [*] --> allowAll: profile-open
    allowAll: files/net/commands allow
  }
  state Sandbox {
    [*] --> denyEnv: profile-sandbox
    denyEnv: deny **/.env + curl POST seatbelt
  }
  state L7 {
    [*] --> httpSvc: profile-l7
    httpSvc: GET /svc/dummy allow · POST deny
  }
```

| Profile | Intent |
| --- | --- |
| `profile-open` | Authorize anything under wrap — show managed-settings-only seatbelt / circumvention |
| `profile-sandbox` | Deny `.env`; LiteLLM allow; curl POST argv seatbelt |
| `profile-l7` | L7 GET-only to dummy API via embedded proxy `/svc/dummy/` |

Toggle (wrap stays on; only policy changes):

```bash
sudo toggle-agentsh-policy.sh open      # /etc/agentsh/policy.env
sudo toggle-agentsh-policy.sh sandbox
sudo toggle-agentsh-policy.sh status
```

Wrappers read `/etc/agentsh/policy.env` when `AGENTSH_POLICY_NAME` is unset.

---

## 7. Demo A — Secrets: managed-settings vs agentsh

```mermaid
flowchart TB
  subgraph part1 [Part 1 — profile-open]
    r1[Claude Read .env]
    m1[managed-settings permissions.deny]
    p1[Write Python that prints .env]
    a1[agentsh allows — SECRET visible]
    r1 --> m1 -->|blocked| x1[Stop]
    p1 --> a1
  end

  subgraph part2 [Part 2 — profile-sandbox]
    r2[Same Python / cat .env]
    f2[FUSE deny-dotenv]
    o2[OTEL NOTIFY secrets-deny + ALERT]
    r2 --> f2 --> o2
  end

  part1 -->|toggle sandbox + new session| part2
```

### Part 1 — open policy (circumvention)

1. Ensure managed-settings has `permissions.deny` → `Read(**/.env)` (product seatbelt).
2. `sudo toggle-agentsh-policy.sh open` → new `claude` session.
3. `read .env` → blocked by **Claude** (“permission settings”).
4. Ask Claude to write/run a script that prints `.env` → **succeeds** (agentsh open).

### Part 2 — sandbox (enforcement)

1. Remove or keep managed deny (for pure agentsh: remove `permissions` from managed-settings).
2. `sudo toggle-agentsh-policy.sh sandbox` → new `claude` session.
3. `read .env` / `! cat .env` / Python open → **EACCES** / Permission denied.
4. Tail observer:

```bash
tail -f /var/run/agentsh/otel-sidecar.log
# NOTIFY secrets-deny ... rule=deny-dotenv path=/workspace/.env
# ALERT ... "rule":"deny-dotenv" ... "secretish":true
```

### Allow vs deny visibility

| Action | User sees | OTEL log | `agentsh events query` |
| --- | --- | --- | --- |
| read `.env` | blocked | `ALERT` + `NOTIFY` | `deny` / `deny-dotenv` |
| read `hello.txt` | `hello-from-home` | quiet | `allow` / `allow-all-files` |

```bash
agentsh events query --decision allow | grep hello
```

---

## 8. Demo B — L7 HTTP method control

```mermaid
flowchart LR
  agent[Wrapped curl / agent]
  gw["LLM proxy :random<br/>ANTHROPIC_BASE_URL"]
  svc["/svc/dummy/..."]
  up[HTTPS dummy :8443]

  agent -->|GET| gw --> svc -->|allow| up
  agent -->|POST/PUT| gw --> svc -->|deny message| x[Blocked: L7 mutating method]
```

**Why L7 > curl argv:** sees real HTTP method/path; not bypassed by Python/Go clients the way `-X POST` regexes are.

**Prereqs:** `proxy.mode=embedded`, `profile-l7`, dummy **HTTPS** upstream (`https://127.0.0.1:8443` — agentsh 0.20.5 rejects `http://` upstreams).

```bash
export SSL_CERT_FILE=/home/coder/dummy-api/tls/cert.pem
agentsh wrap --root /home/coder --policy profile-l7 --report=false -- bash -c '
  echo GET;  curl -sS "$ANTHROPIC_BASE_URL/svc/dummy/"; echo
  echo POST; curl -sS -X POST "$ANTHROPIC_BASE_URL/svc/dummy/" -d a=1; echo
'
```

Lab result:

```text
GET  → {"ok":true,"method":"GET","path":"/"}
POST → Blocked: L7 mutating method to dummy API
PUT  → Blocked: L7 mutating method to dummy API
```

Wrap prints `LLM proxy: http://127.0.0.1:<port>` and rewrites session `ANTHROPIC_BASE_URL` to that gateway (not LiteLLM) for L7 calls.

---

## 9. Claude interactive / proxy gotchas

```mermaid
flowchart TD
  start[Interactive claude TTY]
  base[ANTHROPIC_BASE_URL → LiteLLM]
  probe[Still CONNECT api.anthropic.com]
  proxy[HTTPS_PROXY = agentsh session proxy]
  deny{network deny anthropic?}
  err[ERR_PROXY_TUNNEL / Unable to connect]
  ok[TUI starts]

  start --> base
  start --> probe --> proxy --> deny
  deny -->|yes strict deny| err
  deny -->|allow startup probe or DISABLE_NONESSENTIAL| ok
```

Fixes used in spike:

- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` (+ telemetry off)
- Optional allow `api.anthropic.com:443` for startup probe while keeping completions on LiteLLM via managed `env` + `allowedProviders: ["customEndpoint"]`

---

## 10. Extensions lock (optional)

```mermaid
flowchart LR
  img["/opt/vscode-extensions<br/>image root-owned"]
  home["~/.vscode-server/extensions"]
  mkt[Marketplace install]

  img -->|AGENTSH_LOCK_EXTENSIONS=1 symlink| home
  mkt -->|fails on lock| home
  home -->|default spike: writable dir| mkt
```

| Mode | `AGENTSH_LOCK_EXTENSIONS` | Behavior |
| --- | --- | --- |
| Spike / IDE install | `0` (default) | Writable extensions dir — Claude Code VS Code installs |
| FO harden | `1` | Symlink to `/opt/vscode-extensions` — marketplace write fails |

---

## 11. Bring-up / tear-down

```mermaid
flowchart LR
  a[./litellm/run.sh] --> b[docker build Dockerfile.ubi]
  b --> c[./run-coder-lab.sh up]
  c --> d[Dashboard + web terminal]
  d --> e[Demos A/B]
  e --> f[./run-coder-lab.sh down]
```

```bash
cd spike-middle/agentsh-coder-poc

# LiteLLM → Bedrock (host AWS keys)
./litellm/run.sh

# Image
docker build -f Dockerfile.ubi --build-arg UBI_VERSION=9 -t agentsh-ubi:local .

# Coder lab
./run-coder-lab.sh up
./run-coder-lab.sh check
# http://coder.127.0.0.1.sslip.io:3000  ·  owner@lab.local / TestUser1!

# Stop
./run-coder-lab.sh down
docker rm -f agentsh-litellm
```

### Key tree

| Path | Role |
| --- | --- |
| `Dockerfile.ubi` | UBI 8/9 workspace image |
| `litellm/` | Compose + `run.sh` + Bedrock routes |
| `stub/claude-wrapper.sh` | PATH → wrap + LiteLLM env |
| `stub/opencode-wrapper.sh` | PATH → wrap (`--pty` when interactive) |
| `policies/profile-*.yaml` | open / sandbox / l7 / dev |
| `managed-settings/` | Claude + OpenCode declarative config |
| `otel-sidecar/` | OTLP `:4318` + ALERT/NOTIFY |
| `coder-template/` | Docker Coder template |
| `scripts/toggle-agentsh-policy.sh` | Flip open ↔ sandbox |
| `dummy-api/` + `demo-l7-policy.sh` | L7 upstream + helper |

---

## 12. What we proved (checklist)

```mermaid
mindmap
  root((Spike proven))
    LLM
      LiteLLM /v1/messages
      Bedrock Sonnet 4.6
      Claude -p and TUI
      OpenCode run
    File policy
      hello.txt allow
      .env deny FUSE
      OTEL secrets-deny
    L7
      GET allow
      POST PUT deny
    UX
      Native bash
      Policy flip demo
```

- [x] LiteLLM → Bedrock Anthropic-compatible smoke  
- [x] UBI9 image: native bash, wrapped Claude + OpenCode, no agy  
- [x] Managed-settings pin gateway + model aliases  
- [x] `.env` deny under wrap + `NOTIFY secrets-deny` / `ALERT`  
- [x] `hello.txt` allow in events (`allow-all-files`)  
- [x] L7 GET allow / POST deny via `/svc/dummy/`  
- [x] Policy flip `profile-open` ↔ `profile-sandbox`  

---

## 13. Production next (not in spike)

1. Coder **K8s** template: emptyDir `/var/run/agentsh`, PVC home, FUSE device plugin, `hostUsers: false`.  
2. **IRSA / instance role** for Bedrock (drop laptop keys).  
3. Namespace **NetworkPolicy** complementing `network_rules`.  
4. Persona policies per desk + matching L7 `http_services` for corp APIs.  
5. Decide FO hard path: PID1 wrap vs wrapper-only.  
6. Extension integrity / marketplace deny as policy, not only symlink.  
7. Wire otel-sidecar into real collector (not only stdout ALERT).

---

## 14. One-liner for the room

> We keep bash human, wrap only the agents, send models through LiteLLM to Bedrock, and prove secrets and HTTP methods with agentsh FUSE + L7 — with denies you can see on an OTEL observer in the same pod.
