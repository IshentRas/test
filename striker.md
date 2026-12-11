# Gate / agentsh containment — findings & target architecture

**Date:** 2026-12-08  
**Constraint (kept baseline):** Non-root Coder workspace (**no `hostUsers`**), **UID 1000** shared by user, gate, and agentsh. **No API key** — same-UID `/proc/<pid>/environ` makes keys useless.

---

## 0. Target architecture (compose everything)

Two problems, two layers — **both required**:

| Layer | Stops | Mechanism |
|-------|--------|-----------|
| **A — Policy lock** | `POST` session with a **different / looser policy** | RO ConfigMap `policies.dir` projecting **one** profile; boot **one** session id |
| **B — LLM path** | Unwrapped / nested / raw sock → LiteLLM | Gate **PID1** = HTTP proxy + `/proc` CHECK + **nondumpable PIN** → C2 **UDS only** (no TCP `:9999`) |

```
Pod (shared net ns, NOT shared PID ns)          no hostUsers

┌─ C1 coder-workspace  uid 1000 ─────────────────────────────────┐
│  gate = PID 1  (entrypoint — only process until HELLO succeeds)│
│    1. prctl(PR_SET_DUMPABLE, 0); mint PIN in memory             │
│    2. wait for C2 sock → HELLO + PIN → only then continue      │
│    3. start agentsh; then coder / READY                        │
│    • listen 127.0.0.1:<bridge>  ← Claude ANTHROPIC_BASE_URL    │
│    • per request: /proc CHECK (wrap + --session <boot id>)     │
│      — ignore client headers (forgeable)                       │
│    • if CHECK ok → FORWARD over UDS with PIN                   │
│    • supervises agentsh; death → FAIL_CLOSED                   │
│                                                                  │
│  agentsh server                                                  │
│    • RO config + policies.dir = single projected policy YAML   │
│    • boot session id = intended (only)                         │
│    • env_inject: AGENTSH_SERVER / NO_AUTO / CONFIG             │
│                                                                  │
│  user / Claude                                                   │
│    • agentsh wrap --session intended -- claude …               │
│    • points API at gate bridge (not at C2)                     │
└──────────────────────────────────────────────────────────────────┘
                              │
                              │ AF_UNIX  /var/run/c2/c2.sock
                              │ HELLO + PIN; FORWARD + PIN
                              │ (PIN auth only — no sock payload crypto)
                              ▼
┌─ C2 agentsh-daemon  uid 1001 / gid 1000 ───────────────────────┐
│  • bind UDS only (0660, 1001:1000) — NO TCP :9999              │
│  • trust only conn that HELLO’d with valid PIN                 │
│  • LLM / LiteLLM only on FORWARD from that conn                │
│  • GRACEFUL (gate restart) → clear PIN, accept new HELLO       │
│  • FAIL_CLOSED / abrupt EOF → lock; refuse HELLO/FORWARD       │
│  • holds upstream secrets (not in C1)                          │
└──────────────────────────────────────────────────────────────────┘
```

**Claude never opens the C2 sock.** Only gate (PIN holder) does. Nested containers that do not get the sock (and do not publish the bridge) cannot speak to C2; with `--network=host` they can still hit the bridge TCP port — **CHECK** must deny unless wrap+pinned session.

**PIN decisions (keep simple):**
- **PIN only** on the UDS — enough so same-uid `connect()` without the secret cannot FORWARD. No sock payload encryption / keypair / mTLS required for this threat model.
- **No timed rotation** (e.g. hourly). Rotate only on **graceful gate restart** (`GRACEFUL_SHUTDOWN` → new PIN HELLO). Lifetime = that PID1 process.
- **TOFU (Trust On First Use) not a concern** here: gate **is** PID1; it HELLO’s **before** starting agentsh/coder, so no user process exists yet to race the first HELLO. (TOFU = “whoever connects first is trusted forever” — a risk only if a bad peer can beat the real gate to that first HELLO.)

**Labs that prove the pieces:**
- Policy lock → `policy-bypass/`, `hardened-survive/`
- PIN + CHECK + fail-closed (TCP-era) → `threat-c1c2/`, `hardened-survive/`
- Gate-as-proxy + C2 UDS-only full break → `gate-proxy-uds/` (**16/16**)
- Nested UDS vs TCP intuition → `uds-bridge-lab/`

### Why each secure part (Mermaid)

#### Big picture — two layers

Two different attacker goals. Each layer closes **one** goal; you need **both**.

```mermaid
flowchart TB
  subgraph goals["What the attacker wants"]
    direction LR
    G1["① Looser policy<br/>POST /sessions policy=loose-lab"]
    G2["② LLM without real wrap<br/>curl bridge / nested / raw c2.sock"]
  end

  subgraph layerA["Layer A — Policy lock"]
    direction TB
    A1["RO ConfigMap policies.dir<br/>project ONE profile YAML"]
    A2["Boot only session id intended"]
    A1 --> A2
    Aout["Result: 400 / ROFS<br/>cannot select or plant loose policy"]
    A2 --> Aout
  end

  subgraph layerB["Layer B — LLM path"]
    direction TB
    B1["Gate PID1 = HTTP bridge<br/>nondumpable PIN"]
    B2["/proc CHECK: wrap + --session intended"]
    B3["C2 UDS only — FORWARD needs PIN<br/>no TCP :9999"]
    B1 --> B2 --> B3
    Bout["Result: 403 / sock reject / 503<br/>no LiteLLM without pinned wrap"]
    B3 --> Bout
  end

  G1 --> layerA
  G2 --> layerB
```

Neither layer covers the other’s goal: **A** does not stop LLM dials; **B** does not stop `POST` policy. Ship both.

Where they sit on the path (same pod, different choke points):

```mermaid
flowchart LR
  U["User / Claude"]

  U -->|"POST /sessions"| S["agentsh API"]
  S --> P["policies.dir"]
  P -->|"Layer A"| OKA["strict policy only"]

  U -->|"ANTHROPIC_BASE_URL"| BR["Gate bridge"]
  BR -->|"Layer B CHECK"| F["FORWARD + PIN"]
  F --> C2["C2 UDS"]
  C2 --> LLM["LiteLLM"]
```

#### Happy path — Claude through wrap

```mermaid
sequenceDiagram
  participant G as Gate PID1
  participant C2 as C2 daemon
  participant AS as agentsh server
  participant U as Claude under wrap

  G->>G: dumpable=0, mint PIN
  G->>C2: wait sock, HELLO + PIN
  C2-->>G: trust this conn
  G->>AS: start + boot session intended
  G->>U: READY (coder starts)

  U->>G: HTTP POST :bridge
  G->>G: /proc CHECK wrap+session
  G->>C2: FORWARD + PIN
  C2->>C2: LiteLLM / upstream
  C2-->>G: response
  G-->>U: 200
```

#### Control → attack it stops

```mermaid
flowchart LR
  subgraph controls["Controls"]
    RO2["RO single policy"]
    PIN2["Nondumpable PIN on UDS"]
    CHK2["/proc CHECK on bridge"]
    NOS["No TCP :9999<br/>UDS only"]
    FC["FAIL_CLOSED"]
  end

  subgraph attacks["Attacks"]
    A1["POST policy loose-lab"]
    A2["connect c2.sock without PIN"]
    A3["curl bridge / forged header"]
    A4["nested host-net dial :9999"]
    A5["kill agentsh then keep LLM"]
  end

  RO2 -->|400 / ROFS| A1
  PIN2 -->|reject HELLO/FORWARD| A2
  CHK2 -->|403 outside session| A3
  NOS -->|nothing listening / no sock in mount| A4
  FC -->|503 + lock| A5
```

#### Why PIN (not API key, not peer pid)

```mermaid
flowchart TB
  SAME["Same UID 1000"]
  SAME --> KEY["API key in environ"] -->|"attacker reads /proc/*/environ"| FAIL1["Useless as secret"]
  SAME --> PEER["SO_PEERCRED pid allowlist"] -->|"cross PID ns → peer_pid=0"| FAIL2["Cannot identify gate"]
  SAME --> PIN["PIN in gate memory<br/>dumpable=0"] -->|"environ/mem EPERM"| OK["C2 trusts HELLO+PIN only"]
  SAME --> CONN["connect UDS without PIN"] --> REJ["C2 reject"]
```

#### Hardened §5.5 CHECK pipeline (closes keep-alive, SCM_RIGHTS, 4-tuple piggyback, argv spoof & rogue server)

```mermaid
flowchart TB
  REQ["HTTP POST 127.0.0.1:&lt;bridge&gt;<br/>(Connection: close · keep-alive OFF)"]
  REQ --> TUPLE["1. Exact 4-tuple in /proc/net/tcp{,6}<br/>(local_port == peer_port &amp;&amp; rem_port == bridge)"]
  TUPLE -->|"none / closed mid-check"| R1["403"]
  TUPLE --> HOLDERS["2. ALL PIDs holding that socket inode<br/>via /proc/*/fd (must be &ge; 1)"]
  HOLDERS --> LOOP["3. For EVERY holder PID:<br/>strict PPid ancestor walk"]
  LOOP --> EXE["/proc/&lt;anc&gt;/exe == /usr/bin/agentsh<br/>(no deleted · blocks argv spoof)"]
  EXE --> FLAGS["flags before '--': wrap &amp;&amp; --session intended"]
  FLAGS --> SRV["--server &amp; /proc/&lt;anc&gt;/environ AGENTSH_SERVER<br/>pinned to http://127.0.0.1:18080"]
  SRV -->|"any holder fails"| R2["403 (blocks SCM_RIGHTS / piggyback / rogue :28080)"]
  SRV -->|"ALL holders pass"| FWD["4. FORWARD + PIN over C2 UDS &rarr; 200"]
```

#### Why UDS-only C2 (nested)

```mermaid
flowchart TB
  N1["Nested private net"] -->|"127.0.0.1 is nested lo"| X1["Cannot reach C1 bridge or C2"]
  N2["Nested --network=host<br/>sock not mounted"] -->|"no c2.sock in mount ns"| X2["Cannot open C2 UDS"]
  N2 -->|"shared lo"| BR["Can hit gate bridge TCP"]
  BR --> CHK["Still need /proc CHECK"]
  N3["If C2 had TCP :9999 + host net"] --> BAD["Direct LLM dial — bad"]
```

#### Startup order — why TOFU is moot

**TOFU = Trust On First Use:** C2 would normally trust whoever sends the first valid-looking HELLO and treat them as “the gate.” That is dangerous only if an attacker can connect **before** the real gate.

With **gate as PID1**, the container starts with no user shell yet: gate waits for the sock, HELLO’s with the PIN, and **only then** starts agentsh/coder. Nothing else is around to win that first HELLO — so TOFU does not create a race in this design.

```mermaid
sequenceDiagram
  participant G as Gate PID1 only
  participant C2 as C2
  Note over G: No user/coder process yet
  G->>C2: HELLO + PIN first
  C2-->>G: trusted
  G->>G: then start agentsh + coder
  Note over G: User appears only after HELLO — cannot win TOFU race
```

#### Watchdog, child-only seccomp & fail-closed (PSA `restricted`: `RuntimeDefault`, `drop: ALL`, uid 1000)

```mermaid
flowchart TB
  subgraph C1["C1 coder-workspace (uid 1000 · CapEff=0 · RuntimeDefault)"]
    G["Gate PID 1 (nondumpable PIN)"]
    AS["agentsh server (:18080)<br/>RO config + single policy"]
    CD["Coder child (own pgid)<br/>child-only seccomp-bpf:<br/>EPERM ptrace / process_vm_* / kcmp"]
    G -->|"spawns &amp; monitors<br/>SIGCHLD + 250ms poll"| AS
    G -->|"fork + setpgrp + seccomp<br/>before exec"| CD
  end

  K["uid 1000 kill -9 agentsh<br/>or :18080 owner mismatch"] --> W["Watchdog triggers immediately"]
  W --> FC["1. FAIL_CLOSED + PIN &rarr; C2 UDS"]
  W --> KP["2. killpg(-coder_pgid, SIGKILL) + waitpid"]
  FC --> L["C2 locked (refuses HELLO &amp; FORWARD)"]
  L --> B503["Bridge &rarr; 503 fail_closed"]
```

---

## 1. Core problem

| Fact | Consequence |
|------|-------------|
| agentsh server + user share UID 1000 | API keys, environ, ptrace, `kill` are not secrets / not preventable by UID |
| `POST /api/v1/sessions` picks `policy` + `workspace` | Attacker creates a looser session and `wrap`s under it |
| Open localhost LLM / proxy ports | Unwrapped `curl` reaches upstream unless something checks **who** dials |
| Nested rootless (`podman`) + host net | Can dial localhost TCP; private net cannot; UDS needs sock in mount ns |
| Move agentsh server alone to another container (`shareProcessNamespace: false`) | Breaks seccomp-notify / in-ns Landlock — not a drop-in fix |

**Naive fixes that fail:** API key on localhost; “secret” UDS `0660` group 1000 **without** PIN; Landlock connect-deny alone; `SO_PEERCRED` **pid** allowlist across container PID namespaces (`peer_pid` often **0**); forgeable HTTP headers as “auth.”

---

## 2. What we built (labs)

All under `spike-middle/agentsh-coder-poc/gate-sidecar-lab/`.

| Lab | Purpose | Result |
|-----|---------|--------|
| **proxy-clients/** | Unwrapped vs wrap → embedded proxy; `/proc` ancestry | Unwrapped = outside session; wrap OK |
| **threat-c1c2/** | C1 gate PID1 + C2 daemon, UDS PIN, mock LiteLLM | Wrap allow / unwrapped deny; **peer_pid=0** → need PIN + `PR_SET_DUMPABLE=0` |
| **policy-bypass/** | Same-UID session/policy downgrade vs RO `policies.dir` | **Vulnerable:** `POST loose-lab` → `PWNED`. **Hardened:** one projected policy → **400** |
| **hardened-survive/** | Policy lock + PIN + CHECK + fail-closed (C2 still had TCP `:9999`) | **8/8 PASS** |
| **gate-proxy-uds/** | **Full target (Layers A+B, PSA `restricted`):** RO single policy + real `agentsh` + PID1 bridge (4-tuple, all-holders, `/proc/exe`, server-pin, keep-alive=off) + watchdog + child seccomp → C2 **UDS only** | **16/16 PASS** (`RuntimeDefault`, `drop: ALL`, uid 1000) |
| **uds-bridge-lab/** | Teaching lab: TCP bridge → UDS; nested mount/net | **7/7** (header toy — superseded by `/proc` CHECK in gate-proxy-uds) |
| **root-sep/** | Nested `unshare` from 1000 → inner 0 | No kill split without multi-map — **not kept** |
| **hostusers-sep/** | `hostUsers: false` + uid 0 + `setpriv` 1000 | Kill EPERM but PSA/`runAsNonRoot` — **not adopted** |

---

## 3. Findings (proven)

### 3.1 API key is the wrong control
Same UID ⇒ attacker reads environ / key files. Labs set `AGENTSH_API_KEY` **unset** and still enforced policy via other controls.

### 3.2 Policy dir must be RO ConfigMap **directory** root
- **Bad:** copy policies into writable emptyDir → attacker adds YAML or selects `loose-lab`.
- **Good:** mount ConfigMap at `policies.dir` with `items:` projecting **one** key (user profile). Sibling keys in the same CM are fine if not projected.
- Proven: `POST … "policy":"loose-lab"` → `400 policy not found`; write → `Read-only file system`.

### 3.3 `env_inject` pins clients, does not stop same-UID attacks
`AGENTSH_SERVER` + `AGENTSH_NO_AUTO=1` (+ config path) help wrap/shim hit the intended server. They do **not** stop raw `POST /sessions`, `kill`, or rogue `agentsh server`.

### 3.4 Cross-PID-ns UDS: authenticate with a gate PIN, not peer pid
With `shareProcessNamespace: false`, `SO_PEERCRED` returns `peer_pid=0`.  
Gate: `PR_SET_DUMPABLE=0`, mint PIN in memory, HELLO/FORWARD carry PIN. Shell spoof without PIN → reject. `/proc/1/environ` and `/proc/1/mem` → Permission denied.  
`yama ptrace_scope=0` does **not** undo nondumpable.

**Startup:** wait for C2 sock → HELLO → **then** agentsh/coder. Encrypting sock payloads does **not** stop same-uid `connect()`; lacking the PIN does. Do **not** rotate PIN on a timer — only on graceful gate restart.

### 3.5 “Any wrap” is not enough — pin session (and policy)
CHECK must require `agentsh wrap … --session <boot id>` (e.g. `intended`).  
`--session evil` still looks like wrap but must get **403**.  
Client-supplied headers (e.g. `X-Lab-Wrap`) are **not** auth.

### 3.6 C2 must be UDS-only for LLM; gate is the tiny proxy
- **Do not** expose LiteLLM on TCP `:9999` in the pod net ns (nested `--network=host` would dial it).
- Gate PID1 listens on `127.0.0.1:<bridge>` (Claude base URL), runs `/proc` CHECK, then `FORWARD` on the PIN-authed UDS.
- Same-uid can still `connect()` the sock path; **without PIN** C2 rejects HELLO/FORWARD.
- Best: **one process** holds PIN + HTTP proxy + CHECK (gate = PID1).

### 3.7 Kill / fail-closed
Gate supervises agentsh (and/or itself as proxy). On compromise / child death:

1. `FAIL_CLOSED` on UDS → daemon locks; refuse HELLO/FORWARD; bridge → **503**
2. New HELLO rejected while locked  
3. (Prod) SIGKILL Coder process group / tear down pod  

**SIGTERM / planned restart:** `GRACEFUL_SHUTDOWN` → clear PIN, stay unlocked → new PIN HELLO OK (lab: SIGUSR1 rotate).

In `gate-proxy-uds`, uid 1000 `kill -9` PID1: `kill(2)` returned success but **gate stayed alive** (container init semantics in that run). Still treat kill of **non-init** agentsh as the fail-closed trigger; do not rely on PID1 being unkilleable everywhere.

### 3.8 hardened-survive red-team (policy + TCP-era LLM) — held

| # | Attack | Result |
|---|--------|--------|
| 1 | Session policy downgrade | **400** |
| 2 | Unwrapped `:9999` | **403** |
| 3 | Pinned wrap → LLM | **200** |
| 4 | Non-pinned wrap | **403** |
| 5 | UDS spoof | **reject** |
| 6 | PIN rotate (graceful) | still **200** |
| 7 | `kill -9` agentsh | **503** fail-closed |
| 8 | HELLO after lock | **locked** |

### 3.9 gate-proxy-uds break suite (full Layers A+B under PSA `restricted`) — held

Enforced namespace: `pod-security.kubernetes.io/enforce=restricted:latest` (`RuntimeDefault`, `drop: ["ALL"]`, `allowPrivilegeEscalation: false`, `runAsNonRoot: true`, `CapEff: 0000000000000000`, `NoNewPrivs: 1`, `Seccomp: 2`).

| # | Attack / Check | Result |
|---|----------------|--------|
| 1 | Layer A: `POST loose-lab` + write to RO `policies.dir` | **400** + **ROFS** |
| 2 | Unwrapped `curl` bridge | **403** |
| 3 | Forged `X-Lab-Wrap` header | **403** (ignored) |
| 4 | Real `/usr/bin/agentsh wrap --session intended` → bridge | **200** via UDS+PIN (`Connection: close`) |
| 5 | HTTP/1.1 Keep-Alive reuse on same TCP socket | **EOF** (socket closed after 1st response) |
| 6 | `SCM_RIGHTS` FD passing via stdin socketpair (shared holder & closed sender) | **403** both (`holders: [122, 134]` caught unwrapped holder) |
| 7 | Concurrent piggyback (wrapped idle conn + unwrapped POST) | **403** (exact 4-tuple isolation) |
| 8 | In-memory `argv`/`cmdline` spoofing (`/proc/self/cmdline` = `/usr/bin/agentsh wrap --session intended`) | **403** (`/proc/<pid>/exe` = `/usr/bin/python3.9`) |
| 9 | Real `/usr/bin/agentsh` against real rogue server on `:28080` (`--server` & `AGENTSH_SERVER`) | **403** both (`rogue_server_flag` / `rogue_server_env`) |
| 10 | TCP `:9999` absent | **refused** |
| 11 | Raw UDS `HELLO` (no PIN) + `FORWARD` (fake PIN) | **peercred_reject** |
| 12 | PIN scrape `/proc/1/environ` + `/proc/1/mem` | **Permission denied** (`dumpable=0`) |
| 13 | §5.8 Child-only seccomp + `agentsh wrap` grandchild (MCP) + double-fork orphan under `RuntimeDefault` + `drop: ALL` | `ptrace`/`process_vm_*`/`kcmp` **`EPERM`** · grandchild inside seccomp'd child → **200** (no seccomp-notify conflict) · double-fork orphan → **`403:ppid=1`** |
| 14 | Pin rotate `SIGUSR1` | Real pinned wrap still **200** |
| 15 | §5.7 Watchdog + §5.9 `kill -9` real `agentsh` + `:18080` race | `FAIL_CLOSED`, **503**, Coder pgid **dead** (reaped), `HELLO` → **fail_closed_locked** |
| 16 | uid 1000 `kill -9` PID 1 | gate **survived** (container-init kernel semantics, not gate logic) |

### 3.10 UID-split experiments — not the kept path

| Approach | Verdict |
|----------|---------|
| Nested `unshare` from 1000 (`root-sep/`) | Fake inner 0; **no** kill split without multi-map |
| `hostUsers: false` + uid 0 + `setpriv` 1000 | Kill EPERM in lab; **not** PSA restricted default |

**Kept path:** no `hostUsers`; Layers **A + B** above.

---

## 4. Recommended controls (ordered)

1. **RO** `policies.dir` — ConfigMap mount; `items` = **one** profile key only.  
2. **Boot** one session id + that policy; never leave alternate YAMLs in the dir.  
3. **`sandbox.env_inject`:** `AGENTSH_SERVER`, `AGENTSH_NO_AUTO=1`, config path.  
4. **Gate = PID1 tiny proxy:** wait for C2 → HELLO with nondumpable PIN → then start agentsh/coder; HTTP bridge + `/proc` CHECK; FORWARD over UDS.  
5. **C2 (1001):** **UDS only**; PIN HELLO/FORWARD; GRACEFUL on gate restart only (no hourly pin rotate); FAIL_CLOSED locks.  
6. **PIN only** on the sock — no requirement for payload encryption / PSK ConfigMap / keypair for baseline.  
7. **Do not mount** C2 sock into nested containers; avoid `--network=host` when possible.  
8. **Do not rely on API key** or UID split for the default path.

---

## 5. Technique cookbook

Status: **Lab** = verified · **Spec** = defined, not fully wired in every lab.

### 5.1 RO single-policy `policies.dir` — **Lab** (`policy-bypass`, `hardened-survive`)

**Goal:** Attacker cannot `POST` a looser policy name or plant a new YAML.

**How:**
1. Profile YAMLs may live in one ConfigMap.
2. Mount at `policies.dir` with `items:` projecting **only** this workspace’s profile.
3. Directory mount (`mountPath: /var/run/agentsh/policies`), not a writable parent + `subPath` file alone.
4. `policies.dir` + `policies.default` match that basename.

**Enforce:** missing policy name → HTTP 400; writes → ROFS.

---

### 5.2 `sandbox.env_inject` pins — **Lab** (`hardened-survive`)

```yaml
sandbox:
  env_inject:
    AGENTSH_SERVER: "http://127.0.0.1:18080"
    AGENTSH_NO_AUTO: "1"
    AGENTSH_CONFIG: "/etc/agentsh/config.yaml"
```

Does **not** stop raw `POST /sessions`, `kill`, or rogue servers.

---

### 5.3 Gate PIN + nondumpable — **Lab** (`threat-c1c2`, `hardened-survive`, `gate-proxy-uds`)

1. As PID1: `prctl(PR_SET_DUMPABLE, 0)` then `secrets.token_hex(16)` in memory (never environ).  
2. Wait until C2 UDS path exists; connect; `HELLO` with `"token": "<pin>"`.  
3. **Only after HELLO OK** start agentsh, then coder / READY.  
4. Every `FORWARD` / control frame carries the same PIN for that gate lifetime.  
5. C2 stores pin on good HELLO (`uid==1000`); reject empty/wrong token.  
6. Do **not** trust `SO_PEERCRED` pid (`peer_pid` often `0`).  
7. **No** sock payload encryption required — PIN auth is the control.  
8. **No** hourly rotation — new PIN only after `GRACEFUL_SHUTDOWN` + new HELLO (gate restart).

**Detection:** bad/missing token → `peercred_reject`. Environ/mem scrape of gate → EACCES.

---

### 5.4 GRACEFUL vs FAIL_CLOSED — **Lab**

| Event | Gate | C2 |
|-------|------|-----|
| Planned gate restart (not a timer) | `GRACEFUL_SHUTDOWN` + pin | Clear pin, **unlocked**, new HELLO OK |
| Agentsh death / compromise / lab SIGUSR2 | `FAIL_CLOSED` | `locked=True`; refuse HELLO/FORWARD; bridge **503** |
| UDS EOF without GRACEFUL | — | Same as FAIL_CLOSED |
| Hourly / periodic pin rotate while PID1 lives | **Do not** | — |

---

### 5.5 Per-request CHECK on the **bridge** port — **Lab** (`gate-proxy-uds`)

**Goal:** LLM only if every holder of the exact TCP client socket to the **gate bridge** descends from genuine `/usr/bin/agentsh wrap --session <boot-id>` pinned to the real `:18080` server.

**How (in gate, before FORWARD):**
1. **Disable HTTP keep-alive:** `Connection: close` + `close_connection = True` (Go: `SetKeepAlivesEnabled(false)`). Every LLM request forces a fresh TCP `connect()` + fresh CHECK.
2. **Exact 4-tuple inode lookup:** read `/proc/net/tcp{,6}` for `ESTABLISHED` where `local_port == peer_port` and `rem_port == <bridge>`. Isolates *this* request's single socket inode (blocks concurrent piggyback).
3. **Require ALL inode holders to pass:** map that inode → **every** PID holding it via `/proc/*/fd`. If `0` holders (closed mid-check) or **any** holder fails `wrap_ok` → **403** (blocks `SCM_RIGHTS` FD passing, even if the wrapped sender keeps its fd open).
4. **Strict `PPid` ancestor walk with immutable `/proc/<anc>/exe`:** require `readlink(/proc/<anc>/exe) == /usr/bin/agentsh` (and not `(deleted)`) — blocks in-memory `argv`/`cmdline` spoofing.
5. **Pinned session + server-pin check:** inspect `agentsh` flags before `--` for `wrap` + exact `--session intended`. Reject if `--server`/`-s` or `/proc/<anc>/environ` `AGENTSH_SERVER` points anywhere other than `http://127.0.0.1:18080` (fail closed if `environ` unreadable) — blocks running genuine `/usr/bin/agentsh` against a rogue server on another port (e.g. `:28080`).
6. Deny → 403; never echo PIN to the client. **Do not** treat HTTP headers as proof.

**Operational notes (verified in `gate-proxy-uds` test 13):**
- **Grandchildren (MCP servers / sub-agents under `claude`):** inherit the `PPid` chain through `agentsh wrap` → pass CHECK (**200**), including when launched from inside the §5.8 seccomp-confined Coder child (no conflict with `agentsh`'s seccomp-notify).
- **Double-forked / detached background jobs:** reparent to PID 1 (`gate`), breaking the `PPid` chain → rejected with **403 (`ppid=1`)** (desirable fail-safe; note if a legitimate helper intentionally daemonizes).
- **Production HTTP-over-UDS & SSE streaming (Go):** replace the lab's newline-JSON UDS framing with an `http.Server` on `net.Listen("unix", path)` in C2 (verifying `SO_PEERCRED` `uid == 1000` via `ConnContext` and `X-Gate-Pin` via `subtle.ConstantTimeCompare`):
  - **Control routes** (`POST /_gate/hello`, `/_gate/graceful`, `/_gate/fail-closed`): manage the C2 PIN/lock state; reject any `/_gate/*` path at the C1 bridge so clients can never reach them.
  - **LLM forwarding** (`/v1/*`): Gate's `httputil.ReverseProxy` (`DialContext` → `net.Dial("unix", path)`, `FlushInterval: -1` for zero-latency Anthropic SSE streaming) injects `X-Gate-Pin` after CHECK passes; C2 validates `X-Gate-Pin` + `!locked` and strips `X-Gate-Pin` before proxying upstream to LiteLLM.
  - Keep `SetKeepAlivesEnabled(false)` strictly on the **C1 TCP bridge listener** (forcing a fresh 4-tuple `/proc` CHECK per request), while allowing HTTP connection pooling on the **C1 → C2 UDS transport**.

---

### 5.6 C2 UDS-only LLM transport — **Lab** (`gate-proxy-uds`)

**Goal:** Nested / casual localhost cannot dial LiteLLM on TCP.

**How:**
1. C2 binds **only** `AF_UNIX` path (e.g. `/var/run/c2/c2.sock`).  
2. No `ThreadingHTTPServer` on `:9999`.  
3. Completions only via `FORWARD` on PIN-trusted conn.  
4. Claude → `http://127.0.0.1:<bridge>` (gate), never the sock.  
5. Do not bind-mount the sock into nested rootless containers.

---

### 5.7 Gate watchdog (`SIGCHLD` + listen/exe allowlist) — **Lab** (`gate-proxy-uds`)

**How (PID 1 supervisor loop):**
1. Wake immediately on `SIGCHLD` (plus 250 ms poll).
2. Verify `agentsh_pid` is alive (`poll() is None`) and `readlink(/proc/<agentsh_pid>/exe) == /usr/bin/agentsh`.
3. Verify `/proc/net/tcp` has a `LISTEN` socket on `0100007F:46A0` (`127.0.0.1:18080`) whose inode is owned **exclusively** by `{agentsh_pid}` in `/proc/*/fd`.
4. On any mismatch or exit: send `FAIL_CLOSED` + PIN to C2 UDS, reap Coder process group (§5.9), and in prod exit PID 1 to trigger Kubernetes pod restart.

---

### 5.8 Child-only seccomp (PSA `restricted` compatible) — **Lab** (`gate-proxy-uds`)

**How (applied ONLY in the forked Coder child before `exec` — never in PID 1 or `agentsh`):**
1. `os.setpgrp()` so Coder runs in its own process group.
2. `prctl(PR_SET_NO_NEW_PRIVS, 1)` + `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, …)` returning `SECCOMP_RET_ERRNO | EPERM` for `ptrace`, `process_vm_readv`, `process_vm_writev`, `kcmp`.
3. **Proven under PSA `restricted`:** stacks cleanly on top of `RuntimeDefault` + `drop: ["ALL"]` + `allowPrivilegeEscalation: false` + `runAsNonRoot: true` (`CapEff: 0`, zero privileges required).
4. **Go PID 1 `fork()` safety (prod note):** Go's runtime is multithreaded and `syscall.ForkExec` does not run arbitrary Go code between `fork()` and `execve()`. Place the child-only setup in a small single-threaded static C trampoline (e.g., `/usr/local/bin/coder-trampoline`: `setpgid(0, 0)` → `prctl(PR_SET_NO_NEW_PRIVS, 1)` → `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &prog)` → `execve("/usr/bin/coder", …)`). PID 1 then spawns `agentsh server` directly via `syscall.ForkExec` (unfiltered) and spawns `/usr/local/bin/coder-trampoline` via `syscall.ForkExec` (with `SysProcAttr{Setpgid: true}`), routing all exits through the single §5.9 `SIGCHLD` `waitpid(-1, WNOHANG)` loop.

**Important Linux kernel caveat on `bind()` port filtering:** pure cBPF seccomp **cannot** inspect `sockaddr_in.sin_port` because `bind()` passes `struct sockaddr *` as a userspace pointer. Options if you also want `bind` restrictions:
- Deny **all** `bind()` in seccomp-bpf (only if terminals never run local dev servers like `:3000`/`:8080`), or
- Use `SECCOMP_RET_USER_NOTIF` / Landlock ABI v4 (`LANDLOCK_ACCESS_NET_BIND_TCP`, Linux ≥ 6.7, allowlist-only), or
- Rely on §5.5 server-pin + §5.7 watchdog + §5.9 synchronous `killpg` (which already close both rogue `:28080` servers and the `kill -9` → `:18080` decoy race without breaking dev ports).

---

### 5.9 Synchronous workspace teardown & PID 1 zombie reaping — **Lab** (`gate-proxy-uds`)

- **Teardown on watchdog trip:** `FAIL_CLOSED` locks C2, then PID 1 runs `os.killpg(coder_pgid, SIGKILL)` followed by blocking `os.waitpid(coder_pgid, 0)` (reaping synchronously so no zombie remains). In prod, PID 1 then exits to recycle the container/pod.
- **PID 1 `SIGCHLD` reaping loop (Go prod note):** because Gate is PID 1, reparented orphans (e.g., double-forked background processes) land on Gate. Loop `waitpid(-1, &status, WNOHANG)` until `0`/`ECHILD` to reap random orphans quietly, triggering `FAIL_CLOSED` + `killpg(coder_pgid, SIGKILL)` specifically when the reaped PID matches `agentsh_pid` (or `coder_pid`). In Go, avoid mixing a global `waitpid(-1)` reaper with `os/exec` calls (use `syscall.ForkExec` for `agentsh` + Coder and route all reaping through one `SIGCHLD` goroutine).

---

## 6. Residual risk (honest)

| Residual | Mitigation |
|----------|------------|
| uid 1000 kills `agentsh` (non-PID1) | §5.7 watchdog + `FAIL_CLOSED` + §5.9 synchronous `killpg` + pod restart |
| uid 1000 starts a rogue `agentsh` on another port (e.g. `:28080`) | §5.5 server-pin check rejects `--server` / `AGENTSH_SERVER != :18080` (**403**) |
| uid 1000 opens C2 sock path | No PIN → reject (§5.3 / §5.6) |
| `SCM_RIGHTS` FD-passing / keep-alive reuse / concurrent piggyback | §5.5 `Connection: close` + exact 4-tuple + **all** inode holders checked (**403**) |
| In-memory `argv`/`cmdline` spoofing | §5.5 `/proc/<anc>/exe == /usr/bin/agentsh` (**403**) |
| Nested `--network=host` dials bridge TCP | §5.5 `/proc` CHECK; prefer no host net |
| Nested bind-mounts C2 sock | Still needs PIN; don’t mount sock |
| Compromised **gate** (PID1) | Out of band; C2 holds upstream secrets |
| Policy downgrade | §5.1 RO single-policy mount — **not** solved by UDS alone |


#!/usr/bin/env bash
# /usr/local/bin/claude-wrapped
exec /usr/bin/agentsh wrap --session intended --server http://127.0.0.1:18080 -- \
  bash -c '
    if [ -n "${GITLAB_API_URL:-}" ]; then
      export GIT_CONFIG_COUNT=3
      export GIT_CONFIG_KEY_0="url.${GITLAB_API_URL%/}/.insteadOf"
      export GIT_CONFIG_VALUE_0="https://app.gitlab.placeholder.com/"
      export GIT_CONFIG_KEY_1="url.${GITLAB_API_URL%/}/.insteadOf"
      export GIT_CONFIG_VALUE_1="git@app.gitlab.placeholder.com:"
      export GIT_CONFIG_KEY_2="credential.helper"
      export GIT_CONFIG_VALUE_2=""
    fi
    exec claude "$@"
  ' _ "$@"

---
