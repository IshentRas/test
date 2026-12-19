# High-Assurance AI Coding Workspace Architecture

## Overview
This architecture enforces **AI egress provenance**, **tamper detection**, and **Kerberos principal filtering** inside Coder workspaces on Kubernetes/OpenShift without requiring `privileged` pods, `CAP_BPF`, or `CAP_NET_ADMIN`.

---

## Architecture Diagram

```mermaid
flowchart TB
    TF["Coder Terraform Template<br/>Labels pod: <b>security-tier=restricted-agent</b>"]

    subgraph POD["Workspace Pod (Shared netns / IPC)"]
        direction LR

        subgraph C1["C1: coder-workspace (User UID)"]
            direction TB
            GATE["PID 1: gate<br/>(root:root, 0711, PR_SET_DUMPABLE=0)"]
            AGENTSH["agentsh (proxy mode)<br/>Bound to :18080"]
            KINIT["kinit / k5start<br/>(krb5.conf → :8888 TCP)"]

            GATE -->|"Starts at boot"| AGENTSH
        end

        subgraph C2["C2: daemon Sidecar (Diff UID, Same Group)"]
            direction TB
            DAEMON["daemon<br/>• Holds Projected SA Token (JWT)<br/>• Monitors gate UDS EOF<br/>• Verifies gate ancestry<br/>• Local KDC forwarder (:8888)<br/>• No static keys in C1"]
        end

        GATE <==>|"UDS (1): Heartbeat / Ancestry<br/>(Fail-closed on EOF)"| DAEMON
        AGENTSH -->|"Anthropic / LLM traffic"| DAEMON
        KINIT -->|"TCP :8888"| DAEMON
    end

    NP["NetworkPolicy (security-tier=restricted-agent)<br/><b>DENY</b> TCP/UDP :88 (Direct KDC) & direct internet<br/><b>ALLOW</b> CoreDNS (:53), kdc-relay (:8888), AI Proxy (:443)"]

    subgraph OOP["Out-of-Pod Services"]
        direction TB
        KDCRELAY["<b>kdc-relay (:8888 / HTTPS)</b><br/>1. Verify JWT → allowed user<br/>2. Parse AS-REQ ASN.1 cname<br/>3. Mismatch? DROP + OTEL log"]
        AIPROXY["<b>External AI Proxy (:443)</b><br/>1. Verify JWT + WORKSPACE_ID<br/>2. Pull user key into memory"]
        WITNESS["<b>K8s witness (read-only RBAC)</b><br/>On UDS EOF: check Pod Events<br/>(OOMKilled vs USER_TAMPER)"]
    end

    REAL_KDC["Real KDC (:88)"]
    LLM_API["LLM API (Anthropic)"]

    TF -.-> POD
    C1 -.->|"Direct :88 / Internet"| NP
    NP -.->|"Dropped at veth"| DROP(["BLOCKED"])

    DAEMON -->|"HTTPS / mTLS + JWT"| KDCRELAY
    DAEMON -->|"HTTPS / mTLS + JWT"| AIPROXY
    DAEMON -.->|"On unexpected EOF"| WITNESS

    KDCRELAY -->|"Match only"| REAL_KDC
    AIPROXY --> LLM_API
```

How Each Layer Works
 * Scoped Rollout (NetworkPolicy + Terraform Label)
   * Coder Terraform tags restricted workspaces with security-tier: restricted-agent.
   * A single NetworkPolicy (or CiliumNetworkPolicy) applies only to pods carrying that label, denying direct TCP/UDP port 88 and direct internet egress while leaving unrestricted workspaces untouched.
 * Tamper-Resistant Process Pair (C1 gate + C2 daemon)
   * gate runs as PID 1 in C1 (root:root, 0711, PR_SET_DUMPABLE=0), blocking same-UID SIGKILL (kill -9) and /proc/1/mem inspection.
   * daemon runs in C2 under a separate UID (same Unix group) and listens on a shared Unix Domain Socket (UDS).
   * Any abrupt io.EOF without a graceful shutdown frame triggers a fail-closed lock and alerts the out-of-pod witness, which checks pod Events to distinguish genuine OOMKilled / teardown events from USER_TAMPER.
 * Zero Static Keys & AI Traffic Provenance (agentsh → External AI Proxy)
   * gate starts the trusted agentsh server on 127.0.0.1:18080 at boot so users cannot hijack the default port with a rogue instance.
   * agentsh exec / wrap explicitly pass --server 127.0.0.1:18080; daemon checks with gate to confirm provenance belongs to the trusted agentsh process tree.
   * C1 never holds static API keys. daemon authenticates to the External AI Proxy using the pod's Projected ServiceAccount Token (JWT) and WORKSPACE_ID; the proxy injects the user's key from memory.
 * Unbypassable Kerberos Principal Filtering (kinit → kdc-relay)
   * Because KRB5_CONFIG can override /etc/krb5.conf, direct TCP/UDP port 88 egress is blocked at the NetworkPolicy layer.
   * C1's krb5.conf points to C2 (127.0.0.1:8888), which forwards the bytes with the pod's Projected SA Token to the out-of-pod kdc-relay.
   * kdc-relay verifies the JWT, parses the plaintext ASN.1 cname in the Kerberos AS-REQ, and only forwards to the real KDC on port 88 when the principal matches the authorized workspace user.
 * Laptop Tunnel Lockdown (coder ssh)
   * Disabling coder ssh and port forwarding (CODER_BROWSER_ONLY=true / CODER_AGENT_BLOCK_*) prevents local laptop agents from pulling restricted files or tunneling traffic via ssh -R.

# Kerberos principal filter — Kind lab (full logic)

**Status:** proven on Kind `krb5-filter` (2026-12-19).  
**Scope of this lab:** Kerberos TGT path only. Not gate PID1, AI proxy, UDS witness, or `coder ssh` lockdown.

Reproduce: `./scripts/run-kind.sh`  
Teardown: `kind delete cluster --name krb5-filter`

---

## 1. Problem this lab proves

A workspace user can own two Kerberos accounts, e.g. `bob@LAB.LOCAL` and `bob_permitted@LAB.LOCAL`.

| Control | Stops `kinit bob`? |
|---------|-------------------|
| `krb5.conf` `default_principal` | No — only a default |
| Hide `bob` keytab | Yes, but only if the secret never enters the pod |
| **This lab** | Yes — even if **both** keytabs are in C1 |

The relay allows a TGT request only when:

```text
AS-REQ cname@realm  ==  principal bound to this workspace ServiceAccount
```

Lab bind:

```text
SA  krb5-filter/workspace-c2  →  bob_permitted@LAB.LOCAL
```

---

## 2. Why two hops (C2 `:8888` + out-of-pod relay)

`KRB5_CONFIG` can override `/etc/krb5.conf`. If C1 can dial the real KDC on TCP/UDP **88**, the agent skips the filter.

So:

1. Workspace `krb5.conf` points at **`127.0.0.1:8888`** (C2 in the same pod netns).
2. NetworkPolicy on `security-tier=restricted-agent` **denies egress to :88**.
3. Only C2 may talk to **kdc-relay :8888**, and the relay talks to KDC :88.

Kind’s default CNI (`kindnet`) does **not** enforce NetworkPolicy. This lab installs **Calico**.

No `privileged`, `CAP_BPF`, or `CAP_NET_ADMIN` on the workspace pod.

---

## 3. Topology

```mermaid
flowchart LR
  subgraph WS["workspace pod  security-tier=restricted-agent"]
    C1["C1 uid 1000<br/>kinit + krb5.conf → 127.0.0.1:8888<br/>keytabs: bob + bob_permitted"]
    C2["C2 uid 1001<br/>listen 127.0.0.1:8888<br/>SA workspace-c2 JWT"]
    C1 -->|"Kerberos TCP frames"| C2
  end

  NP["NetworkPolicy<br/>allow DNS + relay:8888<br/>deny :88"]
  RELAY["kdc-relay Go<br/>TokenReview + AS-REQ cname"]
  KDC["MIT KDC<br/>bob, bob_permitted<br/>:88"]

  C2 -->|"JWT frame then Kerberos"| RELAY
  RELAY -->|"only if cname allowed"| KDC
  WS -.-> NP
```

Out of lab (architecture only): Coder Terraform label, gate dumpable=0, AI proxy, witness.

---

## 4. Components

| Piece | Where | Role |
|-------|--------|------|
| Kind cluster | `kind.yaml` | `disableDefaultCNI`, pod CIDR `192.168.0.0/16` |
| Calico | applied by `run-kind.sh` | Makes NetworkPolicy real |
| Image `krb5-filter:lab` | `Dockerfile` | Ubuntu + MIT krb5 + Go relay binary + C2 Python forwarder |
| KDC | pod `kdc` | Realm `LAB.LOCAL`; principals `bob`, `bob_permitted`; keytabs on `/shared` |
| kdc-relay | pod `kdc-relay`, SA `kdc-relay` | Out-of-pod filter; ClusterRole `system:auth-delegator` for TokenReview |
| Workspace | pod `workspace` | C1 + C2, SA `workspace-c2`, NP label |
| Allow map | env `ALLOW_MAP` | `krb5-filter/workspace-c2=bob_permitted@LAB.LOCAL` |

C1 and C2 share the pod network namespace, so C1’s `kinit` to `127.0.0.1:8888` hits C2. Localhost is not subject to the egress NetworkPolicy.

---

## 5. End-to-end request path

### 5.1 C1 `kinit`

Default config (`ConfigMap krb5-client`):

```ini
[libdefaults]
  default_realm = LAB.LOCAL
  udp_preference_limit = 1          # TCP only
[realms]
  LAB.LOCAL = {
    kdc = 127.0.0.1:8888
  }
```

`kinit -kt /keytabs/<name>.keytab <principal>` sends a Kerberos **AS-REQ** (APPLICATION 10, first byte `0x6a`).  
`cname` and `realm` in the AS-REQ body are **plaintext**. The relay does not decrypt the request.

Preauth usually means **two** AS-REQs on the same TCP session. The relay checks **every** AS-REQ, not only the first.

### 5.2 C2 forwarder (`c2_forwarder.py`)

Still Python in this lab (only the relay was ported to Go).

On each accept from localhost:

1. Read projected SA token from `/var/run/secrets/kubernetes.io/serviceaccount/token`.
2. Dial `kdc-relay.krb5-filter.svc:8888`.
3. Send **one lab framing prefix**: 4-byte big-endian length + JWT bytes.  
   This prefix is **not** Kerberos; it is how C2 authenticates the workspace to the relay.
4. Then copy Kerberos TCP frames both ways (same 4-byte length prefix MIT krb5 uses).

C2 does **not** inspect `cname`. Filtering is only on the relay.

### 5.3 Go relay (`kdc-relay/main.go`)

Per connection:

1. Read JWT frame.
2. `POST` TokenReview to the apiserver using the relay’s own SA token.  
   Username must be `system:serviceaccount:<ns>:<sa>`.
3. Look up `ALLOW_MAP["<ns>/<sa>"]`. Missing → drop.
4. Read first Kerberos frame. If it is an AS-REQ, unmarshal with `gokrb5` `messages.ASReq`.
5. Build `cname@realm` from `ReqBody.CName.PrincipalNameString()` + `ReqBody.Realm`.
6. If `got != allowed` → log `DENY principal mismatch` and close. **Do not** open KDC :88.
7. If match → dial KDC :88, forward frames, still checking later AS-REQs on that session.

Non-AS-REQ frames (first byte ≠ `0x6a`) are forwarded without a name check. This lab’s `kinit` path is AS-REQ.

### 5.4 What “compare cname@realm to the principal bound to the JWT/SA” means

The JWT does **not** contain `bob_permitted`. It only proves **which ServiceAccount** is calling.

| Source | Value in this lab |
|--------|-------------------|
| TokenReview | `system:serviceaccount:krb5-filter:workspace-c2` |
| Allow map | that SA → `bob_permitted@LAB.LOCAL` |
| AS-REQ | `kinit` requested name, e.g. `bob@LAB.LOCAL` |

Allow only when requested name equals the SA’s bound name.

That is why both keytabs are mounted in C1: possession of `bob.keytab` is not enough if the relay drops `cname=bob@LAB.LOCAL`.

---

## 6. NetworkPolicy

Selector: pods with `security-tier=restricted-agent` (the workspace).

Egress allow:

- kube-system DNS TCP/UDP 53
- pods labeled `app=kdc-relay` TCP 8888

Everything else denied, including KDC ClusterIP **:88**.

Bypass attempts the lab covers:

- `KRB5_CONFIG` rewritten to `kdc = <KDC_IP>:88`
- raw TCP connect to `:88`

Relay and KDC are **not** selected by that policy, so the relay can still reach :88.

---

## 7. KDC bootstrap (`kdc-entrypoint.sh`)

On first start:

- `krb5_newrealm` for `LAB.LOCAL`
- `addprinc bob` / `addprinc bob_permitted`
- export `bob.keytab` and `bob_permitted.keytab`

`run-kind.sh` copies those keytabs into ConfigMap `krb5-keytabs` and mounts them read-only in C1 at `/keytabs`.

KDC listens TCP 88. Clients set `udp_preference_limit = 1`.

---

## 8. Verification matrix

`run-kind.sh` (Python relay, first proof):

| # | Action | Expect |
|---|--------|--------|
| 1 | `kinit` `bob_permitted` via default conf `:8888` | TGT; relay `ALLOW bob_permitted@LAB.LOCAL` |
| 2 | `kinit` `bob` via `:8888` | fail; relay `DENY … cname=bob@LAB.LOCAL` |
| 3 | `KRB5_CONFIG` → real KDC `:88` | fail |
| 4 | TCP probe `:88` | timeout |

Go relay retest (same cluster, relay+workspace recycled): checks 1, 2, and TCP :88 — **PASS**. Relay log:

```text
kdc-relay (go) listen :8888 -> kdc.krb5-filter.svc.cluster.local:88 map=map[krb5-filter/workspace-c2:bob_permitted@LAB.LOCAL]
ALLOW bob_permitted@LAB.LOCAL via krb5-filter/workspace-c2
DENY principal mismatch sa=krb5-filter/workspace-c2 cname="bob@LAB.LOCAL" allowed=bob_permitted@LAB.LOCAL
```

`kinit` failure text is generic (`Cannot contact any KDC`) because the relay **drops** the TCP session; it does not return a Kerberos error PDU.

---

## 9. Wire framing (lab)

```text
C2 → relay:
  [u32be len][JWT utf-8]
  [u32be len][AS-REQ]          # from kinit, possibly twice (preauth)
  ...

relay → KDC :88:
  [u32be len][AS-REQ]
  ...
```

Max frame 1 MiB. JWT is stripped before talking to the KDC.

---

## 10. File map

| Path | Purpose |
|------|---------|
| `kind.yaml` | Kind without default CNI |
| `Dockerfile` | Image: KDC userland + Go `kdc-relay` + C2 forwarder |
| `kdc-entrypoint.sh` | Realm + `bob` / `bob_permitted` |
| `kdc-relay/main.go` | **Current** relay (Go + gokrb5) |
| `kdc_relay.py` / `parse_asreq.py` | First Python relay (superseded in the image) |
| `c2_forwarder.py` | C2 localhost :8888 → relay + JWT prefix |
| `scripts/run-kind.sh` | Cluster, Calico, deploy, four checks |
| `README.md` | Short how-to |
| `LAB.md` | This document |

---

## 11. Lab vs product gaps

| Lab | Product intent |
|-----|----------------|
| Allow map is an env string | Map workspace owner / Coder user → Kerberos principal |
| C2 is a small Python pump | Same role in the daemon sidecar |
| Relay is cleartext TCP :8888 inside the cluster | HTTPS/mTLS + JWT as in the architecture |
| No TGS-REQ name policy | `kinit` only; later NFS/`kvno` may need TGS rules |
| Principals are exact `bob_permitted@LAB.LOCAL` | Could later allow a suffix such as `*_adm`, still at the relay |
| Kind + Calico | EKS/OpenShift NetworkPolicy or Cilium |

`krb5.conf` still cannot enforce the principal. The unbypassable parts are **deny :88** plus **relay compare**.
