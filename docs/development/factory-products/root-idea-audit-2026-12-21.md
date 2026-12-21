# Root idea audit (2026-12-21)

**Status: finding only.** This is not an owner decision, a requirement or authorized work. It
changes nothing in [the task list](implementation-tasks.md). Source baseline: `95a6e847`.

A root idea audit asks whether the central idea behind a system is good, not whether its parts
are well built. Plans, recorded decisions, history and core Go code were read; most of the
roughly 238,000 lines of product code were not. Nothing was built or run. Bugs and security were
not reviewed.

## Verdict

**Bad idea for the desktop app.** Steering agents is a good idea. The weak idea is that Factory
keeps its own full record of all the work while GitHub and git already hold most of it. Much of
the machinery keeps those two records in agreement.

This verdict covers the one-person desktop app. The shared Soda OS host was not audited, and the
same engine may suit it.

## The real problem

One person wants coding agents to turn requests into reviewed, merged changes in their own
repositories.

## The root idea

To let one person steer agents, Factory runs a company-server workflow engine on their computer.
It records every permission, plan, attempt and GitHub action, and decides each next step from
that record.

1. Reconciling, freshness checks, retries and adoption exist because the local record can differ
   from GitHub. *Consequence.*
2. It can differ because Factory keeps its own workflow state, although
   [the plan](ideal-filetree-plan.md#outcome-and-scope) says issues and PRs "remain authoritative
   records on Fountain or GitHub". *Choice, and the root.*
3. The engine was extracted from SodaOS so both products share it. *Choice.*
4. Changes must be planned, reviewed, checked and merged safely. *Need.*

Candidates that are not the root:

- **Agent isolation:** a bad root idea, but already reversed by the 2026-11-26 decision. Only its
  remaining code is left.
- **Go plus Rust, and PostgreSQL:** these mostly follow from keeping the extracted engine (inferred).
- **The full plan, review, check and merge pipeline:** a deliberate owner decision (2026-11-06)
  that does not depend on this engine.

## Machines

Line counts are approximate, grouped by file name. Groups may overlap, so do not add them up.

| Machine | Fact about the desktop app | Needed? |
| --- | --- | --- |
| Per-task worktrees and agent runs | Agents need somewhere to work | Yes |
| Independent review, checks, merge rules | Owner decision | Yes |
| Desktop holds the GitHub token, not the agent | Owner decision | Yes |
| Feed and questions | Nothing on GitHub replaces the feed | Yes |
| Policy, operator, capacity, sponsorship and environment grants ([`effective_authority.go`](../../../pkg/factory/effective_authority.go)) | One person owns the computer and the spending | No; one on/off switch and a spending limit |
| Reconciling, recovery and adoption (about 20,000 lines) | GitHub can be asked directly | Mostly no |
| Journal per human comment, edit, merge and similar (about 7,000 lines) | Guards against sending twice after a lost reply | Mostly no; the risk is real, a smaller check may cover it |
| Root broker and isolated worker (11,265 lines) | Isolation was dropped | No; removal is already planned (slice 3) |
| Parallel child tasks (about 2,000 lines) | One Builder works sequentially; new native manifests use `max_children: 0` | Probably no; older records or another host may need it |

## Evidence

**Best case for the engine.** A company server has many people, shared money and shared machines,
so grants and strict records fit there. One engine also eases a move from Factory to Soda OS.

**Confirmed in the repository**

- One installed test journey, including its merge, took 357 GitHub calls
  ([task list, item 1](implementation-tasks.md#githubmuse-consolidated-todo-2026-11-12)). That
  measurement predates `8ce7526b`, which stopped many reads fetching the same data twice to prove
  nothing had moved. The current number is unknown.
- [The assumptions audit](standalone-assumptions-audit.md#conclusion) found server assumptions
  still active in the desktop's workflow contracts. It recommended targeted corrections, not a
  rewrite. This audit goes further than that one.

**Inferred, not proven**

- The two records will keep producing repair work.
- A simpler design would need far fewer GitHub calls and recover as reliably.

## Alternatives

| Option | Cost | Gives up |
| --- | --- | --- |
| **Thin conductor (preferred, unproven):** git and GitHub hold the work state; a small local database holds the feed, runs and spending | New core; part of the UI and agent-running code may be reusable | Detailed audit trail, easy sharing with Soda OS |
| Keep the engine, remove the grants and broker | Lowest risk, partly planned | The two records stay |
| Keep everything | No migration | Every new feature keeps paying for it |

## If this is picked up later

1. Slices 3 and 4 of [agents without isolation](implementation-tasks.md#agents-without-isolation-2026-11-26)
   are right whichever option wins.
2. Slice 6, marked optional ("agent commits; desktop reads HEAD"), points at the root and deserves
   more weight than its label suggests.
3. Before any rewrite, try the thin route on a throwaway repository without the engine: one issue,
   agent, PR, independent review, checks and merge. Stop it halfway and restart it.

**It passes** if it recovers from git and GitHub alone, sends nothing twice, and uses far fewer
GitHub calls than the engine does for the same journey, measured again at that time. **It fails**
if it needs its own workflow record to do that; the engine has then earned its place.
