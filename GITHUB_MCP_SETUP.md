# GitHub MCP Server — Setup & Operations Runbook

Operational runbook for connecting Claude Desktop to GitHub with
commit / push / pull-request access, via a **local stdio MCP server**.
Written for `@reh3376`'s machine; paths below are specific to it.

This runbook operationalizes **D-2026-04-28-006** (assistant direct
push via scoped token). It belongs at the vault root alongside
`BRANCH_PROTECTION.md`; commit it in the same PR that first uses the
connection.

---

## Why a local MCP server (not a built-in connector)

As of 2026-05, Claude Desktop has **no built-in Anthropic GitHub
connector**, and GitHub's *remote* MCP server needs an OAuth App that
Claude Desktop does not yet support. The supported route is the
**local server over stdio**, configured in
`claude_desktop_config.json`. GitHub publishes the server as a Docker
image and as a Go binary; this setup uses the **Go binary** (no Docker
daemon to keep running).

Reference: `github/github-mcp-server` →
`docs/installation-guides/install-claude.md`.

---

## Prerequisites (verified on this machine 2026-05-21)

| Item | Status | Notes |
|---|---|---|
| macOS | 26.3.2 | Apple Silicon |
| Go | `/opt/homebrew/bin/go` | used to build the server binary |
| Server binary | `/Users/reh3376/go/bin/github-mcp-server` | v1.0.5, built 2026-05-21 |
| Claude config | `~/Library/Application Support/Claude/claude_desktop_config.json` | exists; had only a `preferences` key |
| Docker | installed, **not required** | fallback path only; see Appendix |

---

## One-time setup

### 1. Generate a fine-grained Personal Access Token

1. https://github.com/settings/personal-access-tokens/new
2. **Token name:** `claude-desktop-ann-research`
3. **Resource owner:** `reh3376`
4. **Expiration:** 90 days (set a rotation reminder)
5. **Repository access:** *Only select repositories* → `reh3376/ann-research`
6. **Permissions** (these three only; everything else "No access"):
   - **Contents:** Read and write
   - **Pull requests:** Read and write
   - **Metadata:** Read-only (auto)
7. **Generate token** and copy it. You will not see it again — store
   it in your password manager.

> Scope discipline: one repo, three permissions, finite expiry. This
> is the least privilege that supports commit + push + PR.

### 2. Build / install the server binary

Already done once; rerun any time to update (see *Updating*).

```bash
go install github.com/github/github-mcp-server/cmd/github-mcp-server@latest
# → binary lands at ~/go/bin/github-mcp-server
ls -l ~/go/bin/github-mcp-server          # confirm it exists, is +x
~/go/bin/github-mcp-server --help         # confirm it runs
```

### 3. Configure Claude Desktop

Open **Claude Desktop → Settings → Developer → Edit Config** (or edit
the file directly). Merge the `mcpServers` block below into the
existing JSON — **keep any existing keys such as `preferences`**.

```json
{
  "mcpServers": {
    "ann-research-github": {
      "command": "/Users/reh3376/go/bin/github-mcp-server",
      "args": ["stdio"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "PASTE_YOUR_FINE_GRAINED_PAT_HERE"
      }
    }
  },
  "preferences": {
    "...": "leave your existing preferences object intact"
  }
}
```
> The server key here is `ann-research-github` (scoped to this one repo), so a
> second GitHub connector for another repo can be added later without collision.

Notes:
- **Full path** for `command` is required — Claude Desktop launches
  MCP servers with a minimal `PATH` that does not include `~/go/bin`.
- `args: ["stdio"]` selects the stdio transport.
- The PAT lives in this file in plaintext (standard for local MCP).
  Lock the file down:
  ```bash
  chmod 600 "$HOME/Library/Application Support/Claude/claude_desktop_config.json"
  ```

### 4. Restart and verify

1. **Fully quit** Claude Desktop (Cmd-Q — not just close the window).
2. **Relaunch** it.
3. Optional token sanity check (independent of Claude), run in Terminal:
   ```bash
   TOKEN='paste-or-export-your-pat'
   curl -s -H "Authorization: Bearer $TOKEN" \
     https://api.github.com/repos/reh3376/ann-research \
     | python3 -c "import json,sys; d=json.load(sys.stdin); print('OK:', d['full_name'], '| push:', d['permissions']['push'])"
   # expect → OK: reh3376/ann-research | push: True
   ```
4. Start a **new chat** (in the ann-research Project) and ask Claude to
   list open PRs on `reh3376/ann-research`. If it returns them, the
   connection is live.

---

## Routine operation

- The server **auto-starts** whenever Claude Desktop launches; there is
  nothing to start manually. (No Docker daemon, no background process
  to manage.)
- To use it, just start a chat in the ann-research Project — the
  GitHub tools are available to Claude there.
- If you change the config file, **restart Claude Desktop** for changes
  to take effect.

---

## Updating the server

```bash
go install github.com/github/github-mcp-server/cmd/github-mcp-server@latest
```

Then restart Claude Desktop. Pin a specific version by replacing
`@latest` with e.g. `@v1.0.5`.

---

## Rotating the PAT (every ~90 days)

1. Generate a new fine-grained PAT (step 1 above).
2. Replace the value of `GITHUB_PERSONAL_ACCESS_TOKEN` in the config.
3. Restart Claude Desktop.
4. Revoke the old token at
   https://github.com/settings/personal-access-tokens (click the token
   → Revoke).

---

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| GitHub tools don't appear in a chat | Config not loaded → fully quit + relaunch Claude Desktop; start a new chat. |
| `GitHub token missing` / `Requires authentication` | PAT absent, wrong, or expired in the `env` block. Re-check / rotate. |
| `command not found` / server won't spawn | `command` must be the **full path** `/Users/reh3376/go/bin/github-mcp-server`; confirm the binary exists and is executable. |
| Writes fail but reads work | PAT lacks **Contents: write** or **Pull requests: write**, or isn't scoped to `reh3376/ann-research`. Also: approve the connector's write tools in Claude Desktop (mutating MCP tools are gated behind per-tool approval). |
| Write tool call hangs / times out | An approval prompt for the write tool went unactioned. Approve it (or set the connector to "Always allow"), then retry. |
| 403 on reads only | GitHub anonymous rate limiting — means the token isn't being sent; check the `env` block. |
| Config edit ignored | You edited the wrong file or left invalid JSON. Path: `~/Library/Application Support/Claude/claude_desktop_config.json`; validate with `python3 -m json.tool < <file>`. |

---

## Security notes

- **Never** paste the PAT into a chat — it would persist in the
  conversation log. The only places it should live are your password
  manager and the `env` block of the config file.
- Keep the config file at `chmod 600`.
- Token is least-privilege (one repo, three permissions). Revoke
  immediately at the PAT settings page if anything looks off; audit at
  https://github.com/settings/security-log.
- Public repo ≠ unauthenticated write — every push / PR / comment is
  tied to this token's identity, which is why scoping and rotation
  matter.

---

## Appendix — Docker fallback

Docker Desktop is installed but not required. If you ever prefer it
over the Go binary, start Docker Desktop and use this `command` block
instead (note the **full path** to `docker`):

```json
"ann-research-github": {
  "command": "/usr/local/bin/docker",
  "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
  "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "PASTE_YOUR_FINE_GRAINED_PAT_HERE" }
}
```

Docker must be running whenever Claude Desktop launches the server —
the extra reason the Go binary is the default here.
