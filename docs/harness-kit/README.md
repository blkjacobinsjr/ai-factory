# Harness kit

One per-machine kit for [Cua Driver](https://cua.ai/docs/cua-driver) and [ego lite](https://github.com/citrolabs/ego-lite). Each harness reads its own user config. Do not copy these snippets into a project.

Factory fit: one source for a rule, at user scope, instead of a copy per repo. This directory does not change hooks or rules.

Cua Driver is an MCP stdio server: command `cua-driver`, args `mcp`. Generic shape: [Connect your agent](https://cua.ai/docs/cua-driver/guides/connect-your-agent). ego lite is the `ego-browser` skill, not an MCP server. Install once with `npx skills add citrolabs/ego-lite` ([README](https://github.com/citrolabs/ego-lite)).

| Harness | Config path | Snippet | Status | Doc |
| --- | --- | --- | --- | --- |
| Codex | `~/.codex/config.toml` | [codex.md](codex.md) | verified | https://learn.chatgpt.com/docs/extend/mcp |
| Claude Code | `~/.claude.json` top-level `mcpServers` (user scope) | [claude-code.md](claude-code.md) | verified | https://code.claude.com/docs/en/mcp |
| pi | `~/.pi/agent/mcp.json` | [pi.md](pi.md) | verified | https://docs.pi.dev/latest/mcp |
| T3 Code v0.1.6 | none confirmed at this tag | [t3-code.md](t3-code.md) | unverified | https://github.com/pingdotgg/t3code/blob/v0.1.6/docs/user/providers-claude.md |
| Capy Captains | Settings > MCP and plugins (no file in the docs) | [capy-captains.md](capy-captains.md) | verified | https://docs.capy.ai/integrations/mcp |

Stay on T3 Code v0.1.6. Do not upgrade to pick up a later settings shape.

## ego lite: Chrome import, backup, profiles

Import copies Chrome. It does not move or clear the real Chrome profile ([download FAQ](https://lite.ego.app/download)). Quit Chrome yourself first, so the importer is not the thing that closes it ([changelog](https://lite.ego.app/changelog) notes the importer may close a running source browser to release files).

Back the Chrome user data folder up before import. This copies the folder. It does not delete it, and it does not print file contents. The path below is the usual macOS Chrome user data directory. The ego docs we read do not name that path.

```bash
src="$HOME/Library/Application Support/Google/Chrome"
dst="$HOME/chrome-user-data-backup-$(date +%Y%m%d%H%M%S)"
cp -a "$src" "$dst"
printf 'backup directory: %s\n' "$dst"
```

Then import from ego lite: first launch, or Settings > Import data. Choose Chrome. Do not choose a clear of existing ego profiles. Clearing removes old ego profile data after a successful import ([changelog, 0.6.0.12](https://lite.ego.app/changelog)).

Keep two ego profiles, named only `work` and `personal`. You pick the names. The name does not select an account by itself ([profiles](https://lite.ego.app/blog/one-agent-multiple-profiles)). No emails in profile names. Each agent task runs in its own Space. Your tabs stay in your Space ([README](https://github.com/citrolabs/ego-lite)). Do not pass a `profileId` unless you mean that profile. The installed guide's `help("profiles")` is the exact workflow ([skill](https://github.com/citrolabs/ego-lite/blob/main/package/ego-browser/skill-body/SKILL.md)).

Skill locations already on the machine, not per repo:

- Codex: `~/.agents/skills/ego-browser/` ([Codex guide](https://lite.ego.app/document/en/docs/codex))
- Claude Code: `~/.claude/skills/` ([quick start](https://lite.ego.app/document/en/docs/quick-start))
- pi: `~/.pi/agent/skills/` and `~/.agents/skills/` ([configuration](https://docs.pi.dev/latest/configuration), [skills](https://docs.pi.dev/latest/skills))

If `~/.agents/skills/ego-browser` or `~/.claude/skills/ego-browser` is already there, leave it.

## Install notes

Idempotent. Backup first. Never delete a config. Never truncate one (`>` onto an existing file). Append a TOML table only when that table is absent. For JSON, print the block and stop. Do not rewrite the file.

Preview Cua's own connector. It leaves an agent that is already connected alone ([connect](https://cua.ai/docs/cua-driver/reference/cli/serve-and-configure)):

```bash
cua-driver connect --dry-run
cua-driver connect --client claude
cua-driver connect --client codex
```

`connect` covers Claude Code, Codex, Cursor, and Factory Droid. It does not cover pi, T3 Code, or Capy. Use the snippet files for those.

Codex file, backup then append. `cat >` runs only when the file is missing.

```bash
cfg="${CODEX_HOME:-$HOME/.codex}/config.toml"
mkdir -p "$(dirname "$cfg")"
block='
[mcp_servers.cua-driver]
command = "CUA_DRIVER_BIN"
args = ["mcp"]
'
if [ -f "$cfg" ]; then
  cp -p "$cfg" "$cfg.bak.$(date +%Y%m%d%H%M%S)"
fi
if [ -f "$cfg" ] && grep -q '^\[mcp_servers\.cua-driver\]' "$cfg"; then
  echo "already present: $cfg"
elif [ -f "$cfg" ]; then
  printf '\n%s\n' "$block" >> "$cfg"
else
  printf '%s\n' "$block" > "$cfg"
fi
```

Replace `CUA_DRIVER_BIN` with the absolute path from `command -v cua-driver` before you run the block. The shell does not read or print secrets.

pi and Claude Code JSON: if the file exists, copy it to a sibling `.bak.<timestamp>`, then print the snippet. If the name `cua-driver` is already in the file, stop. Do not merge with a rewriter.

Capy: type the form. There is no file to append.

## Smoke tests

Read-only. Public page, screenshot file, window title. No clicks.

Open a page and write a screenshot. API from the [ego-browser doc](https://lite.ego.app/document/en/docs/ego-browser) and [`page.screenshot`](https://github.com/citrolabs/ego-lite/blob/main/package/ego-browser/skill-body/SKILL.md). `path` must be absolute.

```bash
ego-browser nodejs <<'JS'
const task = await taskSpace('Read example page');
const page = task.page('p1');
await page.goto('https://example.com');
const shot = await page.screenshot({ path: '/tmp/ego-example.png' });
console.log({ title: await page.title(), url: await page.url(), screenshot: shot });
await task.finish({ keep: [] });
JS
```

Expected: one object. `url` is `https://example.com`. `title` is a non-empty string. `screenshot` is `/tmp/ego-example.png`. That file exists. The docs do not publish a fixed title string.

Window title, then a window screenshot. `list_windows` records include `title`, `pid`, `window_id`, and `app_name` ([apps, windows and screen](https://cua.ai/docs/cua-driver/reference/mcp-tools/apps-windows-and-screen)). `--screenshot-out-file` is the [CLI example](https://cua.ai/docs/cua-driver/reference/cli/serve-and-configure).

```bash
cua-driver call list_windows '{"app":"Calculator"}'
cua-driver call get_window_state '{"pid":PID,"window_id":WINDOW_ID}' --screenshot-out-file /tmp/cua-window.png
```

Replace `PID` and `WINDOW_ID` from the list. Expected: the list records contain a `title` string. `/tmp/cua-window.png` exists. Calculator is the app the [quickstart](https://cua.ai/docs/cua-driver/quickstart) uses. Open it first.

Skill check. Expected last line: `[ego-browser:skill] end of guide` ([ego-browser](https://lite.ego.app/document/en/docs/ego-browser)).

```bash
ego-browser skill
```

## macOS permissions

One step. Run `cua-driver permissions grant`. In the window it opens, switch on Accessibility and Screen & System Audio Recording for CuaDriver. If macOS offers to quit and reopen CuaDriver, accept. That is the grant ([quickstart](https://cua.ai/docs/cua-driver/quickstart)).

Check, still read-only: `cua-driver permissions status --json`. Expected when the step worked: `accessibility` true and `screen_recording` true ([troubleshoot](https://cua.ai/docs/cua-driver/guides/troubleshoot)).

## Fedora and Linux

later, not verified.

Cua's platform table says a 64-bit Linux desktop can work, with limits, on X11 or XWayland with AT-SPI 2 ([Cua Driver](https://cua.ai/docs/cua-driver), [quickstart](https://cua.ai/docs/cua-driver/quickstart)). On Linux the published env name is `CUA_DRIVER_PERMISSION_MODE` ([connect your agent](https://cua.ai/docs/cua-driver/guides/connect-your-agent)). This kit does not set it. ego lite's README says Linux is on the roadmap ([ego lite](https://github.com/citrolabs/ego-lite)). No Fedora package or permission step was confirmed. Do not run an install command from this section.
