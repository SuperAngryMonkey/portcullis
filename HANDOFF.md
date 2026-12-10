# HANDOFF — portcullis

**State as of 2026-12-09.** Public, MIT-licensed. Single-file stdio MCP server (`server.py`, ~230 lines) that runs shell commands on allow-listed hosts over the system `ssh`/`scp`. Four commits; last code change 2026-08-13.

## What it is

An MCP server exposing `list_hosts`, `run` and `run_script`, wrapped in four controls: host allow-list, dangerous-pattern confirm gate, kill switch, JSON-lines audit log. See `README.md` and `docs/SECURITY.md`.

## Where it runs / distribution

- Distributed as source from the public GitHub repo. No PyPI package, no MCP registry entry, no release tags in this repo.
- Runs wherever the MCP client launches it (`.venv/bin/python server.py`, stdio transport).
- This checkout has no `hosts.allow` or `audit.log`, so any live deployment runs from another location — which one is unknown, confirm with the maintainer.

## Current state

- Working tree clean, in sync with `origin/main`.
- Dependencies: `mcp>=1.2.0` only.
- No tests or CI.

## Recent changes

- **2026-12-09:** CLAUDE.md entry point; HANDOFF, DESIGN, OPERATIONS, CHANGELOG added.
- **2026-08-21:** copyright holder set in LICENSE.
- **2026-08-13:** fixed silent server death — ssh/scp no longer inherit the MCP stdin (`stdin=DEVNULL`), UTF-8 with replacement, `start_new_session=True`.

## Loose ends noticed

- README "Known limitations" still proposes a hardening patch (`Popen` + `start_new_session` + process-group kill). `start_new_session` landed on 2026-08-13; the code still uses `subprocess.run`, so on timeout only the direct child is killed. README is partly stale on this point.
- `run_script` does not write an audit record when it refuses a host (unlike `run`), and the copied script is left in `/tmp` on the remote host.
- No version number anywhere; consider tagging if this is meant for outside users.

## Where to look

- `README.md` — controls, setup, configuration, limitations.
- `docs/SECURITY.md` — threat model and controls (read first).
- `docs/DESIGN.md`, `docs/OPERATIONS.md`, `docs/CHANGELOG.md`.
