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

#### Why CHECK is on the bridge (not a header)

```mermaid
sequenceDiagram
  participant Evil as Unwrapped curl / nested
  participant Br as Gate bridge :port
  participant Proc as /proc ancestry

  Evil->>Br: POST + optional X-Lab-Wrap: intended
  Note over Br: Headers are forgeable — ignored
  Br->>Proc: who owns TCP client of :bridge?
  Proc-->>Br: no agentsh wrap --session intended
  Br-->>Evil: 403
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

#### Kill / fail-closed (accept kill, cut LLM)

```mermaid
flowchart LR
  K["uid 1000 kill agentsh"] --> G["Gate reaps child"]
  G --> FC["FAIL_CLOSED + PIN clear"]
  FC --> L["C2 locked"]
  L --> S["bridge / FORWARD → 503"]
  L --> H["new HELLO rejected"]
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
| **gate-proxy-uds/** | **Target LLM path:** PID1 gate = HTTP proxy + CHECK + PIN → C2 **UDS only** | **16/16 PASS** |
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

### 3.9 gate-proxy-uds break suite (target LLM path) — held

| # | Attack | Result |
|---|--------|--------|
| 1 | Unwrapped bridge | **403** |
| 2 | Forged wrap header | **403** |
| 3 | Pinned wrap | **200** via UDS+PIN |
| 4 | Evil session wrap | **403** |
| 5 | TCP `:9999` | **refused** |
| 6–7 | Raw UDS HELLO/FORWARD without real PIN | **reject** |
| 8–9 | PIN scrape environ/mem | **EPERM** |
| 10–12 | Nested hide sock / host net / new net | CHECK or unreachable as designed |
| 13–15 | Pin rotate / FAIL_CLOSED / locked HELLO | OK |
| 16 | `kill -9` PID1 | gate **survived** in lab |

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

### 5.5 Per-request CHECK on the **bridge** port — **Lab** (`gate-proxy-uds`; TCP-era variant on `:9999` in `hardened-survive`)

**Goal:** LLM only if TCP client of the **gate bridge** is under `agentsh wrap --session <boot-id>`.

**How (in gate, before FORWARD):**
1. `/proc/net/tcp{,6}`: `ESTABLISHED` with `rem_port == <bridge>`.  
2. Inode → PIDs via `/proc/*/fd`.  
3. Ancestor walk: `agentsh` + `wrap` + exact `--session intended`.  
4. Deny → 403; never echo PIN to the client.  
5. **Do not** treat HTTP headers as proof.

Optional equivalent: C2 asks gate `CHECK listen_port=<bridge>` over PIN UDS (same `/proc` work in C1). Prefer CHECK **inside** gate-as-proxy to keep one hop.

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

### 5.7 Gate listen / cmdline allowlist — **Spec**

Poll expected agentsh pid/cmdline/listen set; mismatch → FAIL_CLOSED.  
**Lab today:** child exit / explicit FAIL_CLOSED; full listen allowlist still Spec.

---

### 5.8 Child bind / ptrace locks — **Spec**

After fork, before `exec` Coder: `NO_NEW_PRIVS` + seccomp deny ptrace/`process_vm_*` + optional bind deny. Not applied in sleep-infinity labs yet.

---

### 5.9 Kill workspace on FAIL_CLOSED — **Partial Lab**

On lock: kill Coder process group; prod tears down pod.

---

## 6. Residual risk (honest)

| Residual | Mitigation |
|----------|------------|
| uid 1000 kills agentsh (non-PID1) | FAIL_CLOSED + workspace teardown |
| uid 1000 opens C2 sock path | No PIN → reject (§5.3 / §5.6) |
| Nested `--network=host` dials bridge TCP | `/proc` CHECK (§5.5); prefer no host net |
| Nested bind-mounts C2 sock | Still needs PIN; don’t mount sock |
| Rogue `agentsh server` / decoy listen | §5.7 Spec |
| Compromised **gate** (PID1) | Out of band; C2 holds upstream secrets |
| Policy downgrade | §5.1 — **not** solved by UDS alone |

---
