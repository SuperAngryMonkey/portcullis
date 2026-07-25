# portcullis

A scoped [Model Context Protocol](https://modelcontextprotocol.io) server that
lets an assistant run shell commands on **allow-listed hosts** over SSH — so it
can operate your machines directly instead of handing you paste blocks to run
by hand.

A portcullis is the gate that drops: it lets through who belongs and stops
everyone else. That is the whole idea here. Running commands from a model is the
easy part — the reason this project exists is the **containment** around it. If
you are going to give an assistant a shell on your infrastructure, the
guardrails are the product.

## Controls

| Control | What it does |
|---|---|
| **Host allow-list** | `run` / `run_script` refuse any host not listed in `hosts.allow`. This is the hard boundary — the thing that bounds blast radius. |
| **Confirm gate** | Commands matching a dangerous-pattern list are refused unless the call carries `confirm=true`, which a well-behaved assistant only sets after a human approves that exact command. |
| **Kill switch** | `touch DISABLED` in the repo root (or set `SSHEXEC_DISABLED=1`) instantly refuses all execution. |
| **Audit log** | Every execution appends one JSON line to `audit.log` (timestamp, host, command, exit code). `tail -f audit.log` to watch activity live. |

Read [`docs/SECURITY.md`](docs/SECURITY.md) before you point this at anything
you care about. It is honest about what the controls do **and don't** do.

## How auth works

This server never handles passwords or private keys. It shells out to your
system `ssh`/`scp`, so authentication is whatever your environment already
provides — `~/.ssh/config`, an ssh-agent, certificates, or a mesh-VPN SSH layer
(e.g. Tailscale SSH). Configure SSH so that `ssh <host>` works non-interactively
from the machine running this server, and the MCP inherits it.

If your SSH policy expects a specific user, either set it in `~/.ssh/config`
per host, or set `SSHEXEC_SSH_USER` (applies to all hosts).

## Tools

- **`list_hosts()`** — returns the allow-list and kill-switch state. Read-only.
- **`run(host, command, confirm=false, timeout=120)`** — run a command on one host.
- **`run_script(host, local_path, args="", confirm=false, timeout=120)`** — scp a
  local script to the host, chmod +x, run it. The "anti-paste" path: author a
  script locally and ship-and-run it in one call rather than pasting its body.

## Setup

```bash
git clone <your-fork-url> portcullis
cd portcullis
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

cp hosts.allow.example hosts.allow
$EDITOR hosts.allow          # one hostname per line
```

Verify `ssh <host>` works non-interactively for each host you list, then
register the server with your MCP client. Example (Claude Desktop,
`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "ssh-exec": {
      "command": "/absolute/path/portcullis/.venv/bin/python",
      "args": ["/absolute/path/portcullis/server.py"]
    }
  }
}
```

Most MCP clients load servers at startup, so restart the client after editing
its config.

## Configuration (environment variables)

| Var | Default | Meaning |
|---|---|---|
| `SSHEXEC_ALLOWLIST` | `./hosts.allow` | Path to the allow-list file |
| `SSHEXEC_AUDIT_LOG` | `./audit.log` | Path to the audit log |
| `SSHEXEC_SSH_USER` | *(ssh config default)* | Force a specific SSH user for all hosts |
| `SSHEXEC_TIMEOUT` | `120` | Default per-command timeout (seconds) |
| `SSHEXEC_DISABLED` | *(unset)* | Set to `1` to disable all execution |

## Known limitations

- **The confirm gate is a backstop, not a sandbox.** It is pattern-based: it can
  be bypassed by obfuscation and can false-positive on a trigger word inside an
  otherwise-harmless command. The allow-list is what actually contains damage.
- **A hung remote command can block the server.** A command that never returns
  (or a child that holds the output pipe open) can wedge a stdio MCP, since it
  serves one request at a time. Keep long-running / node-attaching commands
  wrapped in a remote `timeout`. A hardening patch (`Popen` +
  `start_new_session` + process-group kill) is a sensible next step.
- **Whatever user SSH logs in as is what commands run as.** There is no
  privilege drop here. Least-privilege is your SSH policy's job.

## License

MIT — see [LICENSE](LICENSE).
