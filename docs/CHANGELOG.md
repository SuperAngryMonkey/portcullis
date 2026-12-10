# Changelog — portcullis

Format loosely follows Keep a Changelog 1.1. Reconstructed from git history on 2026-12-09. No version tags.

## 2026-12-09
- **Docs:** CLAUDE.md entry point; HANDOFF, DESIGN, OPERATIONS and CHANGELOG added per fleet standard.

## 2026-08-21
- **Changed:** LICENSE copyright holder set to 800 Pound Gorilla Inc.

## 2026-08-13
- **Fixed:** silent server death. Spawned `ssh`/`scp` inherited the MCP stdin and could swallow JSON-RPC bytes, desyncing the stream.
  - `stdin=subprocess.DEVNULL` on exec and scp paths.
  - `encoding=utf-8`, `errors=replace` so non-UTF-8 output cannot raise.
  - `start_new_session=True` for process-group isolation.

## 2026-07-24
- **Added:** initial public release — `list_hosts`, `run`, `run_script`; host allow-list, confirm gate, kill switch, audit log; README, `docs/SECURITY.md`, `hosts.allow.example`, MIT license.
