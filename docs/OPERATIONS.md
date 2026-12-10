# OPERATIONS — portcullis

## Install

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt     # mcp>=1.2.0
cp hosts.allow.example hosts.allow && $EDITOR hosts.allow
```

Check that `ssh <host> true` works non-interactively for each listed host (keys/agent/SSH config or a mesh-VPN SSH layer). Then register in the MCP client with the absolute path to `.venv/bin/python` and `server.py` (example in README). Restart the client after editing its config.

## Configuration (env)

| Var | Default | Meaning |
|---|---|---|
| `SSHEXEC_ALLOWLIST` | `./hosts.allow` | Allow-list path |
| `SSHEXEC_AUDIT_LOG` | `./audit.log` | Audit log path |
| `SSHEXEC_SSH_USER` | ssh config default | Force SSH user for all hosts |
| `SSHEXEC_TIMEOUT` | `120` | Default timeout (s); max 900 enforced in code |
| `SSHEXEC_DISABLED` | unset | `1`/`true`/`yes` disables execution |

No secrets are stored by this project.

## Day-to-day

- **Add a host:** append a line to `hosts.allow`; picked up on the next call.
- **Stop everything now:** `touch DISABLED` in the repo directory (next to `server.py`). Remove it to re-enable.
- **Watch activity:** `tail -f audit.log`. Events: `exec`, `refused_host`, `confirm_required`, `scp_failed`.
- **Check state from the assistant:** call `list_hosts()`.

## Health

There is no health endpoint (stdio server). A working `list_hosts()` call from the client proves the server is up. Client-side MCP logs show transport errors.

## Update / release

`git pull` in the install directory, then restart the MCP client. No packaging, tags or version numbers.

## Backup

Nothing to back up except your own `hosts.allow` and, if you need the history, `audit.log` (both gitignored). The audit log is never rotated by the server — rotate it externally if it grows.

## Troubleshooting

- **"host … is not in the allow-list":** name must match the `hosts.allow` line exactly (it is not resolved or normalised).
- **`requires_confirmation`:** a dangerous pattern matched. If it is a false positive (e.g. a trigger word in a heredoc), reword the command; only pass `confirm=true` after a human approves that exact command.
- **ssh exit 255 / "Permission denied" / host key prompts:** fix SSH for that host outside this tool; `BatchMode=yes` makes any prompt a failure.
- **Server disappears mid-command ("transport closed"):** fixed on 2026-08-13 for the stdin-inheritance cause. A remote command that never returns can still block the server until its timeout; wrap long commands in a remote `timeout`.
- **Output cut off:** `truncated: true` means a stream exceeded 200,000 chars.
