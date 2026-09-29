# Starting a seat so it can be woken

*Describes `robot-council/cli` v0.4.12 and Claude Code 2.1.236 on macOS, where it was measured.*

A Claude Code seat that is idle between instructions does nothing until something starts a turn. The bridge can start one: when fleet events arrive for the session, it sends a **channel notice**, and Claude Code starts a turn whose end runs the stop hook, which delivers the events ([#62](https://github.com/robot-council/cli/issues/62), [#197](https://github.com/robot-council/cli/pull/197)). **Without the flag below, none of that happens, and nothing reports it:** on 2026-09-24, twelve seats were enrolled, connected and heartbeating, received a directive and three placed tasks, and did nothing for over forty minutes ([#242](https://github.com/robot-council/cli/issues/242)).

## The invocation

```bash
claude --dangerously-load-development-channels server:robot-council
```

`robot-council` is the MCP server's name as `claude mcp list` shows it, which is the name the README's `claude mcp add -s user robot-council … -- robot-council mcp` gives it. If you registered the bridge under another name, use that name. **A misspelled name is accepted silently**: `--dangerously-load-development-channels server:nosuchserver` exits `0` (measured on macOS with 2.1.236, and on Windows with 2.1.280, [#117](https://github.com/robot-council/cli/issues/117)).

**The flag takes more than one value, so put anything else before it.** Each argument after the flag is read as another channel entry, so a starting prompt or `--resume <id>` placed after it is lost. Either end the list with another option, or write, for example, `claude "join the fleet" --dangerously-load-development-channels server:robot-council`. Measured on macOS with 2.1.283 under `claude -p`: with the prompt after the flag, the run fails with `Input must be provided either through stdin or as a prompt argument`, and with the prompt before it, the run answers ([#323](https://github.com/robot-council/cli/issues/323)).

## Why not plain `--channels`

During the channels preview, `--channels` accepts only plugins on an Anthropic allowlist or on the organization's `allowedChannelPlugins`, and the bridge is on neither. The development flag skips that allowlist and nothing else ([#62](https://github.com/robot-council/cli/issues/62)). This is read from Claude Code's documentation (2026-09-22 and 2026-09-23), not measured.

## What you have to answer each time

Starting with the flag shows a full-screen development warning, answered by choosing **"I am using this for local development"**, alongside the usual folder-trust prompt and the approval of the MCP server ([#117](https://github.com/robot-council/cli/issues/117)). **A seat has to be interactive:** under `claude -p` the warning does not appear, and nothing is delivered either.

## Requirements

- **Claude Code authenticated with claude.ai or the Console.** Channels are not available through Bedrock, Vertex or Foundry, and on Team and Enterprise plans `channelsEnabled` has to be on; the development flag does not bypass that. Read from the documentation ([#62](https://github.com/robot-council/cli/issues/62)); under the organization account used for the measurements, `channelsEnabled` did not get in the way ([#117](https://github.com/robot-council/cli/issues/117)).
- **`robot-council/cli` v0.4.2 or later.** The wake-up arrived in v0.4.0 ([#197](https://github.com/robot-council/cli/pull/197)) and repeats in v0.4.1 ([#231](https://github.com/robot-council/cli/pull/231)), but every install from Packagist before v0.4.2 failed its first HTTP request, so the bridge could not join ([#237](https://github.com/robot-council/cli/issues/237), [#240](https://github.com/robot-council/cli/pull/240)).
- **The bridge knows it is serving Claude Code.** It declares the channel only when the harness resolves to `claude`, from `--harness`, then `ROBOT_COUNCIL_HARNESS`, then detection.
- **The seat has joined the fleet.** Notices come from what the bridge's feed follower delivers, and the follower exists only after the agent calls `join` ([#127](https://github.com/robot-council/cli/issues/127)).
- **One seat per checkout.** Two sessions started in one checkout share one fleet-event sink, so either one's stop hook can take the other's events ([#299](https://github.com/robot-council/cli/issues/299), decided on [#300](https://github.com/robot-council/cli/issues/300)). Start each seat in a worktree of its own. A bridge started where another is already running says so on stderr and tells its agent, but keeps running ([#320](https://github.com/robot-council/cli/issues/320)).

## Confirming it took

Read Claude Code's MCP log for the bridge. On macOS it is under `~/Library/Caches/claude-cli-nodejs/<project>/mcp-logs-robot-council/`, one `.jsonl` file per start; the Windows location has not been measured ([#242](https://github.com/robot-council/cli/issues/242#issuecomment-5823278456)). Look for:

```
{"debug":"Channel notifications registered", … "sessionId":"…"}
```

Match its `sessionId` to the conversation, and its timestamp to after the start. A session started without the flag logs this instead:

```
{"debug":"Channel notifications skipped: server robot-council not in --channels list for this session", …}
```

The line proves the channel registered. It does not prove the seat joined, because the bridge declares the channel before anyone calls `join`.

The on-screen notice `Channels (experimental) messages from server:… inject directly in this session` is not a reliable check: one run on 2.1.236 recorded it and another on the same version did not, in a session that was receiving events ([#62](https://github.com/robot-council/cli/issues/62#issuecomment-5818226941), [#117](https://github.com/robot-council/cli/issues/117)). Use the log line.

## What a notice looks like, and when it repeats

The agent sees:

```
<channel source="robot-council" new="1">New fleet events are waiting for this session.</channel>
```

It carries no event content; the bridge's MCP instructions tell an idle agent to end its turn, which runs the stop hook that delivers the events ([#62](https://github.com/robot-council/cli/issues/62#issuecomment-5818226941)).

**A notice that arrives while a turn is running is folded into that turn**, not held for the next one ([#211](https://github.com/robot-council/cli/issues/211#issuecomment-5821178389)). In an ordinary turn that is harmless: the turn's end drains the sink. In a turn the stop hook has itself continued, the hook's loop guard skips the drain, and the events wait. So the bridge **repeats the notice** while the sink stays exactly as it was: 1, 3, 7, 15 and 31 minutes after the first, marked `repeat="1"` to `repeat="5"` so an agent can tell a repeat from new news (v0.4.1, [#230](https://github.com/robot-council/cli/issues/230), [#231](https://github.com/robot-council/cli/pull/231)). Events stranded this way waited 28 seconds with repeats ([#231](https://github.com/robot-council/cli/pull/231)), against 4 minutes 3 seconds without them ([#211](https://github.com/robot-council/cli/issues/211#issuecomment-5821178389)). A notice arriving while the model is generating, rather than waiting on a tool, has not been measured.
