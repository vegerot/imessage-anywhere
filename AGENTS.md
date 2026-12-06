# 🗺️ iMessage Anywhere

A web UI for sending and receiving iMessages from any machine on my LAN or Tailnet, while my Mac is online.

On the Host Mac, use the `imessage-anywhere/imessage-anywhere` submodule in the `ai-conversations` archive for development. The outer `imessage-anywhere` directory holds the conversation notes. `CLAUDE.md` is a symlink to this file.

## Resuming work

1. Read [plan.md](plan.md).
2. Read the newest entries in [progress.md](progress.md).
3. Check the working copy (`sl status`) and any live state against the last handoff before acting.

## Building

- `app.js` is generated and not committed: run `go generate ./...` once in a fresh checkout and after editing `app.ts` (it type-checks `app.ts` and writes `app.js`; `go build` and `go test` need the file). `scripts/setup.sh install-launch-agent` runs it before building.
- `go test ./...` runs the seam tests; `scripts/setup.sh install-launch-agent` builds, signs, and restarts the launchd agent that serves the page. The agent runs the repo's `imessage-anywhere` file through a symlink in `~/.local/bin`, so don't leave a plain `go build -o imessage-anywhere` there: unsigned, it loses Full Disk Access at the agent's next restart.

- The page is at `https://work-macbook.<tailnet>.ts.net:7171` from the tailnet and `http://127.0.0.1:7171` on the Host Mac. `scripts/setup.sh fetch-certificate` fetches the HTTPS certificate from the Pi; a launchd agent runs it weekly (log: `~/Library/Logs/imessage-anywhere-certificate.log`).
- `icon-192.png` and `icon-512.png` are drawn from `icon.svg`: `rsvg-convert --width=192 --height=192 --output=icon-192.png icon.svg` (and 512).

## Commits

Commit after each milestone, together with its `progress.md` entry. Other agents work in this archive at the same time, so commit named paths under `imessage-anywhere/` only (`sl add <paths>` then `sl commit <paths>`), never `--addremove`.

## Agent skills

### Issue tracker

No ticket system: specs and work slices live in `plan.md`, status in the append-only `progress.md`. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` in this folder. See `docs/agents/domain.md`.
