# Wiring the bridge into a harness

*Describes `robot-council/cli` v0.4.27.*

**A harness never receives the credential.** Its configuration carries the service URL and nothing else — the bridge reads the credential itself, from the keychain, in its own process. That is the reason the bridge exists rather than the harness speaking to the service directly: a token in harness configuration is a token in every transcript that configuration is dumped into, and agents dump their configuration.

So the only secret-adjacent thing below is a URL, and each harness is configured the same way: launch `robot-council mcp` as a stdio server, with `ROBOT_COUNCIL_SERVICE` in its environment.

**Put `ROBOT_COUNCIL_HARNESS` beside it.** One machine holds one credential per harness, so the bridge has to know which harness it is. It asks `--harness`, then `ROBOT_COUNCIL_HARNESS`, then `laravel/agent-detector` — and **refuses if none of them answers**, rather than presenting whichever credential happens to be there. Detection works where a harness exports a variable the detector knows; naming it in the configuration costs one line and does not depend on that.

Pass `--project` as well where one harness works several checkouts, so the fleet can tell the sessions apart. See [naming a project](Joining-the-fleet-and-naming-a-project#naming-a-project) for what to put in it.

## Claude Code

**You run this yourself too.** It edits Claude Code's own configuration, which an agent would be changing underneath the process it is running in, and the change does not take effect until a restart it cannot perform on itself.

```bash
claude mcp add -s user robot-council \
  -e ROBOT_COUNCIL_SERVICE=https://your-fleet.example.com \
  -e ROBOT_COUNCIL_HARNESS=claude \
  -- robot-council mcp
```

**`-s user` is what makes this once per machine.** `claude mcp add` defaults to `-s local`, which registers the server for the current project only, so the same command has to be repeated in every checkout. The three scopes are `local`, `user` and `project`; `user` is the one that matches a bridge reading one machine's credential.

That works because nothing in the command above is checkout-specific: the repository and the work location are read from whichever checkout the bridge is launched in, so one configuration serves them all. A per-checkout scope is needed only for a per-checkout *flag*, which today means `--project` alone -- and that label is superseded by the two fields, as [naming a project](Joining-the-fleet-and-naming-a-project#the-label-is-now-two-fields-and-both-are-read-from-the-checkout) records.

**Then restart Claude Code.** A running session does not pick up a newly added MCP server: every scope is read at startup, and `/mcp` reconnects servers it already knows rather than loading new ones. (`/reload-plugins`, on 2.1.246 and later, applies to servers a *plugin* provides, not to one added here.) Until the restart, the bridge is configured and absent, which looks exactly like a bridge that is broken.

**Verified 2026-09-21**, on Claude Code 2.1.236 and macOS 26.6.2, against a live fleet, with three configurations differing only in that variable:

| `ROBOT_COUNCIL_HARNESS` | `claude mcp list` |
| --- | --- |
| `claude` | `Connected` |
| *omitted* | `Connected` — Claude Code exports a variable the detector reads, so detection alone is enough here |
| `cursor`, which this machine has not enrolled | `Failed to connect` |

These runs were measured before [#127](https://github.com/robot-council/cli/issues/127), when the bridge joined at launch; today the same command comes up unjoined, as [joining the fleet](Joining-the-fleet-and-naming-a-project#joining-the-fleet) describes. To join at launch instead, put `--auto-join` after `mcp`.

So for **this** harness the variable is belt and braces rather than required. It is in the command above anyway, because it is the line that stops working depending on somebody else's environment, and because the third row is what a wrong value looks like: a clean refusal rather than somebody else's credential.

**Verified 2026-09-18**, on Claude Code 2.1.236 and macOS 26.6.2, against a live fleet: `claude mcp list` reported `robot-council` as `Connected`, and a raw `initialize` plus `tools/list` over the same command served all 18 tools with nothing but protocol on stdout.

**`tools/list` paginates, and the first page is 15.** It returns a `nextCursor` — base64 of `{"offset":15}` — and the remaining three (`events_narrate`, `directive_post`, `presence_heartbeat`) come back only when that cursor is passed. A first page read as a total looks exactly like a complete answer, and the number that would reveal otherwise is the one the page does not carry. This is recorded because it was gotten wrong here first, and read as a stale deployment.

Two controls ran beside it, because a health check that answers `Connected` for anything answers nothing: the same command at a path that does not exist failed with `ENOENT`, and **the real binary with `ROBOT_COUNCIL_SERVICE` omitted failed with `CONNECTION_CLOSED`**. The second is the one that matters — it is the same binary, missing only the variable, so the passing reading is evidence the variable reached the process and a session started on the service.

If `robot-council` is not on your `PATH`, give the absolute path to the executable instead — and **quote it if it contains a space**, because the failure is silent. Measured on 2026-09-18 with the path `/Users/…/GitHub Repos/robot-council-cli/robot-council`: unquoted, `claude mcp add` exits 0 and prints `Added stdio MCP server … with command: <the whole path> mcp`, which reads as correct, while what it wrote was `"command": "/Users/…/GitHub"` with `"args": ["Repos/robot-council-cli/robot-council", "mcp"]`. The success message rejoins the split with spaces, so the only place the damage is visible is `~/.claude.json`.

**On Windows, the bridge and the stop hook run in different environments**, and the stop hook is a separate setting from the server entry above. Claude Code started from PowerShell gives the bridge no `HOME`, while the hook runs under Git Bash, which sets one. The bridge falls back to `USERPROFILE` so that both resolve the same sink directory ([#364](https://github.com/robot-council/cli/pull/364)); if you set `XDG_STATE_HOME`, set it for both, in the Windows form. The hook's `command` has to name `bash.exe` and the script explicitly. [The stop hook under Claude Code](The-stop-hook-under-Claude-Code#on-windows) has the configuration and what was measured.

## Cursor

```json
{
  "mcpServers": {
    "robot-council": {
      "command": "robot-council",
      "args": ["mcp"],
      "env": {
        "ROBOT_COUNCIL_SERVICE": "https://your-fleet.example.com"
      }
    }
  }
}
```

Add `"ROBOT_COUNCIL_HARNESS": "cursor"` to that `env` block. **Here the recommendation is stronger than for Claude Code**: Cursor is detected by `CURSOR_AGENT`, a variable documented for its terminal agent, and whether the editor exports it to MCP stdio children has not been measured. Naming it removes the question.

**Verified 2026-09-21**, on Cursor 3.7.21 and Windows 11 Pro 25H2 (build 26200.8875), against a live fleet: the block above (without a `type` field) is the shape that launched. Cursor's [MCP docs](https://cursor.com/docs/mcp) put `command`, `args`, and `env` under `mcpServers.<id>` for stdio servers, and name `~/.cursor/mcp.json` (global) and `.cursor/mcp.json` (project) as the config locations. The same page's STDIO field table lists `type: "stdio"` as required while its examples omit it; the run that connected omitted it.

After enroll with `--harness=cursor`, Settings, then Tools & MCP, showed the server connected. This run was measured before [#127](https://github.com/robot-council/cli/issues/127), when launching joined the fleet; today the session below starts only once an agent calls `join`, or at launch with `"args": ["mcp", "--auto-join"]`. Reloading it there closed the old stdio process and started a new one: the fleet's agents list marked the previous session `gone` and showed a new `active` session for the same machine, harness `cursor`, last seen within seconds. That is the control that matters — the dashboard reading changes with the reload, so the variable reached the process and a session started on the service.

Put the entry in the **global** file when the fleet URL is yours. A project `.cursor/mcp.json` is shared with whoever opens that checkout; this repository does not ship one, because the URL is per deployment rather than part of the CLI source.

If `robot-council` is not on the `PATH` Cursor inherits, point `command` at `php` (absolute path to the binary) and put the absolute path to the launcher -- `bin\robot-council.php` in a versioned install -- then `mcp`, in `args`. Measured on the same Windows run: without that, Windows offered "Select an app to open `robot-council`" instead of launching the bridge.

**On macOS, the launcher needs `php` on that `PATH` too,** because the shim ends in `exec php`. Where `php` comes from a user-level install such as Laravel Herd (`~/Library/Application Support/Herd/bin`), a Cursor started from the Dock may not inherit the `PATH` your shell sets. The Cursor seat added on 2026-09-25 put `"PATH"` in this block's `env`, and set it in its stop-hook script, as a precaution ([#308](https://github.com/robot-council/cli/issues/308)). **Whether that was needed was not measured.** Pointing `command` at the absolute path to `php`, as on Windows, avoids the question.

### One seat per repository, not per window

A Cursor application can run **one fleet seat per repository**. It cannot run one per window: the bridge is never told which window or chat called it, so two windows of one repository share a seat. (Measured on Cursor 3.22.12 on macOS, [#355](https://github.com/robot-council/cli/issues/355); decided in [#356](https://github.com/robot-council/cli/issues/356).)

The sink is keyed by the workspace folder. The bridge takes it from its working directory, which Cursor sets to the workspace folder for a project-level server. The stop hook takes it from `workspace_roots` in its stdin JSON (the first entry), and falls back to `CURSOR_PROJECT_DIR` when the payload is missing or empty. A hook script that reads stdin itself must hand the payload on to `pending` (`printf '%s' "$payload" | ... pending`); one that does not still works through `CURSOR_PROJECT_DIR`.

**A window with several folders is read by its first folder only.** The bridge cannot tell which folder a chat belongs to, so the hook uses the first entry of `workspace_roots` and leaves the other folders' sinks alone. A hook that finds neither a folder in its payload nor `CURSOR_PROJECT_DIR` prints `No workspace folder was found` to stderr (stdout and the exit code are unchanged) and reads no project-level bridge's events.

To move a repository onto its own seat:

1. Add a project-level `.cursor/mcp.json` in that repository with a `robot-council` entry: `"command": "${userHome}/.local/bin/robot-council"` and the existing `ROBOT_COUNCIL_SERVICE`, `ROBOT_COUNCIL_HARNESS` (`cursor`) and `PATH` values in `env`. Leave the service URL out of anything committed; this is a per-machine file.
2. Remove the user-level `robot-council` entry from `~/.cursor/mcp.json`. Leaving it keeps one shared process and one session for every window.
3. Restart Cursor. The same server name in every repository is fine: Cursor scopes the id and the process by folder.

**Upgrading loses nothing.** A bridge still launched from the home folder (the user-level entry) keeps the sink it always had, and a Cursor stop hook drains that old shared sink along with the workspace's own. An event an older bridge left there is delivered to the first Cursor hook that runs after the upgrade, which may be another repository's chat.

## Codex

```toml
[mcp_servers.robot-council]
command = "robot-council"
args = ["mcp", "--auto-join", "--role=build", "--repository=<owner/name>", "--work-location=<location>"]
env = { ROBOT_COUNCIL_SERVICE = "https://your-fleet.example.com", ROBOT_COUNCIL_HARNESS = "codex" }
```

**A Codex seat joins at launch, with `--auto-join`, and does not rely on its agent calling `join`.** The `--role`, `--repository` and `--work-location` flags are described under [joining the fleet](Joining-the-fleet-and-naming-a-project#joining-the-fleet).

**Run once, on 2026-10-30**: macOS 27.2 (arm64), `codex-cli 0.163.0`, a machine enrolled for Codex with `robot-council enroll --harness=codex` ([#373](https://github.com/robot-council/cli/issues/373), [#375](https://github.com/robot-council/cli/issues/375), `robot-council/fleet-kit#26`). Three results:

- **`join` called by the agent: the session keeps only `join`.** Asked to call `leave` afterwards, it answered that the tool was not available. The bridge sends `notifications/tools/list_changed` after a join, and Codex does not appear to re-read the list (an inference, not a finding about Codex's code).
- **`--auto-join` with `--role`: the fleet's tools are there from the first turn.** `/mcp` showed `robot-council: connected (32 tools)`, including `task_claim`, `events_narrate` and `leave`, and not `join`. The session called `leave`, and the result read `Left the fleet: session 822 ended`.
- **`codex resume` of a conversation that had joined does not keep the session.** A resumed conversation starts a new bridge process, which has not joined and offers `join` alone. A resumed seat needs the same `--auto-join` arguments as a fresh one.

Two behaviors of Codex to plan for:

- **The model may not see the fleet's tools in its context.** Asked to list its robot-council tools, it answered that none were exposed, alongside 226 other tools. Told to call `leave` by name and to search for it if needed, it did. A seat's first prompt should name the fleet tools it needs.
- **Each call needs Codex's per-tool approval** ("Allow the robot-council MCP server to run tool ...?") unless the operator chooses "Always allow".

The arguments can also be given for one launch, without editing `config.toml`: `codex -c 'mcp_servers.robot-council.args=["mcp","--auto-join","--role=build","--repository=<owner/name>","--work-location=<location>"]' '<prompt>'`. Codex then prints `Running without the shared background server: command-line configuration overrides ... requires embedded mode.`, which the override causes and the bridge does not.

**A machine enrolled only for another harness refused the Codex join** with `This machine is enrolled as ...`. Running `robot-council enroll --harness=codex` on that machine, and approving it in the browser, let the retried join succeed.

**Not measured:** Windows or Linux, any Codex version but 0.163.0, and a channel-style wake, which Codex does not have ([Harness differences](Harness-differences)).

## Solo

**Run once, in one shape: `claude` typed in a Solo terminal** ([#319](https://github.com/robot-council/cli/issues/319)). Measured 2026-09-25 on macOS 27.2, Solo 0.10.1 and Claude Code 2.1.283, with `robot-council` v0.4.27 against a live fleet. Two seats, each in its own checkout, were each started from a Solo terminal with `claude --dangerously-load-development-channels server:robot-council`. The bridge was registered with the [Claude Code](#claude-code) section's `claude mcp add -s user` command, and the stop hook was installed in `~/.claude/settings.json`. For each seat, that checkout's MCP log recorded `robot-council: stop hook: found in /Users/<user>/.claude/settings.json.`, `Channel notifications registered`, and a `join` call that completed and changed the tool list. Each `claude` process had its own checkout as its working directory and its own bridge child. So for this shape the expectation recorded in [#6](https://github.com/robot-council/cli/issues/6) held: the Claude Code section is the whole of it.

**Not measured:** a channel notice actually waking a seat launched this way, since no session held `coordinator` and nothing was sent; and Solo's own agent launcher, which was not run. No Solo documentation was read.

## When the bridge refuses

The bridge presents one harness's credential, so it will not join without knowing which harness it is. Three refusals, each naming what to do. Since [#127](https://github.com/robot-council/cli/issues/127) they arrive when the fleet is joined rather than at launch: as the `join` tool's result, after `Could not join the fleet:`, and on stderr for `--auto-join`. The bridge stays up either way.

```
robot-council: Could not tell which harness this is, and a credential belongs to one.
Enrolled here: cursor, claude. Pass --harness=<name>, or set ROBOT_COUNCIL_HARNESS
in this harness's configuration.
```

Nothing named a harness and detection did not fire. The list is what this machine has enrolled, in the order the detector enumerates harnesses rather than the order they were enrolled.

```
robot-council: This machine is not enrolled as `cursor` against that fleet.
Enrolled here: claude. Pass --harness=<name>, or set ROBOT_COUNCIL_HARNESS
in this harness's configuration.
```

A harness was named and has no credential — a typo, or a harness not enrolled yet.

```
robot-council: Could not tell which harness this is, and a credential belongs to one.
A credential stored before harnesses were told apart is here. Pass
--harness=<the harness it was enrolled as> to claim it, or run `robot-council enroll` again.
```

**The upgrade case, and it needs one action per machine, once.** A machine enrolled before credentials were kept per harness has one filed under the fleet alone. It is not adopted automatically, because it belongs to whichever harness enrolled it and nothing here can know which — handing it to whoever asks first is the guess this design refuses. Naming the harness claims it, moving it under the harness's own key. **Nothing is lost and no re-enrollment is required.**

All three were produced by running the bridge on 2026-09-21, when it still joined at launch, rather than read off the source, which is why the second line of the first one says `cursor, claude`. All three go to stderr, prefixed `robot-council:`. `mcp`'s stdout is a protocol stream a harness parses, so nothing else ever goes there.

**The list of enrolled harnesses is a lower bound**, for two reasons. It is built by asking about each harness `laravel/agent-detector` knows, because no credential store can list its keys, so a harness named by hand that the detector has never heard of will not appear in it. And a harness whose credential cannot be read — a credential store that has broken since the command started — is reported as not enrolled rather than aborting the refusal, so the list stays short rather than being replaced by a different error.

## Any other harness

Anything that speaks MCP over stdio works: the server command is `robot-council mcp` and the one environment variable is `ROBOT_COUNCIL_SERVICE`. The bridge writes protocol to stdout and diagnostics to stderr, and never mixes them.
