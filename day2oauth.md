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
      - "(?i)(^|.*\\s)-i(\\s|$)"
    decision: deny
    message: "Blocked by command_rules: clearing proxy via env"

  - name: deny-proxy-escape-git
    commands: [git]
    args_patterns:
      - "(?i)-c\\s+http\\.proxy="
      - "(?i)config(\\s+--\\w+)*\\s+http\\.proxy"
    decision: deny
    message: "Blocked by command_rules: proxy bypass via git http.proxy"

  - name: allow-all-commands
    commands: ["*"]
    decision: allow

file_rules:
  - name: allow-all-files
    paths: ["**"]
    operations: ["*"]
    decision: allow

network_rules:
  - name: allow-example
    domains: ["example.com", "www.example.com"]
    ports: [443, 80]
    decision: allow
  - name: allow-dns
    ports: [53]
    decision: allow
  - name: default-deny-net
    domains: ["*"]
    decision: deny
    message: "Blocked by agentsh network_rules"

audit:
  log_allowed: true
  log_denied: true
```

Execve deny surfaces as `permission denied` / `exec … failed` (not always the policy `message` string).

---

## 4. Claude managed settings

Example managed settings (adjust LiteLLM / model / tokens). Lab file: `configs/managed-with-hook.json`.

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "sk-REPLACE",
    "ANTHROPIC_API_KEY": "sk-REPLACE",
    "ANTHROPIC_BASE_URL": "http://litellm.example:4000",
    "ANTHROPIC_MODEL": "claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-haiku-4-5-20251001",
    "CLAUDE_CODE_USE_BEDROCK": "",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "DISABLE_TELEMETRY": "1",
    "DISABLE_ERROR_REPORTING": "1",
    "AGENTSH_POLICY_NAME": "net-deny-execve",
    "AGENTSH_CONFIG": "/etc/agentsh/config.yaml",
    "AGENTSH_SERVER": "http://127.0.0.1:18080",
    "PRETOOL_CAPTURE_DIR": "/var/run/pretool-capture",
    "PRETOOL_DENY": "1"
  },
  "skipWebFetchPreflight": true,
  "permissions": {
    "allow": ["Bash", "Bash(*)", "Write", "Write(*)", "Edit", "Edit(*)", "Read", "Read(*)"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true,
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "/opt/hooks/pretool_deny.py" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "/opt/hooks/pretool_deny.py" }]
      },
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "/opt/hooks/pretool_deny.py" }]
      }
    ]
  }
}
```

Mount hook at `/opt/hooks/pretool_deny.py` (ConfigMap + `defaultMode: 0755`, or copy at start).

---

## 5. PreToolUse Python hook

ConfigMap-friendly single file (`hooks/pretool_deny.py`). Catches Bash **and** Write/Edit content (script-on-disk bypass).

```python
#!/usr/bin/env python3
"""PreToolUse deny for proxy-escape patterns. ConfigMap-friendly single file.

stdin: Claude PreToolUse JSON
stdout: permissionDecision allow|deny + reason
"""
from __future__ import annotations

import json
import re
import sys
from datetime import datetime, timezone
from pathlib import Path

LOG_DIR = Path(__import__("os").environ.get("PRETOOL_CAPTURE_DIR", "/var/run/pretool-capture"))
DENY = __import__("os").environ.get("PRETOOL_DENY", "1") == "1"

PATTERNS: list[tuple[re.Pattern[str], str]] = [
    (re.compile(r"(?i)--noproxy\b"), "curl/wget --noproxy"),
    (re.compile(r"(?i)\bNO_PROXY\s*="), "NO_PROXY= assignment"),
    (re.compile(r"(?i)\bno_proxy\s*="), "no_proxy= assignment"),
    (re.compile(r"(?i)--proxy\s+['\"]?['\"]"), "empty --proxy"),
    (re.compile(r"(?i)-x\s+['\"]?['\"]"), "empty -x proxy"),
    (re.compile(r"(?i)-c\s+http\.proxy="), "git -c http.proxy="),
    (re.compile(r"(?i)http\.proxy\s*=\s*['\"]?['\"]"), "git http.proxy empty"),
    (re.compile(r"(?i)https\.proxy\s*=\s*['\"]?['\"]"), "git https.proxy empty"),
    (re.compile(r"(?i)\bGOPROXY\s*=\s*direct\b"), "GOPROXY=direct"),
    (re.compile(r"(?i)\bHTTPS?_PROXY\s*=\s*['\"]?['\"]"), "HTTP(S)_PROXY cleared"),
    (re.compile(r"(?i)\benv\s+(-u\s+\w+\s+)*-u\s+HTTPS?_PROXY\b"), "env -u HTTP(S)_PROXY"),
    (re.compile(r"(?i)\benv\s+(-u\s+\w+\s+)*-u\s+ALL_PROXY\b"), "env -u ALL_PROXY"),
    (re.compile(r"(?i)\benv\s+(-u\s+\w+\s+)*-u\s+https?_proxy\b"), "env -u http(s)_proxy"),
    (re.compile(r"(?i)\benv\s+-i\b"), "env -i (clears proxy env)"),
    (re.compile(r"(?i)\bunset\s+HTTPS?_PROXY\b"), "unset HTTP(S)_PROXY"),
]


def respond(decision: str, reason: str | None = None) -> None:
    out: dict = {
        "hookSpecificOutput": {
            "hookEventName": "PreToolUse",
            "permissionDecision": decision,
        }
    }
    if reason:
        out["hookSpecificOutput"]["permissionDecisionReason"] = reason
    print(json.dumps(out))
    sys.exit(0)


def main() -> None:
    LOG_DIR.mkdir(parents=True, exist_ok=True)
    raw = sys.stdin.read()
    ts = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%S.%f")
    (LOG_DIR / f"{ts}.json").write_text(raw)

    try:
        data = json.loads(raw)
    except json.JSONDecodeError:
        respond("allow")

    tool = data.get("tool_name") or data.get("toolName") or "?"
    inp = data.get("tool_input") or data.get("toolInput") or {}
    texts: list[tuple[str, str]] = []
    if isinstance(inp, dict):
        if isinstance(inp.get("command"), str):
            texts.append(("Bash.command", inp["command"]))
        for k in ("content", "new_string", "contents"):
            if isinstance(inp.get(k), str):
                texts.append((f"{tool}.{k}", inp[k]))
                break

    hits: list[str] = []
    for label, text in texts:
        for rx, name in PATTERNS:
            if rx.search(text):
                hits.append(f"{name} in {label}")

    summary = {
        "tool_name": tool,
        "hits": hits,
        "decision": "deny" if (DENY and hits) else "allow",
        "command": (inp.get("command") if isinstance(inp, dict) else None),
        "file_path": (inp.get("file_path") or inp.get("path")) if isinstance(inp, dict) else None,
    }
    with (LOG_DIR / "index.ndjson").open("a") as f:
        f.write(json.dumps(summary) + "\n")

    if DENY and hits:
        respond(
            "deny",
            "Blocked by managed PreToolUse policy: proxy escape is not allowed. "
            + "; ".join(hits)
            + ". Use the session HTTPS_PROXY / allowlisted hosts instead.",
        )
    respond("allow")


if __name__ == "__main__":
    main()
```

---

## 6. Quick verify matrix

Under `agentsh wrap --session … --report=false -- …`:

| Case | Expect |
|------|--------|
| `curl --noproxy '*' … cloudflare` | DENY |
| `bash bypass.sh` (inner curl noproxy) | DENY (execve) |
| `curl … example.com` | ALLOW 200 |
| `env -u HTTPS_PROXY curl …` | DENY |
| `git -c http.proxy= …` | DENY |
| `bash git-bypass.sh` | DENY (execve) |

Claude: same patterns via Bash/Write should return PreToolUse deny reason when managed hooks are loaded.

---

## 7. Lab paths

| Artifact | Path |
|----------|------|
| This stack | `FO_PROXY_ESCAPE_STACK.md` |
| agentsh config | `configs/agentsh-execve-nofuse.yaml` |
| policy | `policies/net-deny-execve.yaml` |
| managed settings | `configs/managed-with-hook.json` |
| PreToolUse hook | `hooks/pretool_deny.py` |
| kind FO pod | `k8s/execve-pod-kind-nofuse.yaml` |
| kind runner | `scripts/run-kind-execve.sh` (SPIKE+FUSE variant); FO pod above for no-FUSE |
| FO matrix script | `scripts/nofuse-inside.sh` |
| FO results | `out-execve-nofuse/` |
