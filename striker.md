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

