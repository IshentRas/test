# High-assurance AI coding workspace

This is the composed target. It uses the process, UID, and Kerberos paths that the labs actually ran.

**Baseline:** PSA `restricted` (`RuntimeDefault`, `drop: ALL`, `runAsNonRoot`, no `hostUsers`). C1 user, gate, and agentsh share **uid 1000**. C2 is **uid 1001 / gid 1000**. No `privileged`, `CAP_BPF`, or `CAP_NET_ADMIN`.

Gate is **not** root. Same UID is the operating assumption: API keys in C1, `0600` files owned by 1000, and `kill` of non-PID1 processes are all reachable by the workspace user.

| Path | Status |
|------|--------|
| Gate PID1 + PIN + `/proc` CHECK + C2 UDS | Proven: `gate-proxy-uds` **16/16** |
| Kerberos AS-REQ filter + deny `:88` | Proven: Kind `krb5-filter` |
| Default MIT FILE TGT cache readable by uid 1000 | Proven: Docker probe, 2026-12-19 |
| Coder Terraform label, HTTPS/mTLS relay, AI proxy product, UDS witness, `coder ssh` lockdown | Architecture intent |

---

## 1. What each control actually does

| Goal | Preventative | Detective |
|------|--------------|-----------|
| LLM only through pinned `agentsh wrap` | Gate bridge `/proc` CHECK; C2 accepts FORWARD only with the gate PIN | Watchdog / UDS EOF → C2 fail-closed |
| Policy stays the workspace profile | RO ConfigMap `policies.dir` with one projected YAML | `POST` other policy → 400; write → ROFS |
| TGT only for the bound principal | NetworkPolicy deny `:88`; kdc-relay compares AS-REQ `cname@realm` to the SA allow map | Relay `DENY` log; uid 1000 read of `/tmp/krb5cc_1000` after a successful `kinit` |
| Direct internet / laptop tunnel | NetworkPolicy + disable `coder ssh` (intent) | Witness on unexpected UDS EOF (intent) |

`krb5.conf` does not enforce the principal. `PR_SET_DUMPABLE=0` does not make gate root, and it does not hide `/tmp/krb5cc_1000` from uid 1000.

---

## 2. Topology

C1 and C2 share the pod netns. They do **not** share a PID namespace (`shareProcessNamespace: false`), so `SO_PEERCRED` pid is not usable across the UDS. Auth on that socket is the gate PIN.

```mermaid
flowchart TB
  TF["Coder Terraform<br/>label security-tier=restricted-agent"]

  subgraph POD["Workspace pod · shared netns · PSA restricted"]
    subgraph C1["C1 coder-workspace · uid 1000"]
      GATE["gate = PID 1 · uid 1000<br/>PR_SET_DUMPABLE=0<br/>PIN in memory<br/>HTTP bridge + /proc CHECK"]
      AGENTSH["agentsh server :18080<br/>RO single policy"]
      CLAUDE["agentsh wrap --session intended<br/>ANTHROPIC_BASE_URL → gate bridge"]
      KINIT["kinit / k5start<br/>krb5.conf → 127.0.0.1:8888"]
      CC["FILE TGT cache<br/>/tmp/krb5cc_1000 mode 0600"]
      GATE -->|"starts after HELLO"| AGENTSH
      CLAUDE -->|"HTTP bridge"| GATE
      KINIT --> CC
    end

    subgraph C2["C2 daemon · uid 1001 · gid 1000"]
      DAEMON["UDS only · PIN HELLO/FORWARD<br/>holds projected SA JWT<br/>KDC forwarder 127.0.0.1:8888<br/>upstream secrets stay in C2"]
    end

    GATE <-->|"UDS HELLO/FORWARD + PIN<br/>EOF → fail-closed"| DAEMON
    KINIT -->|"Kerberos TCP :8888"| DAEMON
  end

  NP["NetworkPolicy security-tier=restricted-agent<br/>ALLOW DNS :53, kdc-relay :8888, AI proxy<br/>DENY KDC :88 and direct internet"]

  RELAY["kdc-relay<br/>TokenReview SA → allow map<br/>AS-REQ cname@realm must match"]
  AIPROXY["AI proxy<br/>JWT + workspace id<br/>injects user key from memory"]
  KDC["Real KDC :88"]
  LLM["LLM API"]

  TF -.-> POD
  C1 -.-> NP
  DAEMON -->|"JWT + Kerberos"| RELAY
  DAEMON -->|"JWT"| AIPROXY
  RELAY -->|"cname match only"| KDC
  AIPROXY --> LLM
```

Lab ports that matter:

| Listener | Who | Role |
|----------|-----|------|
| Gate HTTP bridge (`:18099` in `gate-proxy-uds`) | C1 gate, uid 1000 | Claude / wrap traffic. CHECK runs here. |
| agentsh `:18080` | C1 agentsh, uid 1000 | Session API. Watchdog requires this owner. |
| C2 UDS `/var/run/c2/c2.sock` mode `0660` `1001:1000` | C2 | Only PIN-authenticated HELLO/FORWARD. No TCP `:9999`. |
| `127.0.0.1:8888` | C2 | Local Kerberos hop. Localhost is outside egress NetworkPolicy. |

---

## 3. Gate is uid 1000

Kept path from the gate labs: user, gate, and agentsh are all **uid 1000**. Root separation (`hostUsers: false` + uid 0, nested `unshare`) was tried and not adopted.

Startup order:

1. Gate is PID 1.
2. `prctl(PR_SET_DUMPABLE, 0)`, then mint the PIN in memory. The PIN is never placed in environ.
3. Wait for the C2 socket, send `HELLO` with the PIN.
4. Only after HELLO succeeds, start agentsh, then Coder.

What dumpable=0 does: uid 1000 reads of `/proc/1/environ` and `/proc/1/mem` return permission denied, so the PIN stays in gate memory. Yama `ptrace_scope=0` does not undo nondumpable.

What dumpable=0 does not do:

- It does not stop uid 1000 from opening files owned by uid 1000, including `/tmp/krb5cc_1000`.
- It does not make gate a different UID.
- PID 1 `kill -9` survival in `gate-proxy-uds` was container-init kernel behaviour (`kill(2)` returned success, gate stayed alive). Do not treat that as a portable gate property.

Same-UID `connect()` to the C2 socket is possible. C2 still rejects HELLO/FORWARD without the PIN.

---

## 4. LLM path

Claude never opens the C2 socket. Only gate holds the PIN.

1. Gate listens on the localhost HTTP bridge. `ANTHROPIC_BASE_URL` points at that bridge.
2. Each request uses `Connection: close`. Gate maps the TCP 4-tuple in `/proc/net/tcp`.
3. CHECK requires a real `/usr/bin/agentsh` (`/proc/<pid>/exe`), `wrap --session intended`, and `--server` / `AGENTSH_SERVER` pinned to `http://127.0.0.1:18080`. Client headers are ignored.
4. On success, gate `FORWARD`s over the UDS with the PIN. C2 talks upstream. C1 never holds the static API key.

Policy lock is separate: `policies.dir` is a read-only ConfigMap directory projecting **one** profile. Session create cannot select `loose-lab`.

Fail-closed: uid 1000 `kill -9` of agentsh, or `:18080` owner mismatch, makes gate send `FAIL_CLOSED` on the UDS. C2 locks, the bridge returns 503, and gate `killpg`s the Coder process group. Graceful gate restart sends `GRACEFUL_SHUTDOWN`, clears the PIN, and accepts a new HELLO. The PIN is not rotated on a timer.

`gate-proxy-uds` held this under PSA restricted: unwrapped curl 403, forged wrap header 403, pinned wrap 200, raw UDS without PIN rejected, PIN scrape denied, agentsh kill → fail-closed.

---

## 5. Kerberos principal filter

A workspace user can hold two principals, for example `bob@LAB.LOCAL` and `bob_adm@LAB.LOCAL`. Both keytabs may be present in C1. Possession of `bob.keytab` is not enough if the relay drops `cname=bob@LAB.LOCAL`.

### 5.1 Why two hops

`KRB5_CONFIG` can override `/etc/krb5.conf`. If C1 can dial the real KDC on TCP/UDP 88, `kinit` skips the filter.

1. Workspace `krb5.conf` sets `kdc = 127.0.0.1:8888` and `udp_preference_limit = 1`.
2. NetworkPolicy on `security-tier=restricted-agent` denies egress to `:88`.
3. C2 accepts localhost `:8888`, prepends the projected SA JWT, and forwards to kdc-relay.
4. The relay talks to KDC `:88` only after the name check.

Kind needs Calico. kindnet does not enforce NetworkPolicy.

### 5.2 What the JWT means

The JWT does **not** contain `bob_adm`. TokenReview only proves which ServiceAccount is calling.

| Source | Lab value |
|--------|-----------|
| TokenReview | `system:serviceaccount:krb5-filter:workspace-c2` |
| Allow map | that SA → `bob_adm@LAB.LOCAL` |
| AS-REQ | requested name, e.g. `bob@LAB.LOCAL` |

Allow only when `cname@realm` equals the SA’s bound principal.

### 5.3 Relay logic

AS-REQ is APPLICATION 10, first byte `0x6a`. `cname` and `realm` are plaintext. The relay checks every AS-REQ on the session, including the preauth retry.

Non-AS-REQ frames are forwarded without a name check. This lab’s `kinit` path is AS-REQ. TGS-REQ policy is still open.

C2 does not inspect `cname`. Filtering is only on the relay. On mismatch the relay closes the TCP session and does not dial `:88`. `kinit` then reports `Cannot contact any KDC`.

Lab proof:

| Action | Result |
|--------|--------|
| `kinit bob_adm` via `:8888` | TGT; relay `ALLOW bob_adm@LAB.LOCAL` |
| `kinit bob` via `:8888` | fail; relay `DENY … cname=bob@LAB.LOCAL` |
| `KRB5_CONFIG` pointed at KDC `:88` | fail |
| TCP probe `:88` | timeout |

Reproduce: `spike-middle/krb5-principal-filter-lab/scripts/run-kind.sh`. Full lab write-up: [`spike-middle/krb5-principal-filter-lab/LAB.md`](../spike-middle/krb5-principal-filter-lab/LAB.md).

---

## 6. TGT cache after `kinit`

Default MIT `kinit` on the probe wrote:

```text
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: bob_adm@LAB.LOCAL
-rw------- 1 uid 1000  794 bytes
KRB5CCNAME unset
```

Uid 1000, including a process with dumpable=0, can `open()` that file and `klist` it. Principal and `krbtgt/LAB.LOCAL@LAB.LOCAL` are visible in the cache. Uid 1001 gets permission denied.

That makes the cache a **detective** signal for gate, because gate is also uid 1000. It is not a preventative boundary:

- The same UID can unlink or rewrite the file, set `KRB5CCNAME` to another FILE path, or use a `MEMORY:` cache.
- The read happens after the TGT exists.
- C2 at uid 1001 cannot read C1’s `0600` cache. Cache telemetry has to run as uid 1000.

KEYRING caches need `keyctl`. Docker default seccomp denied that, and default `kinit` stayed on FILE. If `keyctl` is allowed, same-UID `klist` can read a KEYRING cache too.

Relay `DENY` logs cover attempts that still hit the filter. Cache read covers a default `kinit` that obtained a TGT some other way.

---

## 7. NetworkPolicy

Selector: `security-tier=restricted-agent`.

Egress allow in the Kerberos lab: DNS TCP/UDP 53, and kdc-relay TCP 8888. Everything else denied, including KDC `:88`.

Product intent adds AI-proxy egress and denies direct internet. That broader policy was not the Kerberos lab matrix.

Relay and KDC pods are outside the workspace selector, so the relay can still reach `:88`.

---

## 8. Residual risk

| Residual | What still holds |
|----------|------------------|
| Uid 1000 kills agentsh | Watchdog → fail-closed |
| Rogue agentsh on another port | Server-pin CHECK → 403 |
| Uid 1000 opens C2 sock | No PIN → reject |
| Uid 1000 reads `/tmp/krb5cc_1000` | Expected. Gate can read it; user can also delete or relocate it |
| `KRB5CCNAME=MEMORY:…` | No FILE cache to inspect |
| Direct `:88` if NetworkPolicy is not enforced | Filter is skipped. Kind must use a CNI that enforces NP |
| TGS-REQ / `kvno` | Relay currently name-checks AS-REQ only |
| Compromised gate PID1 | Out of band. C2 still holds upstream secrets |
| Nested `--network=host` | Can dial the gate bridge; CHECK must deny unwrapped callers |

---

## 9. Product gaps

| Lab | Product intent |
|-----|----------------|
| Allow map is an env string | Map workspace owner → Kerberos principal |
| C2 Kerberos hop is a Python pump | Same role in the daemon sidecar |
| Relay is cleartext TCP `:8888` | HTTPS/mTLS + JWT |
| Gate / LLM path and Kerberos path were proven in separate labs | One pod running both |
| Witness classifies UDS EOF via Pod Events | Not in the Kerberos lab |
| `coder ssh` / port-forward lockdown | Architecture only |

Gate findings: [`spike-middle/agentsh-coder-poc/gate-sidecar-lab/FINDINGS.md`](../spike-middle/agentsh-coder-poc/gate-sidecar-lab/FINDINGS.md).  
16/16 suite: [`spike-middle/agentsh-coder-poc/gate-sidecar-lab/gate-proxy-uds/VERIFIED.md`](../spike-middle/agentsh-coder-poc/gate-sidecar-lab/gate-proxy-uds/VERIFIED.md).
