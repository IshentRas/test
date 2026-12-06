# Gate / sidecar / witness lab (kind) — verified

Scope: **UID isolation + UDS SIGKILL/SIGTERM + JWT witness → K8s API classify**. eBPF out of scope.

Cluster: `kind-agentsh-gate` · `shareProcessNamespace: true` · RuntimeDefault · drop ALL (no privileged)

| Check | Result | Evidence |
|-------|--------|----------|
| A. Workspace uid 1000 cannot `SIGKILL` daemon uid 1001 | **PASS** | `Operation not permitted`; `/proc/<daemon>` alive |
| C. `SIGKILL` gate → UDS EOF without graceful → fail-closed | **PASS** | `TAMPER_FAIL_CLOSED reason=UDS_EOF_WITHOUT_GRACEFUL` |
| B. `SIGTERM` gate → `GRACEFUL_SHUTDOWN` | **PASS** | `SAW_GRACEFUL_SHUTDOWN` + `GATE_GRACEFUL_EOF` |
| D. `SO_PEERCRED` peer_uid=1000 | **PASS** | status line |
| E. Daemon calls witness with JWT scoped to `pod=gate-sidecar` | **PASS** | Lab: HS256 shared secret; `WITNESS_CLASSIFICATION verdict=USER_TAMPER_HIGH_CONFIDENCE` |
| F. Witness `Pods.Get` + events; no deletion/OOM → tamper | **PASS** | `phase=Running`, `deletionTimestamp=null` |
| G. Bad JWT rejected | **PASS** | HTTP `401` `bad signature` |
| H. Container memory limit + default `memory.oom.group=1` | **PASS** | Whole cgroup dies → `reason=OOMKilled` exit 137, `restartCount++`, witness `OOM` |

## Flow that worked

1. Gate `SIGKILL` → kernel closes UDS → daemon fail-closed immediately.
2. **Only container 2 (daemon)** calls the witness. Container 1 never talks to it.
3. Auth to witness (**product**): daemon presents a **projected ServiceAccount token** (`Authorization: Bearer …`); witness verifies signature via the cluster **OIDC JWKS** (public keys), plus audience/issuer/expiry and SA identity. Lab used a shared HS256 secret as a stand-in.
4. `POST http://gate-witness:8080/v1/classify` with that bearer token.
5. Witness SA (`pods:get`, `events:list`) waits ~2s, reads pod status/events, returns verdict.

**Lock policy (product):** UDS signal for instant fail-closed; daemon asks witness to **confirm** tamper vs OOM. Graceful frame + old PIN → no lock. After genuine OOM, accept reconnect + new PIN. Abrupt EOF + API still `Running` → stay locked and **emit OTEL** (tamper signal).

**Pod delete vs container OOM:** deleting the pod tears down **both** containers (not an in-place restart). Daemon is dying too, so it may not complete a witness call. If a controller recreates the pod, both containers start from scratch (new UDS, new PIN). Useful witness calls are while the daemon is still up and container 1 alone is gone (OOM / tamper / graceful).

## OOM marking (kind / cgroup v2)

Default kubelet sets `memory.oom.group=1` on the container cgroup (containerd and CRI-O). Any OOM inside that container kills **all** tasks in it (including PID1) → `OOMKilled`, exit 137, `restartCount++`. Sibling containers in the same pod are unaffected. Daemon (still running) calls witness → `OOM`.

## Architecture diagrams

Listener: **container 2 (daemon) binds**; container 1 connects. Witness is **daemon-only**. Same socket **path** reused after container 1 restart; connection FD is never resumed. Dying process cannot send a PIN on SIGKILL — new PIN comes from reconnect after restart; accept only if witness says OOM (or prior graceful goodbye).

```mermaid
flowchart TB
  subgraph Pod["Pod shareProcessNamespace"]
    C1["Container 1 workspace/gate<br/>uid 1000 · connects"]
    C2["Container 2 daemon<br/>uid 1001 · listens UDS"]
    C1 -->|"UDS + shared PIN"| C2
  end
  W["Witness pod"]
  JWKS["Cluster OIDC JWKS<br/>public keys"]
  API["K8s API<br/>Pod status / events"]
  C2 -->|"projected SA token · only C2"| W
  W --> JWKS
  W --> API
```

Auth (product): daemon presents projected SA token; witness verifies with cluster public JWKS (lab still uses HS256 shared secret).

```mermaid
flowchart TB
  OOM["Any process hits C1 memory limit<br/>oom.group=1"]
  KILL["Kernel SIGKILL all tasks in C1<br/>including PID1"]
  OOM --> KILL

  KILL --> API["K8s: C1 OOMKilled · exit 137 · restartCount++"]
  KILL --> UDS["C2 still running: UDS EOF<br/>fail-closed · keep listen"]

  UDS --> CALL["C2 → Witness<br/>projected SA token"]
  CALL --> JW["Witness verifies JWKS<br/>reads Pod API"]
  API --> JW
  JW --> VERDICT["verdict: OOM"]

  VERDICT --> RE["C1 restarts · reconnect<br/>new PIN"]
  RE --> OK["C2 accepts new PIN"]
```

Intentional `SIGKILL` of gate/C1 (tamper) looks the same on the wire (abrupt UDS EOF, no farewell). Difference is only what the witness sees in the API:

```mermaid
flowchart TB
  K["Purposeful SIGKILL of C1<br/>API still Running · no OOMKilled"]
  K --> UDS["C2: UDS EOF · fail-closed"]
  UDS --> CALL["C2 → Witness<br/>projected SA token"]
  CALL --> JW["Witness verifies JWKS<br/>reads Pod API"]
  JW --> T["verdict: USER_TAMPER"]
  T --> LOCK["C2 stays locked<br/>reject reconnect / new PIN"]
  T --> OTEL["emit OTEL tamper event"]
```

```mermaid
sequenceDiagram
  participant C1 as Container 1
  participant C2 as Container 2 listener
  participant W as Witness

  C2->>C2: bind/listen shared sock
  C1->>C2: connect + PIN handshake
  Note over C1,C2: live session · only C2 calls witness

  alt C1 OOM / SIGKILL C2 still running
    C1--xC2: UDS EOF no farewell
    C2->>C2: fail-closed keep listen
    C2->>W: classify
    W-->>C2: OOM
    C1->>C2: reconnect + new PIN
    C2->>C2: accept new PIN
  else C1 abrupt death API still Running
    C1--xC2: UDS EOF
    C2->>W: classify
    W-->>C2: USER_TAMPER
    C2->>C2: stay locked reject PIN
    C2->>C2: emit OTEL tamper
  else graceful C1 teardown
    C1->>C2: GRACEFUL + old PIN
    C1--xC2: close
    C2->>C2: no lock
  else whole pod delete
    Note over C1,C2: both containers die · C2 may not finish classify
    Note over C1,C2: controller recreate → fresh UDS + PIN
  end
```

Artifacts: `out-kind/verify.txt`, `out-kind/witness.txt`, `out-kind/oom-*.txt` / `oom-witness.json`
