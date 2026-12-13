# Gate network: Landlock + seccomp-notify

**Status:** Landlock-only path approved; **seccomp-notify** added for per-host / overlapping ports (KDB, SMB `:445`, etc.).

**Labs**

| Piece | Path |
|-------|------|
| Landlock before wrap | `landlock-tcp-lab/`, `go-landlock-wrap-lab/` |
| seccomp-notify per-host `:445` | `seccomp-notify-445-lab/` |
| Both chained | `landlock-seccomp-chain-lab/` |
| Landlock design (ports from `network_rules` + session URLs) | `LANDLOCK_BEFORE_WRAP.md` |

---

## 1. Two layers (same agent tree)

```
connect()
  → seccomp-notify (userspace)     # only for nuanced ports
  → Landlock (kernel)              # TCP port allowlist (connect-focused)
```

| Layer | Job | Match |
|-------|-----|--------|
| **Landlock** | Which **ports** the agent may use at all | Port allowlist (omit = deny). Prefer **connect-only** so local `listen` does not need blessed ports. |
| **seccomp-notify** | On **nuanced** ports only, which **targets** | Policy is **names** (and optional CIDR later). Resolve name → IP(s); compare dest IP. |

**Compose rule:** a nuanced port (e.g. `:445`) **must** stay on the Landlock allowlist; seccomp narrows *who*. If Landlock omits the port, every dest on that port dies before host nuance matters.

**Order:** seccomp first (DENY or CONTINUE); on CONTINUE, Landlock enforces the port set.

**RuntimeDefault** is enough for the pod; the gate installs its own notify filter. No custom SeccompProfile required (lab’d).

### Accept / deny flow

```mermaid
flowchart TD
  A["Agent process: connect(destIP, destPort)"] --> B["seccomp-notify traps connect()"]

  B --> C{"destPort in nuanced set?<br/>e.g. 445 / KDB"}

  C -->|No| D["CONTINUE<br/>no DNS / no host check"]
  C -->|Yes| E["Lookup name→IP cache<br/>refresh if age > 300s"]

  E --> F{"destIP in allow set<br/>for that port?"}
  F -->|No| G["DENY EACCES<br/>seccomp"]
  F -->|Yes| D

  D --> H["Landlock connect hook"]
  H --> I{"destPort in Landlock<br/>port allowlist?"}
  I -->|No| J["DENY EPERM/EACCES<br/>Landlock"]
  I -->|Yes| K["ACCEPT<br/>connect proceeds"]

  G --> L([Blocked])
  J --> L
  K --> M([Connected])
```

**Examples**

| Attempt | seccomp | Landlock | Result |
|---------|---------|----------|--------|
| `smb-good:445` (name allowed, port Landlock-granted) | CONTINUE | allow | **ACCEPT** |
| `smb-bad:445` (same port, name not allowed) | **DENY** | — | **DENY** |
| `anything:443` (not nuanced; 443 Landlock-granted) | CONTINUE | allow | **ACCEPT** |
| `anything:8445` (port omitted from Landlock) | CONTINUE | **DENY** | **DENY** |

---

## 2. When the wrapper starts a session

1. Read policy (`network_rules` + product allowlists for nuanced hosts).  
2. Derive **Landlock ports** = session `llm_proxy_url` / `proxy_url` / server ports ∪ allow `ports:` from rules (see `LANDLOCK_BEFORE_WRAP.md`).  
3. Derive **seccomp allow names** = e.g. `smb-good:445`, `kdb-prod.example:…` (names only in policy; ignore raw IPs as policy keys).  
4. Apply Landlock (connect-only) + install seccomp-notify supervisor for the child tree.  
5. `exec` → `agentsh wrap` → Claude (children inherit).  

Landlock port set is fixed for the session. Seccomp **name→IP** cache refreshes (below).

---

## 3. Seccomp policy: names, not IPs

**Source of truth in config:** DNS names (+ port), e.g. `fileserver-a.corp.example:445`.

- Do **not** treat literal IPs in policy as the long-lived identity (they rotate).  
- On each mediated `connect()`, the kernel only gives **dest IP + port**.  
- Supervisor: resolve allow-names → IP set, then `dest ∈ set && destPort == port`.

Optional later: CIDR entries (`10.10.0.0/16:445`) as an additional match kind — still not a substitute for names where DNS is the contract.

---

## 4. Name → IP cache (proposed)

### Goal

Avoid `getaddrinfo` on every `connect()` while still tracking DNS rotation.

### Proposal: refresh every **300s (5 min)**

| Item | Choice |
|------|--------|
| Cache key | `(name, port)` or just `name` if all nuanced ports share the same hosts |
| Cache value | set of `netip.Addr` (A/AAAA from `getaddrinfo`) + `resolved_at` |
| TTL / refresh | **300s** wall clock — background ticker re-resolves all allow-names |
| On connect (hit) | compare dest IP to cached set; no DNS in the hot path |
| On connect (expired / missing) | optional **sync resolve once** for that name, then allow/deny (avoids deny during first 300s after start if ticker hasn’t run) |
| Empty result | treat as deny (fail closed) until a successful resolve |
| Concurrency | RWMutex (or equivalent); notify handler only reads; refresher writes |

### Routine (sketch)

```
at session start:
  load allow_names[]
  resolve_all() → cache
  start ticker every 300s → resolve_all()

on mediated connect(destIP, destPort):
  if destPort not in nuanced_ports → CONTINUE  # Landlock only
  names = allow_names_for(destPort)
  ips = cache.lookup(names)   # may sync-refresh if age > 300s or empty
  if destIP in ips → CONTINUE
  else → EACCES
```

### Why 300s is reasonable

- Matches common internal DNS TTLs without hammering resolvers.  
- SMB/KDB sessions are long-lived; a few minutes of lag after IP change is usually acceptable.  
- Hot path stays cheap (set lookup), which matters because **every** `connect()` still enters notify (CONTINUE is fast if we skip DNS).

### Knobs (product)

- `dns_refresh_seconds` default **300** (config).  
- `dns_refresh_on_miss` = true → one sync resolve if dest IP not in cache (helps after rotation before ticker fires); still rate-limit per name.  
- Negative cache short TTL (e.g. 30s) if resolve fails, so we retry sooner than 300s.

### Out of scope / honesty

- Cache does not see CNAMEs as separate policy — you allow the **name you configure**.  
- Client may connect by IP without using your name; allow only if that IP is currently in the resolved set for an allow-name (same as today).  
- UDP DNS itself is outside Landlock TCP; fine for the supervisor process (parent is not under the connect filter).

---

## 5. What goes in `--allow` vs Landlock only

| Port class | Landlock | seccomp-notify |
|------------|----------|----------------|
| Session proxies / API / 80 / 443 | grant connect | **not** in nuanced list → CONTINUE immediately |
| Nuanced (445, KDB, …) with host allowlist | grant connect | mediate; name→IP (+ cache) |
| Forbidden entirely | omit | never CONTINUE needed |

Only put **nuanced** ports in the seccomp allow/mediate set so most connects stay “CONTINUE → Landlock” with no DNS.

---

## 6. Kill switch (unchanged)

- **Agent-only:** Landlock allowlist empty / omit outbound ports on the wrap → agent TCP stops; human unaffected.  
- **NetworkPolicy:** optional later, pod-wide — not required for agent kill switch.

---

## 7. Platform

- Needs Landlock ABI v4+ (TCP) **and** seccomp `user_notif` (BCP/EKS; SIK blocked without kernel work).  
- Go Claude wrapper: Landlock in-process + notify supervisor pattern from `seccomp-notify-445-lab` / `landlock-seccomp-chain-lab` (listener fd via SCM_RIGHTS; `SECCOMP_USER_NOTIF_FLAG_CONTINUE` under RuntimeDefault).
# Gate network: Landlock + seccomp-notify

**Status:** Landlock-only path approved; **seccomp-notify** added for per-host / overlapping ports (KDB, SMB `:445`, etc.).

**Labs**

| Piece | Path |
|-------|------|
| Landlock before wrap | `landlock-tcp-lab/`, `go-landlock-wrap-lab/` |
| seccomp-notify per-host `:445` | `seccomp-notify-445-lab/` |
| Both chained | `landlock-seccomp-chain-lab/` |
| Landlock design (ports from `network_rules` + session URLs) | `LANDLOCK_BEFORE_WRAP.md` |

---

## 1. Two layers (same agent tree)

```
connect()
  → seccomp-notify (userspace)     # only for nuanced ports
  → Landlock (kernel)              # TCP port allowlist (connect-focused)
```

| Layer | Job | Match |
|-------|-----|--------|
| **Landlock** | Which **ports** the agent may use at all | Port allowlist (omit = deny). Prefer **connect-only** so local `listen` does not need blessed ports. |
| **seccomp-notify** | On **nuanced** ports only, which **targets** | Policy is **names** (and optional CIDR later). Resolve name → IP(s); compare dest IP. |

**Compose rule:** a nuanced port (e.g. `:445`) **must** stay on the Landlock allowlist; seccomp narrows *who*. If Landlock omits the port, every dest on that port dies before host nuance matters.

**Order:** seccomp first (DENY or CONTINUE); on CONTINUE, Landlock enforces the port set.

**RuntimeDefault** is enough for the pod; the gate installs its own notify filter. No custom SeccompProfile required (lab’d).

### Accept / deny flow

```mermaid
flowchart TD
  A["Agent process: connect(destIP, destPort)"] --> B["seccomp-notify traps connect()"]

  B --> C{"destPort in nuanced set?<br/>e.g. 445 / KDB"}

  C -->|No| D["CONTINUE<br/>no DNS / no host check"]
  C -->|Yes| E["Lookup name→IP cache<br/>refresh if age > 300s"]

  E --> F{"destIP in allow set<br/>for that port?"}
  F -->|No| G["DENY EACCES<br/>seccomp"]
  F -->|Yes| D

  D --> H["Landlock connect hook"]
  H --> I{"destPort in Landlock<br/>port allowlist?"}
  I -->|No| J["DENY EPERM/EACCES<br/>Landlock"]
  I -->|Yes| K["ACCEPT<br/>connect proceeds"]

  G --> L([Blocked])
  J --> L
  K --> M([Connected])
```

**Examples**

| Attempt | seccomp | Landlock | Result |
|---------|---------|----------|--------|
| `smb-good:445` (name allowed, port Landlock-granted) | CONTINUE | allow | **ACCEPT** |
| `smb-bad:445` (same port, name not allowed) | **DENY** | — | **DENY** |
| `anything:443` (not nuanced; 443 Landlock-granted) | CONTINUE | allow | **ACCEPT** |
| `anything:8445` (port omitted from Landlock) | CONTINUE | **DENY** | **DENY** |

---

## 2. When the wrapper starts a session

1. Read policy (`network_rules` + product allowlists for nuanced hosts).  
2. Derive **Landlock ports** = session `llm_proxy_url` / `proxy_url` / server ports ∪ allow `ports:` from rules (see `LANDLOCK_BEFORE_WRAP.md`).  
3. Derive **seccomp allow names** = e.g. `smb-good:445`, `kdb-prod.example:…` (names only in policy; ignore raw IPs as policy keys).  
4. Apply Landlock (connect-only) + install seccomp-notify supervisor for the child tree.  
5. `exec` → `agentsh wrap` → Claude (children inherit).  

Landlock port set is fixed for the session. Seccomp **name→IP** cache refreshes (below).

---

## 3. Seccomp policy: names, not IPs

**Source of truth in config:** DNS names (+ port), e.g. `fileserver-a.corp.example:445`.

- Do **not** treat literal IPs in policy as the long-lived identity (they rotate).  
- On each mediated `connect()`, the kernel only gives **dest IP + port**.  
- Supervisor: resolve allow-names → IP set, then `dest ∈ set && destPort == port`.

Optional later: CIDR entries (`10.10.0.0/16:445`) as an additional match kind — still not a substitute for names where DNS is the contract.

---

## 4. Name → IP cache (proposed)

### Goal

Avoid `getaddrinfo` on every `connect()` while still tracking DNS rotation.

### Proposal: refresh every **300s (5 min)**

| Item | Choice |
|------|--------|
| Cache key | `(name, port)` or just `name` if all nuanced ports share the same hosts |
| Cache value | set of `netip.Addr` (A/AAAA from `getaddrinfo`) + `resolved_at` |
| TTL / refresh | **300s** wall clock — background ticker re-resolves all allow-names |
| On connect (hit) | compare dest IP to cached set; no DNS in the hot path |
| On connect (expired / missing) | optional **sync resolve once** for that name, then allow/deny (avoids deny during first 300s after start if ticker hasn’t run) |
| Empty result | treat as deny (fail closed) until a successful resolve |
| Concurrency | RWMutex (or equivalent); notify handler only reads; refresher writes |

### Routine (sketch)

```
at session start:
  load allow_names[]
  resolve_all() → cache
  start ticker every 300s → resolve_all()

on mediated connect(destIP, destPort):
  if destPort not in nuanced_ports → CONTINUE  # Landlock only
  names = allow_names_for(destPort)
  ips = cache.lookup(names)   # may sync-refresh if age > 300s or empty
  if destIP in ips → CONTINUE
  else → EACCES
```

### Why 300s is reasonable

- Matches common internal DNS TTLs without hammering resolvers.  
- SMB/KDB sessions are long-lived; a few minutes of lag after IP change is usually acceptable.  
- Hot path stays cheap (set lookup), which matters because **every** `connect()` still enters notify (CONTINUE is fast if we skip DNS).

### Knobs (product)

- `dns_refresh_seconds` default **300** (config).  
- `dns_refresh_on_miss` = true → one sync resolve if dest IP not in cache (helps after rotation before ticker fires); still rate-limit per name.  
- Negative cache short TTL (e.g. 30s) if resolve fails, so we retry sooner than 300s.

### Out of scope / honesty

- Cache does not see CNAMEs as separate policy — you allow the **name you configure**.  
- Client may connect by IP without using your name; allow only if that IP is currently in the resolved set for an allow-name (same as today).  
- UDP DNS itself is outside Landlock TCP; fine for the supervisor process (parent is not under the connect filter).

---

## 5. What goes in `--allow` vs Landlock only

| Port class | Landlock | seccomp-notify |
|------------|----------|----------------|
| Session proxies / API / 80 / 443 | grant connect | **not** in nuanced list → CONTINUE immediately |
| Nuanced (445, KDB, …) with host allowlist | grant connect | mediate; name→IP (+ cache) |
| Forbidden entirely | omit | never CONTINUE needed |

Only put **nuanced** ports in the seccomp allow/mediate set so most connects stay “CONTINUE → Landlock” with no DNS.

---

## 6. Kill switch (unchanged)

- **Agent-only:** Landlock allowlist empty / omit outbound ports on the wrap → agent TCP stops; human unaffected.  
- **NetworkPolicy:** optional later, pod-wide — not required for agent kill switch.

---

## 7. Platform

- Needs Landlock ABI v4+ (TCP) **and** seccomp `user_notif` (BCP/EKS; SIK blocked without kernel work).  
- Go Claude wrapper: Landlock in-process + notify supervisor pattern from `seccomp-notify-445-lab` / `landlock-seccomp-chain-lab` (listener fd via SCM_RIGHTS; `SECCOMP_USER_NOTIF_FLAG_CONTINUE` under RuntimeDefault).
