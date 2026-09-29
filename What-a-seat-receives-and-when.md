# What a seat receives, and when

*Describes `robot-council/cli` v0.4.31.*

Two mechanisms deliver fleet news to an agent, and they do different jobs. **The stop hook delivers**: at the end of every turn it runs `robot-council pending`, which prints what is waiting and clears it, and the harness hands that to the agent ([#60](https://github.com/robot-council/cli/issues/60)). **The channel notice wakes** (Claude Code only): it starts a turn in an idle session so that the turn's end runs the hook ([#197](https://github.com/robot-council/cli/pull/197)). A notice never carries the events themselves.

Without the notice, an idle seat learns nothing until the operator next starts a turn: in the control run, the events arrived with an `ok` typed 45 seconds later ([#62](https://github.com/robot-council/cli/issues/62#issuecomment-5818226941)).

## Without a stop hook

**Under Claude Code, a woken agent with no stop hook is told to read the feed itself** (v0.4.24, [#306](https://github.com/robot-council/cli/issues/306)). On 2026-09-25, six seats with channels on and no `Stop` hook each woke within a second of a placement, ended the turn as the notice's instructions said, and saw nothing for over forty minutes. So the bridge checks at start for a `Stop` hook in the settings Claude Code reads for the launch folder, and when there is none:

- a notice tells the agent to call `events_read` and act on what concerns it, and says that placed tasks show in `task_list` under `claimed` and `in_progress`;
- the notice stops repeating once the agent has read the feed, since with no hook nothing else drains the sink;
- the bridge's log says so once at start: `robot-council: stop hook: none found; an agent woken by a notice is told to read the feed itself.` With a hook it says `robot-council: stop hook: found in <file>.`, and the instructions are as before.

That covers a notice, not every turn: without the hook, nothing is handed over at the end of a turn the operator starts. [Checking a seat is healthy](Checking-a-seat-is-healthy) has the log line to look for.

## Keep-alive notices

A Claude Code bridge started with `--keep-warm=<minutes>` also sends a notice with `keep_warm` in its meta when its session has been idle that long, to keep the prompt cache warm (v0.4.21, [#279](https://github.com/robot-council/cli/issues/279)). It carries nothing, and the agent is told to end that turn unless it is mid-task. Measured on a live session for [#293](https://github.com/robot-council/cli/issues/293#issuecomment-5837053086): each woken turn made no tool calls and took about two seconds.

## The sink

The bridge follows the fleet's change feed every 10 seconds, backing off from 30 seconds to 5 minutes when reads fail, and writes whatever concerns its session into a **sink**, a file the stop hook reads:

- `$XDG_STATE_HOME/robot-council/pending/<key>.json`, or `~/.local/state/robot-council/pending/<key>.json` without `XDG_STATE_HOME`;
- `<key>` is derived from the service URL, the harness and the project, and, **when no project is named, the checkout**: the git directory of the folder the session was launched in, or that folder outside a repository (v0.4.23, [#299](https://github.com/robot-council/cli/issues/299)). So **the hook has to resolve all of them the way the bridge does**, or it reads a different, empty sink. Under Claude Code, `pending` resolves the checkout from `CLAUDE_PROJECT_DIR`, because the hook runs in the session's current folder, which an agent's `cd` moves, while the bridge stays in the launch folder (measured on Claude Code 2.1.282, [#303](https://github.com/robot-council/cli/pull/303)). **Under Cursor the key has no checkout** (v0.4.28, [#327](https://github.com/robot-council/cli/issues/327)): Cursor runs one bridge for the whole application, in the home folder, and runs its stop hook in `~/.cursor`, so neither side sees the project (measured on Cursor 3.17.19). From v0.4.23 until v0.4.28 the two keys differed, and a Cursor seat's hook read an empty sink;
- one sink per checkout, so **two sessions in one checkout still share a sink** and can take each other's events ([#300](https://github.com/robot-council/cli/issues/300)). Give each seat its own checkout;
- readable only by you (mode `0600`), and holding at most 200 fleet events, oldest dropped first.

**Under Cursor, a reload rejoins as a new session** (v0.4.31, [#333](https://github.com/robot-council/cli/issues/333)). The bridge Cursor stops ends its session and clears the sink's fleet events, as any stop does, and the bridge that replaces it rejoins under the same application. The rejoined session holds none of the old one's tasks or locks, which the fleet released, and the agent is told at connect that it rejoined. The new bridge waits up to two seconds for the old one to let go of the sink's seat, so the old one's clearing cannot take the new session's first events.

## Which events reach it

Decided on [#112](https://github.com/robot-council/cli/issues/112#issuecomment-5786358219), and extended since:

- **A directive** reaches every session. **Since v0.4.13, a directive that names `targets` reaches only the sessions it names** ([#269](https://github.com/robot-council/cli/issues/269), [#271](https://github.com/robot-council/cli/pull/271)); before that, a coordinator addressing one session woke all of them.
- **Work handed to this session** by someone else: `task.reassigned` naming it. A claim is always recorded against the session that made it, so it never arrives this way.
- **A task this session holds, moved by someone else**: `task.reassigned` or `task.cancelled`.
- **A lock taken from this session**: `lock.taken_over` or `lock.force_released`.
- **This session marked `stale`** by the presence sweep ([#158](https://github.com/robot-council/cli/pull/158)).
- **For a session holding `coordinator:direct`**, also the fleet's activity: other sessions going stale, gone or resumed, role changes and role requests, every `task.*` transition, and lock activity ([#115](https://github.com/robot-council/cli/issues/115), [#148](https://github.com/robot-council/cli/issues/148), [#159](https://github.com/robot-council/cli/pull/159)).

**Never:** narration, unless it is addressed to this session through `meta.to` or a task it holds in `meta.to_tasks`, which is how a coordinator answers a seat ([#313](https://github.com/robot-council/cli/issues/313)); and anything this session caused itself. A session also never reads its **own** `session.gone`, because core deletes its tokens in the same step ([#175](https://github.com/robot-council/cli/issues/175)); see below for how it learns that instead.

**Without a session in the `coordinator` role, no directive can be posted.** A directive needs `coordinator:direct`, which comes with that role, given to a running session from the fleet's administration page. Lock takeovers, and this session's own `stale` marking, still arrive without one. When a session joins a fleet where nobody holds the role, the bridge says so once on stderr ([#113](https://github.com/robot-council/cli/issues/113)). An empty sink and a fleet with nothing to say look identical.

## When the fleet ends a session

When the fleet ends a session (the presence sweep, or an administrator), the bridge learns it from a refused renewal and stops. Before stopping, it:

- writes a **`bridge.session-ended`** record into the sink, saying which session ended and that a new session needs a new bridge. That record survives the bridge's shutdown clear, so the agent's next turn reads it (v0.4.0, [#188](https://github.com/robot-council/cli/issues/188), [#219](https://github.com/robot-council/cli/pull/219));
- answers every tool call it had read and not answered with that same sentence (v0.4.4, [#226](https://github.com/robot-council/cli/issues/226)).

Any other failure to relay a call is answered too, with the reason, rather than left to time out (v0.4.8, [#245](https://github.com/robot-council/cli/issues/245)).

## The stop hook, briefly

The README's [script every harness runs](https://github.com/robot-council/cli#the-script-every-harness-runs) is the hook. Two properties matter to an operator:

- **Empty output ends the turn.** `pending` prints nothing when nothing is waiting, which is what keeps a hook from continuing every turn forever.
- **In Claude Code and Codex, the loop guard skips delivery on a turn the hook itself continued**: their payload sets `stop_hook_active`, and the script exits without draining. That is why a notice folded into such a turn waits for its repeat ([Starting a seat](Starting-a-seat-so-it-can-be-woken)). Cursor has no such field, so the script delivers on every continuation, and `loop_limit` in Cursor's own configuration is what bounds it.
