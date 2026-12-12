# Landlock before `agentsh wrap` (Landlock-only focus)

**Goal:** When the Claude wrapper starts a session, apply a **Landlock TCP port allowlist** to the agent process tree **before** `agentsh wrap`, so raw TCP (e.g. SMB `:445`) is blocked even though agentsh `network_rules` only enforce **HTTP via the session proxy**.

**Scope (agreed direction):** Landlock only for now (port allow / omit). Per-host / CIDR on the same port is out of scope here.

**Lab proof:** `landlock-tcp-lab/` — Landlock trampoline → wrap → `:445` blocked; allowed proxy ports still connect.

---

## 1. Why this sits in the Claude wrapper

| Layer | What it does today | Gap |
|--------|-------------------|-----|
| agentsh `network_rules` | Domain/CIDR checks on traffic that uses the **session HTTP(S) proxy** | Raw `connect()` (SMB, KDB, custom TCP) bypasses it |
| Landlock (kernel) | Allowlist of **TCP ports** for `connect`/`bind` after `restrict_self` | Port-only (no host/CIDR) — acceptable for this phase |
| Human shell | Not under wrap / not under Landlock trampoline | Unchanged — can still use `:445` if needed |

Landlock must be applied to the **agent tree**, not the whole pod. The natural place is the **Claude wrapper** that already owns session create → env → `agentsh wrap --session … -- claude …`.

---

## 2. Launch sequence (session lifetime)

Assumption: **one Landlock policy per session**, computed once when the wrapper starts that session, then held for the whole agent tree until the session ends.

```
Claude wrapper (per session start)
  │
  ├─ 1. Create / select agentsh session (policy name, workspace)
  ├─ 2. Read policy file (network_rules) + session listen ports
  ├─ 3. Derive Landlock TCP port allowlist
  ├─ 4. exec landlock trampoline with that allowlist
  │       └─ landlock_restrict_self (ports…)
  │            └─ agentsh wrap --session <id> -- …
  │                 └─ claude (+ MCP grandchildren inherit Landlock)
  └─ 5. Session end → process tree exits → Landlock goes away with it
```

**Important properties**

- Landlock is applied **once** before wrap; it is **not** re-read on every tool call.
- Inheritance: children/grandchildren of the trampoline keep the same rules (MCP under wrap included).
- Human terminals / unwrapped processes are **outside** this tree → not Landlock-restricted (agent kill switch without killing the human).
- Changing `network_rules` mid-flight does **not** affect an already-restricted tree; a **new session** (or wrapper restart) is required to pick up policy changes.

---

## 3. Where to read `network_rules`

Typical layout in this lab:

- Policy YAML under the session policies dir (e.g. `/var/run/agentsh/policies/<name>.yaml`)
- Session JSON from `POST /api/v1/sessions` / `GET …/sessions/<id>` includes at least:
  - `llm_proxy_url` → local TCP port (must stay allowed)
  - `proxy_url` → local TCP port for `HTTP_PROXY` / `network_rules` path (must stay allowed)
- Control plane: `AGENTSH_SERVER` (often `http://127.0.0.1:18080`) → port **18080** (or whatever is configured) must stay allowed

Wrapper should treat the **policy file bound to that session** as source of truth for “which outbound ports we intend the agent to use,” then **union** with session-dynamic ports.

Example `network_rules` shape (from proxy-escape / lab policies):

```yaml
network_rules:
  - name: allow-example
    domains: ["example.com"]
    ports: [443, 80]
    decision: allow
  - name: allow-dns
    ports: [53]
    decision: allow
  - name: default-deny-net
    domains: ["*"]
    decision: deny
```

Note: agentsh still only enforces domain/CIDR on the **proxy** path. The wrapper uses the same file as a **hint to build a Landlock port set** for raw TCP.

---

## 4. Deriving the Landlock allowlist

Landlock is an **allowlist** (default deny for handled TCP connect/bind once restricted). Pseudologic at session start:

```
ports = empty set

# A. Always allow session plumbing (from session API / env)
ports += port_of(session.llm_proxy_url)
ports += port_of(session.proxy_url)
ports += port_of(AGENTSH_SERVER)          # e.g. 18080
# optional: localhost MCP / helper ports the wrapper knows about

# B. From network_rules — only decision: allow entries that list ports
for rule in policy.network_rules:
  if rule.decision == allow and rule.ports:
    ports += rule.ports

# C. Hardening defaults (product choice)
# - Do NOT add 445 / KDB ports unless explicitly present in allow rules
# - Domains/CIDRs in network_rules do NOT become Landlock rules (port-only)
# - UDP is outside Landlock net (e.g. DNS UDP still works unless you add other controls)

# D. Fail closed if Landlock unavailable (SIK / old kernel)
if landlock_net_unsupported:
  refuse to start agent session (or explicit insecure override)
```

### Mapping caveats (be explicit in the product)

| `network_rules` field | Landlock meaning |
|------------------------|------------------|
| `ports: [443, 80]` on an allow rule | Grant TCP **443** and **80** to **any** destination |
| `domains: […]` / `cidrs: […]` | **Ignored** by Landlock (HTTP proxy still uses them via agentsh) |
| Deny rules | No Landlock “deny port” — omission from the allowlist is the deny |
| Overlapping KDB/SMB hosts on `:445` | **Cannot** split hostA vs hostB with Landlock alone |

So: reading `network_rules` is an **opportunity to align** the agent’s raw TCP surface with ports already declared for HTTP, plus session proxy ports — not a full re-implementation of domain/CIDR policy in the kernel.

---

## 4b. How to find ports from `llm_proxy_url` / `proxy_url`

They come from the **session object** after create (or GET session), not from `network_rules`. Ports are **ephemeral per session** — read them at wrapper launch.

```http
POST /api/v1/sessions   →  { "id", "llm_proxy_url", "proxy_url", ... }
GET  /api/v1/sessions/<id>
```

Examples (from `proxy-clients` lab):

| Field | Example | Role |
|-------|---------|------|
| `llm_proxy_url` | `http://127.0.0.1:35705` | Embedded LLM + `/svc/*` |
| `proxy_url` | `http://127.0.0.1:46319` | Session `HTTP(S)_PROXY` / `network_rules` path |
| `AGENTSH_SERVER` | `http://127.0.0.1:18080` | Control API (env / config) |

Parse with `net/url` (do not hardcode):

```go
func PortFromURL(raw string) (uint16, error) {
    u, err := url.Parse(raw)
    if err != nil {
        return 0, err
    }
    if p := u.Port(); p != "" {
        n, err := strconv.ParseUint(p, 10, 16)
        return uint16(n), err
    }
    switch u.Scheme {
    case "https":
        return 443, nil
    case "http":
        return 80, nil
    default:
        return 0, fmt.Errorf("no port in %q", raw)
    }
}

allowlist = PortFromURL(session.LLMProxyURL)
         ∪ PortFromURL(session.ProxyURL)
         ∪ PortFromURL(os.Getenv("AGENTSH_SERVER"))
         ∪ ports from network_rules allow entries
```

Without the llm + net proxy ports in the Landlock allowlist, the agent cannot reach its own relays even if `:80`/`:443` are allowed.

Shareable Go stand-in: `go-landlock-wrap-lab/` (`internal/ports`, `cmd/landlock-wrap`).

---

## 5. How to put Landlock before wrap

Pattern (already prototyped):

```text
landlock_exec \
  --port 80 --port 443 --port 18080 --port <llm> --port <net> \
  -- \
  agentsh wrap --session <id> --server <url> -- \
  claude …
```

### `landlock_exec` is only a lab helper

`landlock_exec` (see `landlock-tcp-lab/landlock_exec.c` / `.py`) is **not** a kernel feature or an agentsh command. It is a **prototype trampoline**: apply Landlock, then `exec` the next argv. Useful to prove the matrix in kind; **not required in production**.

### Production: same thing inside the Go Claude wrapper

The Claude wrapper is a **Go binary** — it can apply Landlock **in-process**, then `syscall.Exec` into `agentsh wrap … -- claude …`. No extra `landlock_exec` binary on the image.

Flow in Go (same process that becomes wrap, or a child that only execs wrap):

1. Build `ports []uint16` from `network_rules` + session `llm_proxy_url` / `proxy_url` + agentsh server port.  
2. `unix.Prctl(unix.PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0)`  
3. Landlock syscalls (ABI v4+ net): `landlock_create_ruleset` → `landlock_add_rule` per port → `landlock_restrict_self`  
4. `syscall.Exec(agentshPath, []string{"agentsh", "wrap", "--session", id, "--", "claude", …}, env)`

Sketch:

```go
// after deriving ports from network_rules + session listen ports
if err := unix.Prctl(unix.PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0); err != nil {
    return err
}
fd, err := landlockCreateRuleset(handledNetConnect | handledNetBind)
if err != nil {
    return err // fail closed if Landlock net unsupported
}
for _, p := range ports {
    if err := landlockAddNetPort(fd, p); err != nil {
        return err
    }
}
if err := landlockRestrictSelf(fd); err != nil {
    return err
}
_ = unix.Close(fd)

return syscall.Exec(agentshPath, append([]string{"agentsh", "wrap",
    "--session", sessionID, "--server", serverURL, "--", "claude"}, claudeArgs...), os.Environ())
```

Use `golang.org/x/sys/unix` for `Prctl` / raw `Syscall`. Landlock syscall numbers are **444 / 445 / 446** on both amd64 and arm64. Claude and MCP grandchildren inherit the restriction after exec into wrap.

**Verify (same as lab):** under the Go wrapper, raw TCP `:445` fails; session proxy ports still connect; human processes outside the wrapper are unaffected.

Pod requirements:

- Kernel with Landlock ABI **v4+** (TCP net) — BCP/EKS yes; **SIK no** today.
- `RuntimeDefault` seccomp is fine (lab’d).
- No need for a custom SeccompProfile for Landlock-only.

---

## 6. Suggested wrapper responsibilities (checklist)

At **session start** (once):

1. Resolve policy path for the session’s policy name.  
2. Parse `network_rules` → collect `ports` from `decision: allow`.  
3. Fetch session → add `llm_proxy` + `proxy_url` ports; add agentsh server port.  
4. Optional deny-list overlay (product): strip `445`, etc., even if someone put them in YAML.  
5. If Landlock net unsupported → **fail closed** (log + do not launch Claude under wrap).  
6. In the **Go wrapper**: apply Landlock, then `syscall.Exec` → `agentsh wrap` → Claude (lab may use `landlock_exec` instead).  
7. Do not re-apply or relax Landlock for the life of that session.

**Kill switch (agent-only):** start a session whose derived allowlist is empty of outbound ports (or only loopback proxy ports you then also stop) — agent TCP dies; human shell unaffected. That is the Landlock-based kill switch discussed with platform; NetworkPolicy remains optional pod-wide follow-on.

---

## 7. What this does / does not solve

| Solves | Does not solve |
|--------|----------------|
| Agent raw TCP to forbidden **ports** (e.g. omit `:445`) | Per-host on the same port (`hostA:445` vs `hostB:445`) |
| Align port surface with ports listed in `network_rules` + session proxies | agentsh HTTP domain/CIDR gaps (still rely on wrap proxy for HTTP) |
| Agent-only restriction / kill switch | Pod-wide emergency (NetworkPolicy later) |
| Inheritance under wrap/MCP | Processes that never enter the wrapper trampoline |
- Loopback-oriented `network_rules`: `proxy-clients/policies/proxy-clients-lab.yaml`  
- agentsh Landlock feature gate (kernel): https://www.agentsh.org/docs/setup/#linux-kernel-features  
