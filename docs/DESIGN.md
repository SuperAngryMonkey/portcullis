# DESIGN — portcullis

## Goal

Let an assistant operate a set of machines directly over SSH, with containment as the product: a hard host boundary, a human-approval interlock for destructive commands, an instant off switch, and a record of everything run.

## Architecture

```
MCP client --stdio JSON-RPC--> server.py (FastMCP "portcullis")
                                 |-- kill switch? (DISABLED file / SSHEXEC_DISABLED)
                                 |-- host in hosts.allow?
                                 |-- dangerous regex hit? -> require confirm=true
                                 |-- subprocess: ssh -o BatchMode=yes ... <host> <command>
                                 `-- append JSON line to audit.log
```

| Part | Role |
|---|---|
| `server.py` | Entire server: config from env, allow-list loader, audit writer, `DANGEROUS` pattern list, three tools. |
| `hosts.allow` | One host per line, `#` comments. Gitignored; `hosts.allow.example` is the template. |
| `audit.log` | Runtime JSON lines. Gitignored. |
| `DISABLED` | Presence = kill switch. Gitignored. |

## Tools

- `list_hosts()` — allow-list, allow-list path, kill-switch state, SSH user. Read-only.
- `run(host, command, confirm=False, timeout)` — kill switch → allow-list → pattern check → `ssh`. Returns stdout/stderr (each capped at 200,000 chars), exit code, `timed_out`, `truncated`. Timeout clamped 1–900 s; a timeout returns exit code 124.
- `run_script(host, local_path, args, confirm, timeout)` — `scp` the local file to `/tmp/<name>` on the host, then calls `run()` with `chmod +x … && <script> <args>`. Only `args` are pattern-checked, not the script body.

## Key decisions (visible in code)

- **Auth delegated to system ssh.** The process never holds keys or passwords; `BatchMode=yes` means no interactive prompts. `StrictHostKeyChecking=accept-new` trusts a host key on first contact.
- **Allow-list re-read on every call**, so edits take effect without a restart.
- **Confirm gate is a backstop.** Regexes match the whole command string (including heredoc bodies), so false positives are expected; the allow-list is the real boundary.
- **Audit never blocks.** A failure to write `audit.log` is swallowed so logging cannot break a call.
- **Child processes isolated from the MCP transport:** `stdin=DEVNULL` and `start_new_session=True` (fix of 2026-08-13 for a stream-desync that killed the server).
- **No privilege drop.** Commands run as whatever user SSH logs in as.

## Not included

- Sandboxing, per-host command policies, rate limits, concurrency (stdio serves one request at a time), remote cleanup of `run_script` files.
