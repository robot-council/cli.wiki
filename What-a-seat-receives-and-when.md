# What a seat receives, and when

*Describes `robot-council/cli` v0.4.12.*

Two mechanisms deliver fleet news to an agent, and they do different jobs. **The stop hook delivers**: at the end of every turn it runs `robot-council pending`, which prints what is waiting and clears it, and the harness hands that to the agent ([#60](https://github.com/robot-council/cli/issues/60)). **The channel notice wakes** (Claude Code only): it starts a turn in an idle session so that the turn's end runs the hook ([#197](https://github.com/robot-council/cli/pull/197)). A notice never carries the events themselves.

Without the notice, an idle seat learns nothing until the operator next starts a turn: in the control run, the events arrived with an `ok` typed 45 seconds later ([#62](https://github.com/robot-council/cli/issues/62#issuecomment-5818226941)).

## The sink

The bridge follows the fleet's change feed every 10 seconds, backing off from 30 seconds to 5 minutes when reads fail, and writes whatever concerns its session into a **sink**, a file the stop hook reads:

- `$XDG_STATE_HOME/robot-council/pending/<key>.json`, or `~/.local/state/robot-council/pending/<key>.json` without `XDG_STATE_HOME`;
- `<key>` is derived from the service URL, the harness and the project, so **the hook has to name all three the way the bridge does**, or it reads a different, empty sink;
- readable only by you (mode `0600`), and holding at most 200 fleet events, oldest dropped first.

## Which events reach it

Decided on [#112](https://github.com/robot-council/cli/issues/112#issuecomment-5786358219), and extended since:

- **A directive** reaches every session. **Since v0.4.13, a directive that names `targets` reaches only the sessions it names** ([#269](https://github.com/robot-council/cli/issues/269), [#271](https://github.com/robot-council/cli/pull/271)); before that, a coordinator addressing one session woke all of them.
- **Work handed to this session** by someone else: `task.reassigned` naming it. A claim is always recorded against the session that made it, so it never arrives this way.
- **A task this session holds, moved by someone else**: `task.reassigned` or `task.cancelled`.
- **A lock taken from this session**: `lock.taken_over` or `lock.force_released`.
- **This session marked `stale`** by the presence sweep ([#158](https://github.com/robot-council/cli/pull/158)).
- **For a session holding `coordinator:direct`**, also the fleet's activity: other sessions going stale, gone or resumed, role changes and role requests, every `task.*` transition, and lock activity ([#115](https://github.com/robot-council/cli/issues/115), [#148](https://github.com/robot-council/cli/issues/148), [#159](https://github.com/robot-council/cli/pull/159)).

**Never:** narration, and anything this session caused itself. A session also never reads its **own** `session.gone`, because core deletes its tokens in the same step ([#175](https://github.com/robot-council/cli/issues/175)); see below for how it learns that instead.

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
