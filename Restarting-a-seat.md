# Restarting a seat

*Describes `robot-council/cli` v0.4.24 and `robot-council/core` `main` as of 2026-09-25.*

## A restart is a new fleet session

Every `robot-council mcp` process starts **unjoined**, unless it was started with `--auto-join`, and joining starts a new fleet session ([#127](https://github.com/robot-council/cli/issues/127)). Nothing carries a session from one bridge process to the next. So restarting a harness (and so its bridge) ends one session and, once the agent joins again, starts another.

## What ending a session does

When the bridge stops on `SIGTERM` or `SIGINT`, it:

1. ends its fleet session, which core records as `session.gone` with the reason `ended`;
2. clears its fleet events from the sink, keeping only its own `bridge.` records, and gives up after two seconds if another process holds the sink's lock (v0.4.3, [#228](https://github.com/robot-council/cli/issues/228)).

**What the session held is released on core's next presence sweep, not at the moment it ends.** Core has no listener releasing work on `session.gone`; instead, every sweep runs release steps that return a gone session's claimed, in-progress or blocked tasks to `pending` and release its locks (`robot-council/core` `RobotCouncilServiceProvider::registerReleases()`). Core schedules the sweep every minute by default (`schedule.sweep_sessions`), so a fleet on the defaults releases the work within about a minute.

**Where PHP has no `pcntl`** (PHP on Windows ships without it), the bridge cannot catch a signal, so a signal kills it before it ends its session, which the sweep then marks `stale` and `gone` on its thresholds (by default 5 and 30 minutes). A bridge whose harness closes its stdin still ends its session, signal or not. This is read from source and has not been measured.

## Why a bridge stopped

**Since v0.4.34, a bridge that ends leaves one line saying why, unless it is killed outright** ([#396](https://github.com/robot-council/cli/issues/396), [#400](https://github.com/robot-council/cli/issues/400), [#403](https://github.com/robot-council/cli/issues/403)). Before it, core recorded an ended session as `session.gone` with the reason `ended`, and nothing on the machine said why the bridge had stopped or which end of its loop ran. The file is `stops.jsonl`, in the folder the sinks live in: `$XDG_STATE_HOME/robot-council/stops.jsonl`, or `~/.local/state/robot-council/stops.jsonl` when that is not set (the home folder is `HOME`, then `USERPROFILE`, then the temp directory).

Each line is one JSON object: `at` (UTC), `pid` and `reason`, plus whichever of `parent` (the parent process's pid), `session`, `version`, `reader`, `status`, `signal` and `exception` apply. The file keeps the newest 1,000 lines. **A line never holds an exception's message, a URL or a credential**: `exception` is a class name, and every text value is reduced to letters, digits and a few separators and cut at 120 characters.

| `reason` | What happened | What else the line carries |
| --- | --- | --- |
| `stdin-closed` | The bridge's input ended. | `reader`: `exited-0` is the harness closing stdin, the ordinary case; another `exited-N` is the reader failing; `running` means the socket ended while the reader lived, which is unexpected. |
| `session-gone` | A renewal was answered `409`: the fleet had marked the session gone. | `status` and `session`. |
| `signal` | `SIGTERM` or `SIGINT` reached the process. | `signal`. Never recorded on Windows, where PHP has no signal handling. |
| `unhandled-exception` | Something escaped the loop, or the setup before it. | `exception`. |
| `start-failed` | The bridge returned before it could start: no service URL, or the stdin reader would not start. | `exception` for the reader; no `reader` and no `session`. |
| `other` | The loop stopped and nothing said why. | |

A bridge killed outright may leave no line at all, and so may one a Windows harness ends. When the line cannot be written, the bridge says why on stderr and carries on, and the exit code does not change.

## Resuming a conversation

These traps were met restarting live seats on 2026-09-24 so their channel could be enabled ([#242](https://github.com/robot-council/cli/issues/242#issuecomment-5823278456), [#242](https://github.com/robot-council/cli/issues/242#issuecomment-5823463722)):

- **A session in the VS Code extension cannot be switched over in place.** `claude --resume` in a terminal starts a separate process, and the extension keeps its old connection, without the channel. Close the conversation in VS Code first, then resume it in a terminal.
- **Resume from the conversation's own project directory**, usually the repository's primary checkout rather than a worktree. From anywhere else, `--resume` only prints `to resume, run: cd …`.
- **Resume by conversation id, with the flag:** `cd <project directory> && claude --resume <conversation-id> --dangerously-load-development-channels server:robot-council`. The id is the `sessionId` in the bridge's MCP log.
- **Check registration per conversation**: a `Channel notifications registered` line carrying that conversation's own id, after the restart ([Starting a seat](Starting-a-seat-so-it-can-be-woken#confirming-it-took)).
- **Leaving the VS Code copy open leaves two copies running.** The feed showed no new `session.joined` for the resumed seats, and later work arrived under their original session ids, so neither the feed nor `task_list` shows which copy acted.

### Does resuming keep the fleet session? Unmeasured.

One report ([#242](https://github.com/robot-council/cli/issues/242#issuecomment-5823278456)) found that after a resume the agent was offered no `join` tool, `presence_heartbeat` returned the original session as active, and a task placed before the restart was started afterwards. **That does not fit how the bridge works:** a new bridge process offers only `join` until the agent calls it, unless it was started with `--auto-join`. The later finding that the VS Code copies were still running ([#242](https://github.com/robot-council/cli/issues/242#issuecomment-5823463722)) explains it better: the resumed conversation's calls were most likely reaching the old bridge, whose session was still open. If so, the resumed copy's own bridge was never joined, and could not receive notices.

Until this is measured with the old copy confirmed closed, treat a resumed conversation as needing to **`join` again**, and confirm with `presence_heartbeat` which session it is on.

## Two bridges in one checkout share a sink

The sink is keyed by service, harness and project, and, when no project is named, by the checkout the session was launched in (v0.4.23, [#299](https://github.com/robot-council/cli/issues/299)). Before v0.4.23, every session launched from one user-level configuration shared one sink, whatever checkout it was in. Now two running bridges share a file only when they were launched in the same checkout, or given the same `--project`. An exiting bridge clears its fleet events, and with them its live sibling's ([#228](https://github.com/robot-council/cli/issues/228)); the sibling also stops repeating its notice early ([#231](https://github.com/robot-council/cli/pull/231)). The "two copies running" trap above is exactly this case, since both copies run in the conversation's own project directory.

**Resuming from a different folder changes the sink.** A bridge started in another checkout reads and writes that checkout's sink, so events already waiting for the old one stay there. Resume from the conversation's own project directory, as above.
