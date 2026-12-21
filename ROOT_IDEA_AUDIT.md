# Root idea audit

Judges whether the central ideas are good, not whether the parts are well built. Findings only:
nothing here is a decision or a task until the owner says so.

## Whole project: the Factory desktop app

- **Verdict:** Bad idea
- **In one sentence:** Steering agents is a good idea, but Factory keeps its own full record of all
  the work while GitHub and git already hold most of it, and much of the machinery keeps those two
  records in agreement.
- **Decision:** Open
- **Audited:** 2026-12-21, at `95a6e847`
- **Covers:** the one-person desktop app. The shared Soda OS host was not judged; the same engine
  may suit it.
- **Read:** plans, recorded decisions, history and core Go code. Most of the roughly 238,000 lines
  of product code were not read. Nothing was built or run.

### The real problem

One person wants coding agents to turn requests into reviewed, merged changes in their own
repositories.

### The root idea

To let one person steer agents, Factory runs a company-server workflow engine on their computer. It
records every permission, plan, attempt and GitHub action, and decides each next step from that
record.

### Trace

1. Reconciling, freshness checks, retries and adoption → the local record can differ from GitHub.
   *Consequence*, because one record could not disagree with itself.
2. The local record can differ → Factory keeps its own workflow state, although
   [the plan](docs/development/factory-products/ideal-filetree-plan.md#outcome-and-scope) says
   issues and PRs "remain authoritative records on Fountain or GitHub". *Choice, and the root.*
3. Factory keeps that state → the engine was extracted from SodaOS so both products share it.
   *Choice.*
4. An engine drives the work → changes must be planned, reviewed, checked and merged safely. *Need.*

Rejected as the root:

- **Agent isolation**, because the 2026-11-26 decision already reversed it. Only its code remains.
- **Go plus Rust, and PostgreSQL**, because they mostly follow from keeping the extracted engine
  (inferred).
- **The full plan, review, check and merge pipeline**, because it is a deliberate owner decision
  (2026-11-06) that does not depend on this engine.

### Machines

Line counts are rough, grouped by file name. Groups may overlap, so do not add them up.

| Machine | What it is for | Fact that supports it (source) | Needed? |
| --- | --- | --- | --- |
| Per-task worktrees and agent runs | Give agents a place to work | Agents edit code (AGENTS.md) | Yes |
| Independent review, checks, merge rules | Keep bad changes out | Owner decision (assumptions audit) | Yes |
| Desktop holds the GitHub token | Keep the login away from agents | Owner decision (AGENTS.md) | Yes |
| Feed and questions | Let the person steer | Nothing on GitHub replaces the feed (inferred) | Yes |
| Policy, operator, capacity, sponsorship and environment grants ([code](pkg/factory/effective_authority.go)) | Decide who may run and pay for what | Says the opposite: one person owns the computer and the spending | No; one on/off switch and a spending limit |
| Reconciling, recovery and adoption (about 20,000 lines) | Bring the two records back together | GitHub can be asked directly | Probably smaller, by a lot |
| Journal per human comment, edit, merge and similar (about 7,000 lines) | Avoid sending twice after a lost reply | The risk is real | Probably smaller |
| Root broker and isolated worker (11,265 lines) | Isolate agents | Says the opposite: isolation was dropped | No; removal is planned (slice 3) |
| Parallel child tasks (about 2,000 lines) | Split one task over several agents | Says the opposite: one Builder works sequentially | Probably no; older records or another host may need it |

### Why it holds up, or doesn't

- **Best case:** a company server has many people, shared money and shared machines, so grants and
  strict records fit there. One engine also eases a move from Factory to Soda OS.
- **Confirmed:**
  - One installed test journey, including its merge, took 357 GitHub calls
    ([task list, item 1](docs/development/factory-products/implementation-tasks.md#githubmuse-consolidated-todo-2026-11-12)).
    That predates `8ce7526b`, which stopped many reads fetching the same data twice. The current
    number is unknown.
  - [The assumptions audit](docs/development/factory-products/standalone-assumptions-audit.md#conclusion)
    found server assumptions still active in the desktop's workflow contracts. It recommended
    targeted corrections, not a rewrite. This audit goes further than that one.
- **Inferred:** the two records will keep producing repair work, and a simpler design would need far
  fewer GitHub calls and recover as reliably.

### Alternatives

| Option | Cost | Gives up |
| --- | --- | --- |
| Thin conductor: git and GitHub hold the work state; a small local database holds the feed, runs and spending | New core; part of the UI and agent-running code may be reusable | Detailed audit trail, easy sharing with Soda OS |
| Keep the engine, remove the grants and broker | Lowest risk, partly planned | The two records stay |
| Keep everything | No migration | Every new feature keeps paying for it |

Pick: the thin conductor, because it removes the cause instead of the symptoms. It is unproven.

### What disappears, and what stays

- **Disappears:** the grant stack, most reconciling and adoption, most of the per-action journals,
  the broker and isolated worker, and probably the child tasks.
- **Stays:** worktrees, agent runs, independent review, checks, merge rules, token custody, the feed
  and the shared interface.

### Next step

- **Do first:** before any rewrite, try the thin route on a throwaway repository without the engine:
  one issue, agent, PR, independent review, checks and merge. Stop it halfway and restart it. It
  passes if it recovers from git and GitHub alone, sends nothing twice, and uses far fewer GitHub
  calls than the engine does for the same journey, measured again at that time.
- **Right either way:** slices 3 and 4 of
  [agents without isolation](docs/development/factory-products/implementation-tasks.md#agents-without-isolation-2026-11-26).
  Slice 6, marked optional ("agent commits; desktop reads HEAD"), points at the root and deserves
  more weight than its label suggests.
- **This audit is wrong if:** the thin route needs its own workflow record to recover safely. The
  engine has then earned its place.

### Harm happening now

Not looked for. Bugs and security were not reviewed.
