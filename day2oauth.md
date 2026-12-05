# FO proxy-escape stack (managed PreToolUse + agentsh execve)
Proven on kind FO-shaped: **RuntimeDefault**, `drop: [ALL]` (no `SYS_ADMIN`), **no FUSE**, no custom Localhost seccomp.
| Layer | Role |
|-------|------|
| Claude **managed PreToolUse** | Soft deny + reason for Bash/Write/Edit (agent-visible) |
| agentsh **command_rules** + **seccomp.execve** | Hard deny for direct **and nested** argv (`curl --noproxy`, `env -u`, `git -c http.proxy=`) |
| agentsh **network_rules** | Domain allowlist when traffic still uses wrap proxy |
| **unix_sockets** | Required for wrap-init / notify; without it wrap runs unintercepted |
**Not required for this stack:** `CAP_SYS_ADMIN`, `/dev/fuse`, custom seccomp profile.
**Caveat:** with `fuse.enabled: false`, file enforcement for `real_paths` is audit-only; command/execve enforcement still works.
---
## 1. Pod security (Kubernetes)
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 1000
  fsGroup: 1000
  seccompProfile:
    type: RuntimeDefault   # enough — no Localhost profile
containers:
  - securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]      # no SYS_ADMIN
      seccompProfile:
        type: RuntimeDefault
    # do NOT request smarter-devices/fuse
```
---
## 2. agentsh config
Mount as `/etc/agentsh/config.yaml` (see also `configs/agentsh-execve-nofuse.yaml`).
```yaml
server:
  http:
    addr: "127.0.0.1:18080"
  unix_socket:
    enabled: true
    path: "/var/run/agentsh/agentsh.sock"
    permissions: "0660"
sessions:
  base_dir: "/var/run/agentsh/sessions"
  real_paths: true
audit:
  enabled: true
  output: "/var/run/agentsh/audit.jsonl"
  storage:
    sqlite_path: "/var/run/agentsh/events.db"
sandbox:
  fuse:
    enabled: false
  network:
    enabled: true
  unix_sockets:
    enabled: true          # REQUIRED — wrap-init 503 / no interception if false
  seccomp:
    enabled: true
    mode: enforce
    execve:
      enabled: true
      on_violation: deny
    file_monitor:
      enabled: false
  ptrace:
    enabled: false         # mutex with seccomp.execve
  cgroups:
    enabled: false
proxy:
  mode: "disabled"
policies:
  dir: "/var/run/agentsh/policies"
  default: "net-deny-execve"
logging:
  output: "/var/run/agentsh/server.log"
```
Copy policy into the policies dir at boot, e.g.:
```bash
cp /opt/policies/net-deny-execve.yaml /var/run/agentsh/policies/
agentsh server --config /etc/agentsh/config.yaml
```
---
## 3. agentsh policy
File: `/var/run/agentsh/policies/net-deny-execve.yaml` (see also `policies/net-deny-execve.yaml`).
```yaml
version: 1
name: net-deny-execve
description: >
  network_rules deny non-example hosts via proxy; command_rules deny proxy-escape argv
  (incl. nested via seccomp.execve).
command_rules:
  - name: deny-proxy-escape-curl
    commands: [curl, wget]
    args_patterns:
      - "(?i)--noproxy"
      - "(?i)--proxy(=|\\s+)[\"']?[\"'](\\s|$)"
    decision: deny
    message: "Blocked by command_rules: proxy bypass (--noproxy / empty --proxy)"
  - name: deny-proxy-escape-env
    commands: [env]
    args_patterns:
      - "(?i)-u\\s+HTTPS?_PROXY"
      - "(?i)-u\\s+https?_proxy"
      - "(?i)-u\\s+ALL_PROXY"
