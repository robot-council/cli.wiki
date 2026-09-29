# Joining the fleet and naming a project

*Describes `robot-council/cli` v0.4.31.*

## Joining the fleet

**Launching the bridge does not join the fleet** ([#127](https://github.com/robot-council/cli/issues/127)). Opening an editor is not a decision to join, so the bridge comes up with no session and no credential read. It answers the harness's handshake itself and lists one tool, `join`, which an agent calls when the operator asks it to, or when its instructions say the checkout works with the fleet. Joining reads the credential, starts the session, and tells the harness the tool list changed, so the fleet's tools are callable in the same turn.

**There is no `robot-council join` command, and that is the part to say out loud.** `join` is an MCP tool, so nothing is typed at a shell: in a session with the bridge wired up, you ask the agent, and the agent calls the tool. All of these work, because the agent maps what you said onto the tool's arguments:

```
join the fleet
join the fleet as coordinator
join the fleet for owner/name, work location primary
```

`join` takes three optional arguments:

| argument | meaning |
| --- | --- |
| `role` | `build`, `ci` or `coordinator`. Anything but `build` is **a request an administrator decides**, not a grant: the session holds `build`'s abilities until it is approved. |
| `repository` | `owner/name`, when the checkout cannot say or says wrong. Read from the checkout otherwise. |
| `work_location` | which working copy this is. Read from the checkout otherwise. |

**Both are read from the checkout, so usually you name neither.** `repository` comes from `git remote get-url origin` and resolves only for GitHub hosts; `work_location` is a linked worktree's own name, or `primary` in a main checkout. From a worktree at `robot-council-cli-a` whose `origin` is this repository, a bare `join the fleet` reports `robot-council/cli` and `robot-council-cli-a` without being told either.

Name them when the default is wrong, which is three cases and no others:

- **The checkout cannot say.** No `origin`, a remote that is not GitHub, or a git that hangs leaves `repository` null. The session still joins; it just cannot say where it is.
- **The checkout says something true but unhelpful**, such as a fork, where the work is tracked under the upstream name.
- **The directory name is not the label you want.** A work location exists to be compared *across machines* -- `josh-office` and `josh-home` both running `a` of one repository -- so a checkout called `robot-council-cli-a` on one and `cli-a` on the other reads as two places and defeats the comparison.

**`work_location` is lowercase.** The service takes `^(?!\.+$)[a-z0-9_.][a-z0-9._-]*$` and at most 32 characters, so `robot-council-cli-a` is accepted and `Robot-Council-A` is refused. `repository` is the more permissive of the two: `owner/name`, mixed case allowed, at most 140 characters. Either refusal happens at the service, after the session has started, so it arrives as a join that reports a problem rather than a silently wrong label.

**A machine that cannot join still comes up.** With no credential, `join` answers with what is missing, in a tool result the agent can relay, where the bridge used to exit at launch with a line most harnesses bury. Calling `join` a second time is refused and leaves the session already held open.

**To join every time a checkout launches**, add `--auto-join` after `mcp`, and `--role=<role>` beside it to ask for a role; that role is still only a request. The outcome of an automatic join goes to stderr, prefixed `robot-council:`.

**A session that runs parallel work through subagents can declare a capacity**: how many tasks it will hold at once ([#302](https://github.com/robot-council/cli/issues/302)). Pass `capacity` to the `join` tool, or `--capacity=<n>` beside `--auto-join`. Omitted, the fleet holds a session to one task at a time. The fleet caps a declared capacity at the seat's limit, which the developer sets in the fleet's seat settings, and at 16. The join result says what is in effect, and says so plainly when the cap lowered it. A value that is not a whole number of 1 or more is refused before any request: from the `join` tool with an error, and from `--capacity` by not joining automatically. It needs `robot-council/core` v0.7.0 or later; an older fleet ignores it, and the join result says it reported none.

**A seat's cap raised or lowered after the join reaches the agent** (v0.4.30, [#324](https://github.com/robot-council/cli/issues/324)). The fleet applies a new cap to running sessions without a restart, and the join result said the capacity only once. So the bridge reads the session's capacity every five minutes, and when it differs from what the agent was last told, it leaves an entry in the sink naming the old and new values. The stop hook delivers that entry at the end of a turn, and a Claude Code seat is woken for it with a channel notice. Two changes before the agent reads the first reach it as one, from the value it last saw.

**A joined session can leave the fleet without its bridge stopping** (v0.4.31, [#336](https://github.com/robot-council/cli/issues/336)). A joined bridge adds a `leave` tool to the fleet's own, for when the operator asks the agent to take the session off. It does what a shutdown does: the fleet ends the session and releases the tasks and locks it held, and the sink loses its fleet events. Under Cursor, it also deletes the join record, so a reload does not rejoin. The bridge then offers `join` alone, so the operator can rejoin later without restarting anything.

**The agent reports the branch a task is built on, once that branch exists** ([#238](https://github.com/robot-council/cli/issues/238)). Taking up a placed task is the agent's own `task_start`, which moves it to `in_progress`. The branch comes later: a lane usually creates it after starting, so the fleet's `task_branch` tool takes it then, from the session holding the task. The agent calls it with what `git branch --show-current` prints in the checkout it is working in, and does not call it from a detached `HEAD`, where that prints nothing. The bridge does not fill the branch in itself: it runs where the harness launched it, which is not the agent's checkout once the agent works in a worktree. `task_branch` exists on a service that includes [`robot-council/core#333`](https://github.com/robot-council/core/issues/333).

## Naming a project

`--project` is a **label on a session**, not a filesystem path. It does not decide which credential is used — that is the harness — and the service never resolves it to anything. Its whole job is to let a fleet tell one checkout's sessions from another's.

**Write it as `<org>/<repo>/<worktree>`:**

```
UAMS-Web/uams-statamic/a
UAMS-Web/wordpress-importer/ci
```

Leave the last segment off for a checkout that is not a worktree.

### The label is now two fields, and both are read from the checkout

The fleet stores **a repository and a work location** as separate fields rather than one label a reader has to parse, and the bridge proposes both from the checkout it is already running in. In an ordinary checkout you need neither flag:

| field | read from | example |
| --- | --- | --- |
| repository | the `origin` remote, reduced to `owner/name` | `UAMS-Web/uams-statamic` |
| work location | the git worktree's own name, or `primary` for the main checkout | `a`, `ci`, `primary` |

Override either with `--repository` or `--work-location`, independently — naming one does not stop the other being read. A written value is judged by exactly the rules a read one is, so writing it out is not a way to send something the fleet will refuse.

**A read value is a proposal, not a fact.** Neither field decides anything: they stay client-supplied, exactly as `--project` always has, and neither reaches an authorization decision. What changes is that they are right by default rather than right by diligence — a label typed once per worktree and never revisited is the kind that is wrong for months, because nothing ever contradicts it.

**`--project` still works and is still sent.** The fleet splits it into the same two fields when a client names *neither*, so nothing needs changing to keep working.

### Why it was written out, and what reading it answers

A folder name is the obvious source and the wrong one, for three reasons, all of them measurable. Reading the **remote** rather than the folder answers two of them, and the third is why a read value can still be overridden:

- **A folder name loses the organization.** `uams-statamic` alone is not a repository; two organizations can both have one. *Answered:* `origin` carries `owner/name`.
- **A path does not fit.** `ProjectId` accepts `[A-Za-z0-9._/-]` — forward slash is in it, **backslash is not** — so `C:\Users\Josh\Herd\uams-statamic-a` is refused by the service outright. A configuration that interpolates `${workspaceFolder}` fails at the far end, mid-wire-up, rather than where it was written. *Answered:* nothing derived is ever a path.
- **A worktree is whatever that machine called the directory.** A worktree at `uams-statamic-a` on one machine and `statamic-a` on another reports two places for one thing, which defeats the comparison the label exists for. **Not answered, and not answerable by any derivation** — which is why the work location is a proposal and `--work-location` exists. If the fleet wants short, comparable labels, that is a naming convention to agree once and apply everywhere.

One more for anyone tempted to derive it with a script: worktrees are often **siblings** of the primary checkout, so `…\uams-statamic` is a string prefix of `…\uams-statamic-a`. A prefix comparison matches the wrong one; anchor on the separator.

### The length bound, and what to do when a name is long

`ProjectId` allows **128 characters**. The shape above fits comfortably for ordinary names — the examples are 24 and 30 — but GitHub permits a 39-character organization and a 100-character repository, and those do not fit. Measured on 2026-09-21:

| value | length | verdict |
| --- | --- | --- |
| `UAMS-Web/uams-statamic/a` | 24 | accepted |
| 39-char org, 85-char repo, 2-char worktree | 128 | accepted |
| 39-char org, 86-char repo, 2-char worktree | 129 | **refused** |
| 39-char org, 100-char repo, worktree | 142 | **refused** |

For a repository whose full name does not fit, drop the organization and use `<repo>/<worktree>`. Be consistent across machines: the label is only useful if every machine writes the same one for the same checkout.

### Where it goes

After `mcp`, as an argument to the bridge rather than an environment variable — one harness config serves one checkout, so it belongs beside the command.

**Verified 2026-09-21** on Claude Code 2.1.236 against a live fleet:

```bash
claude mcp add robot-council \
  -e ROBOT_COUNCIL_SERVICE=https://your-fleet.example.com \
  -e ROBOT_COUNCIL_HARNESS=claude \
  -- robot-council mcp --project=UAMS-Web/uams-statamic/a
```

That wrote `"args": ["mcp", "--project=UAMS-Web/uams-statamic/a"]` and `claude mcp list` reported `Connected`.

For Cursor and Codex the flag goes in the same place — the `args` array, after `"mcp"`. **Not run for either**: neither harness was launched with a `--project` on the machine this was written on, and the existing sections say which harnesses have been run and which have not.
