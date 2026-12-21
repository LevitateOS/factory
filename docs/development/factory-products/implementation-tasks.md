# Remaining Factory work

Current product owner: [LevitateOS/factory](https://github.com/LevitateOS/factory).
This is the single current task list for finishing Factory, consolidated on
2026-11-08 from the milestone queue, assumptions audit, security handoff and
freshness requirements after redesign D1–D8. It includes unfinished behavior,
qualification, release work and unresolved decisions. On 2026-11-08 the owner
explicitly started the goal to execute Q01–Q30 in order. Factory is not finished.
Source/fixture completion never substitutes for connected, installed or security
qualification.

**Current snapshot (2026-11-12): INCOMPLETE, GitHub/Muse verification active.** The
owner has authorized full GitHub verification; Fountain remains outside this
pass. The [active recovery ledger](../untangle-codebase.md#retained-review-recovery-fix-2026-11-11)
records current checks, installed state and original external-fixture receipts;
Q17 below retains earlier scoped evidence. No whole product or
security gate is closed by source checks. Use the
[consolidated GitHub/Muse todo](#githubmuse-consolidated-todo-2026-11-12)
below as the current scoped continuation; dated Q prompts remain requirements
and historical evidence, not a competing current status list.

## Agents without isolation (2026-11-26)

Founder decision: Factory does not isolate agents on macOS or Linux. It runs the
user's installed agent CLI as the user, with the CLI's own login, in a visible
per-task worktree beside a per-project clone (`~/Factory/<owner>/<repo>`).
Unattended runs keep the CLI's own sandbox on (Muse: on by default; never pass
`--yolo`/`--disable-sandbox`). Kept: the desktop holds the GitHub token and does
every push, PR and merge; outside-contributor work is review-only and never
merged without a human; approved `setup.sh`/`check.sh` never run from an
outside-contributor head. The clone has no network remote and an empty
credential helper, so an agent shell can't reach the user's GitHub login through
git. This retires security gate 7 (D3) and the isolated-worker parts of gates
9–11; the root broker, isolated units, hidden users, sudo installers, CLI
downloads, Factory-held Muse credential, per-project login authorization and
the Execution controller all go.

Today even the Muse path stages source, reads context and prepares setup through
the root broker (`lib/desktop-runtime/src/factory_provider/broker.rs` is the one
seam), and execution readiness requires the installed broker socket. Slices,
each leaving the app working:

1. **Runs without the broker (Rust).** A same-user clone/worktree owner replaces
   `Staged::source`, `prepare_source`, `complete_candidate`, `read_source_context`
   and `read_source_setup`; readiness and recovery stop requiring the broker.
   Done (`factory_provider/local.rs`): on this Mac the app starts ready and
   recovers without the broker, and approved setup/check for both roles ran as
   the user under `<profile>/native-local` and passed. Product runs are only
   coder (still on the broker task workspace until slice 2) and reviewer (needs
   an open PR), so the first full agent run is slice 2's check. Linux still
   starts Muse via `systemd-run --user` (the user's own manager); moved to
   slice 3 with the Linux helper's process tracking.
2. **Implement in the worktree, publish through the existing Go path.** Serve
   the task protocol (Start/Checkpoint/Final) in-process against the worktree;
   the coder drops `--disable-write`/`--disable-shell`. Check: one connected run
   ends with a pushed branch and an open PR whose head equals worktree HEAD.
3. **Delete the isolated-worker path.** `cmd/soda-factory-broker`, worker units
   except the Muse helper, systemd units, `install-native-execution*.sh`, the
   isolated Rust owners and Go `isolated_system_worker` branches. Check: full
   build plus one slice-2 launch.
4. **Remove the login and placement ceremony.** One implicit "this computer's
   CLI" source; delete Muse sign-in/update, sponsorship authorization, role
   login pickers, the Execution controller and environment grants; `tool.rs`
   becomes discovery only. Check: fresh profile → GitHub sign-in → add project →
   automation on → a run starts with no Muse or controller step.
5. **Schema and docs.** Drop dead tables and fields; prune native checks;
   rewrite install/settings docs. Check: a retained profile upgrades and opens.
6. **Optional:** collapse the task protocol to "agent commits; desktop reads
   HEAD".

Open decision before slice 4: keep or delete Fountain `controller.rs`.

Background, not a task: the [root idea audit of 2026-12-21](root-idea-audit-2026-12-21.md)
questions keeping a separate workflow record beside GitHub. No work is authorized from it.

## GitHub/Muse consolidated todo (2026-11-12)

Scope: finish the GitHub/Muse assembly line and its required installed recovery
and update behavior. Fountain/appliance/parity work remains outstanding outside
this pass. Its absence does not block independent GitHub work. Task numbers do
not impose dependencies. This consolidation starts no checks or provider/model
effects and does not claim that implementation is finished.

**Evidence already available; reuse it.** Earlier real Muse runs establish
Architect/Builder work, publication, genuine Inspector → Fixer → re-inspection,
real app-bound CI and an allowed merge; a subsequent Architect/Builder succeeded
at that merged result. PR61 has a retained merge. PR62 has actual fork adoption,
Inspector/Fixer work, correction publication, real CI and a paid ready-to-merge
decision; its final merge, original-issue closure and accounting are now verified
in item2 below. The latest204-request check uses declared
role results and simulated GitHub responses: it establishes production merge
contracts and zero-call receipt recovery after credential withdrawal/restart,
not a new Muse Builder run or a new connected merge. Exact identities and
artifacts remain in the [active evidence ledger](../untangle-codebase.md#retained-review-recovery-fix-2026-11-11).

- [x] **1. Qualify complete installed GitHub request volume.** Qualified for the
  retained single-repository fixture on installed108/backend `c4dba2a`:
  startup0, Feed32, Work34 additional (40 before the fix), funded idle24/322.445s,
  merge command/initial completion192, diagnostic original completion20,
  automatic reconciliation/background51 and final Work refresh28. Current
  installed journey357 calls, with0 suppressed and one causal merge; baseline
  comparison96 plus fixture permission guard5 make458 calls for this qualification.
  Original merge reconciliation ends merged/revision8, source245/active0;
  no new inference or quota waiting/reset/rotation. Exact phase counters,
  installed inputs, original receipt and limits:
  [volume evidence](../untangle-codebase.md#installed-github-volume-qualification-2026-11-13-active).
  This qualifies the measured fixture, not arbitrary repository count or load.
  Remaining automated/installed/security scopes below stay open. Reuse the
  qualified reductions and controlled check (`006b50a`, `72aa783`, `a6a2cc2`,
  `ad6dc4c`) alongside this current connected evidence. Continue measuring later
  affected paths locally; never wait for quota, reset journals or rotate accounts.
  Admission remains required before any later connected check.

- [x] **2. Finish PR62's completion evidence reconciliation (Q15/Q17).** Its real
  paid-decision merge now commits and reconciles through installed108:
  command `1bc6784ba2c541b399e0b22a5b6a9bb6`, generation3, result
  `2513e1d640756e2e79d99b9398d846f7de5784db`. Original head/base, causal receipt,
  base containment, issue closure,245 charged minutes/0 active runs and restored
  fixture write permission are proved in item1's evidence. Original cancelled
  `261f778c1a874f3c9e0cbbd1989249c4` and all prior paid work stay preserved.
  The retained installed tree `goal108-final-tree-raw.json` exposes the exact
  status “Delivered: merge confirmed and original-issue closure confirmed.” on
  repository734/issue57, without truncation. Local receipt reconciliation on
  2026-11-13 joins the real review/correction, app-bound CI, original paid judgment,
  single committed merge and both closures; it adds no GitHub calls or inference.
  Q15/Q17 retain their broader remaining gates. Do not issue another merge or
  model call for this already merged candidate.

- [x] **3. Close automatic own-issue intake through delivery (Q16/Q26).** Verified
  2026-11-13 by joining original issue57/initial acceptance to its real
  Architect → Builder → PR58 → Inspector → CI → merge/closure. Existing installed
  pagination and physical wake evidence is reused. Installed109 reconnect keeps
  cursor59 and the exact acceptance, assignment, run, command and usage journals;
  no new model or charge. Connected native discovery plus disposable-PG policy
  withdrawal/re-enrollment refuses late replies; positive creator/policy I/O
  races and pre-spend authority/deduplication pass the existing real-PG checks.
  Native account withdrawal and actual source cancellation reuse their retained
  owner evidence. Exact scope, limitations and81-call total:
  [intake completion](../untangle-codebase.md#automatic-github-issue-intake-completion-2026-11-13).
  Broader installed revocation/worker-I/O obligations remain in item5.

- [x] **4. Close external PR adoption and automatic discovery (Q17).** Verified
  2026-11-13. PR61's retained principal `automatic-external-pr`, automatic origin
  and exact repository/PR-ID/head command hash prove its policy10 discovery entry;
  this was not a manual Inspect command. Its real Architect/review/CI/merge and
  PR62's explicit fork consent/correction/CI/paid merge are joined to retained
  restart. Current coordinator/PG checks refuse absent consent, automatic fork
  execution and changed head/base before setup or spending; startup replay,
  corrected-head deduplication and unknown-origin holds pass. No new provider
  or model call was needed. The production default remains off; the fixture's
  explicit opt-in was already on. Exact evidence and remaining boundaries:
  [external adoption completion](../untangle-codebase.md#external-github-pr-adoption-completion-2026-11-13).
  Deliberate malicious-fork escape/exfiltration checks remain for user-started
  Daybreak; broader installed/security obligations remain in items5–8.

- [ ] **5. Finish installed authority, custody and recovery composition (Q26).**
  Reuse installed login/keyring, real keyboard/window/second-launch,
  Quit/restart/wake, physical execution Retry and earlier standalone recovery
  evidence within their exact scopes. Actual installed provider-side OAuth
  revocation/refusal and re-consent now pass (`revoked111-settled.json` and
  `reconsent111-{return,connected,read}.json` in factory-installed-recovery-20261113).
  Remaining proof includes source/role withdrawal during provider/worker I/O;
  account/repository changes while work is pending; and the
  required worker crash/reboot/retirement reconciliation not already covered.
  Verify no future spend/send under withdrawn authority, exact settled charges,
  preserved candidates/receipts and no replay of unknown outcomes. Local account
  removal and simulated revocation do not replace provider-side revocation.
  Preserve human drafts/text and verify selected-repository policy/action states
  through the installed shared UI. Idle backend/database crash and reboot evidence
  does not establish active-worker recovery; individual role removal does not
  establish in-flight withdrawal. Reuse completed provider revocation evidence.

- [x] **6. Finish installed upgrades and update activation (Q28, GitHub/Muse
  slice, 2026-11-13).** Reused the real active Architect upgrade and native
  changed-release/captured-executable checks. Current107 concurrent migration,
  prior-writer/unknown refusal and reopen pass on a disposable retained103 copy.
  Actual installed118 downloads/verifies/selects Muse1.4.18 while retaining1.4.15;
  cached reopen passes. Hard-interrupted uninstall, original-capture recovery,
  replay and reinstall preserve live app/backend/PG bytes and original/copied
  profile/keyring/draft/pending-effect/candidate/receipt bytes. All owned native
  processes join; zero new inference, charges or GitHub calls. Exact checks and
  reused/current scope: [installed updates completion](../untangle-codebase.md#githubmuse-installed-updates-completion-2026-11-13).
  This closes item6, not whole Q28: current release/dependency publication and
  ordinary security reconciliation remain item7; Fountain remains outside this pass.

- [ ] **7. Reconcile GitHub release inputs and ordinary security evidence (Q30).**
  **Active reconciliation (2026-11-13):** current production candidate120 records
  clean source537d8a7, Go1.27.4/Rust1.100.0/Bun1.4.4/PostgreSQL18.7 and444
  notice entries covering all367 compiled registry crates and15 Go modules.
  Exact-prior app/helper activation, installed IPC refusal, native MCP/restart,
  encrypted-grant custody and current Muse1.4.18 verification now have scoped
  checks; no new paid inference or GitHub product call ran. Item7 remains open:
  published dependency run43363163689 passed on exact main3a99aa2; the current18.7
  disposable retained-profile migration/refusal check also passes.
  Explicit offline MCP root rotation is now implemented/native-verified at
  cc1e452: durable staged/active capability revocation, unchanged enrollment
  proofs, expected-root admission and original-command recovery/replay pass.
  [Exact scope/evidence](../untangle-codebase.md#mcp-root-rotation-implementation-2026-11-13).
  Candidate120 predates this change; current installed worker-boundary rotation
  and active-worker withdrawal/crash cases shared with item5 remain required.
  [Current evidence and precise gate gaps](daybreak-security-handoff.md#github-release-and-ordinary-security-reconciliation-2026-11-13).
  Check exact source/build/install revisions, current dependencies, notices/
  licenses, installer inputs and dependency-job publication against retained
  receipts. Historical source-job runs do not qualify current installed update
  delivery. For gates1–4 and the GitHub portions of gates6–12, identify and close
  each missing ordinary installed workflow/auth/IPC, isolation/tool, proxy,
  MCP/signer and retirement obligation using its existing owner/check. These
  gates are still Open; component evidence is not whole-gate closure. Record
  only exact hacking-like checks as Daybreak work; do not start Daybreak or
  silently defer ordinary gaps. Fountain-only gates5/13 remain outside this pass.

- [x] **8. Close the scoped completion ledger (2026-11-13).** The
  [current ledger](../untangle-codebase.md#scoped-githubmuse-completion-ledger-2026-11-13)
  maps all eight profiles, their handoffs and GitHub entry paths to retained
  evidence. Six profiles have real Muse evidence; Strategist/Test Pilot have
  controlled contract coverage, without a qualifying live role journey. Real
  PR56 correction/re-inspection, PR58 automatic delivery and PR61/62 external
  journeys are distinguished from the204-send simulated assembly check and
  installed checks with no model. Q15/Q16/Q17/Q26/Q28/Q30 scope and checkpoint
  accounting are reconciled without new inference, provider calls or app launch.
  Historical failures and unknown sends remain unchanged. **Only the ledger
  reconciliation closes here:** GitHub/Muse remains INCOMPLETE for items5/7 and
  missing live-role coverage; all13 broad security gates and whole Q30 stay open.

Current checkout is main; no owned app/check/permission guard was left running
at the last recovery checkpoint. Inspect actual process/journal state before
resuming. PR62 needs no further connected action. Continue with the uncovered
journeys in items5/7 and the live-role gaps recorded in item8, using request
admission and original-operation recovery;
independent missing installed/update work can proceed. Record concrete regressions
as implementation work under the affected item rather than declaring all remaining
work verification.

**Earlier implementation-only snapshot (2026-11-10).** Q15–Q17,
Q19 and Q21–Q29 remain outstanding. Source-only changes do not qualify these
requests or the 13 open security gates. The owner has deferred execution; no
builds, tests, installs, inference, provider effects or commits ran in this pass.
Use [Q30's single recovery/completion ledger](#q30) for the current remaining
work, retained evidence boundaries and next action. No Daybreak session started.

**Earlier scoped snapshot (2026-11-09, Factory `55c5adc`):** Q09–Q14, Q18 and Q20
are complete within their recorded ordinary scopes. Q15–Q17, Q19 and Q21–Q29
remain outstanding; Q30 retains its final completion criteria. The owner’s 2026-11-09
instruction replaces blanket numeric sequencing: implement ready work while
preserving actual dependencies, authorization and retained receipts.
All 13 broad security gates remain open. The historical ordered-goal pause is
superseded by the outstanding-queue instruction. A blocker affects only actions
that need its concrete missing behavior, input, authority or environment.
Unrelated work is preserved in the
stash identified under [Q10](#q10).

Jump to the [remaining checklist](#remaining-checklist),
[queueing and interruption rules](#queueing-and-interruption-recovery),
[open security gates](#security-closure-coverage),
[deferrals and decisions](#retained-uncertainty-and-decisions), or
[finalization prompt](#q30).

Read the [owner decisions and findings](standalone-assumptions-audit.md),
[selected language allocation](language-allocation.md),
[current security handoff](daybreak-security-handoff.md) and
[redesign decisions/evidence](../untangle-codebase.md) before dependent work.
The assumptions audit retains requirements/owner decisions; the handoff retains
security evidence and closure details. Task status and execution order live here.
Historical recommendations are not new requirements. Normal coding
agents may do routine security engineering; a user-started Daybreak session is
required only for work or checks that look like hacking.

## JEV connection (2026-11-25)

**Current scoped continuation: NOT STARTED.** The owner agreed the
[JEV connection design](jev-connection-design.md) and its three defaults:

1. When JEV is sure, work starts immediately, with "Wrong call? Choose where it goes"
   while nothing has started.
2. One TypeSafe key per Mac, with an optional model pin per project.
3. The long-context header stays off, so an oversized post becomes a Problem.

Screens are on the design canvas page "7 · JEV". The Muse stand-in was removed
in `07e6ea6b`.

**One JEV for every caller (2026-11-26).** `NativeJEV`
(`pkg/factory/runtime/native_jev.go`) is the only Go path to JEV. Its `ask`
journals each request as a `jev.ask` row and handles waits and refusals.
`native_server.go` gives the same instance to Feed routing, planning, next
work, context and contributions/delivery, and `native_worker_mcp.go` gives it to
agent consultations. Callers differ only by purpose. Plan review checks that the
opinion is the answer recorded in its `jev.ask` row. Verified on the test
repository: JEV chose context and reviewed issue #64's plan ("complete",
p=0.76), and the plan was recorded. Still to do from J3: the 0.70/0.30 band
with the unsure middle going to the user (acceptance stays at confidence ≥ 0.5
for now), and the J2/J3 controlled-reply native check.

Do the slices in order. Each slice delivers its behavior across Rust, Go and Lit
before the next one starts.

**Rules for every slice:**

- **Bounded requests first.** Each slice proves bounded TypeSafe request counts
  with controlled replies before any connected attempt. This applies the
  GitHub request-amplification rule to TypeSafe.
- **Ask before connected use.** A connected check uses a TypeSafe key that the
  user pastes into the app, and runs only after the user is asked. Nothing reads
  a key from local secrets.
- **Keep the cost bounded.** Each connected check sends at most a handful of
  requests, well under $0.01.

### J1 — Connect a TypeSafe key (Rust, shell UI)

**COMPLETE (2026-11-25), except Remove and first run seen live.** Commit `dcb42631`.

- `factory-credential-operation-check --typesafe NEW_PROFILE` passes against the
  loopback TypeSafe stand-in. It sends exactly 11 requests for 11 scripted replies:
  - 401, offline and 529 on connect store nothing.
  - 200 stores the key.
  - A refused replacement keeps the old key.
  - Check now marks a 401 refused and clears it on 200.
  - Offline and 429 leave the state unchanged.
  - Choosing a model and Remove send nothing.
  - No key appears in the profile directory.
- On the signed app (designated requirement `identifier`):
  - Accounts shows the JEV card.
  - An empty or too-short key is refused without a request.
  - The developer tools cannot fill the hidden key field.
- **Connected run on the signed app with the key the user pasted:**
  - TypeSafe accepted it and the account offers `jev-latest` and `jev-preview`.
  - After a relaunch, Accounts showed JEV connected with no Keychain dialog.
  - Later removed: the sidebar line that showed only JEV's connection. Every
    connection (Muse, JEV, GitHub, Fountain) is shown on Accounts alone.
  - Check now made one request and moved `checked_at` forward.
  - The record `jev-<profile>.json` is mode 0600 and holds no key.
  - The app log never mentions the key.
- **Not seen live:**
  - Remove, which ran only against controlled replies. The key stays saved for J2.
  - The first-run step, because the app has a project open.
- Usage ("This month") is J5.

**Behavior:**

- First-run step 3 and the Accounts JEV card can connect, check, replace and
  remove a key, as drawn on `JevAccounts` and `JevFirstRun`.
- The sidebar's "This computer" box shows the JEV line in three states:
  connected, not connected and refused.

**Rust (`lib/desktop-runtime`):**

- `credentials::Provider::Typesafe`, kept through the existing `keyring.rs`
  path that never shows a dialog.
- A non-secret record next to the key in `private_fs`.
- A `jev_provider.rs` connector with these operations:
  - verify: `GET /v1/models`
  - check
  - replace: verify the new key, then swap
  - remove
  - set the default model
- A base-URL override that works only in check builds, for controlled replies.

**Desktop (`cmd/soda-desktop/src/jev.rs`):**

- IPC commands `jev_status`, `jev_connect`, `jev_check`, `jev_set_model` and
  `jev_remove`, following the pattern in `signin.rs`.

**Lit (`frontend/desktop/accounts.ts`, `first-run.ts`):**

- The JEV card and the first-run step 3, with all states from the artboard.

**Verify:**

- **Controlled replies** through the existing credential operation check:
  - 200 stores the key.
  - 401 stores nothing.
  - Offline gives "can't reach".
  - Replace keeps the old key when the new one fails.
  - Remove deletes the item.
  - The key never appears in logs or in the profile record.
- **Signed build (designated requirement `identifier`):** connect a key the
  user pastes, relaunch, Check now, then Remove. There must be no Keychain
  dialog at any point.

**Done when** both checks pass and the UI states match the artboard. Commit.

### J2 — One ask path, first consumer: Feed routing (Rust, Go, Lit)

**IN PROGRESS (2026-11-25).**

- **Done:**
  - Rust `jev_ask` and `inspect_jev` on `/api/native/jev`, with the per-Mac gate.
  - Go `NativeJEV`, journaled as `jev.ask` rows in `factory_commands`, with
    retries on the existing coordinator pass.
  - Feed routing wired, with the 70% rule and "unsure" asking the author.
  - The five stall posts, and "How I decided".
  - The old Go HTTP and key-file code is deleted.
  - "Wrong call? Choose where it goes" (replaces "Give it to someone else"):
    the author picks another option JEV weighed, but only while nothing has
    acted on the decision. New work and existing-issue feedback start in the
    same pass, so in practice it is offered on discussion and question-back
    outcomes. `POST /api/factory/feed/posts/{id}/route`.
- **Controlled check passed:** `factory-credential-operation-check --typesafe`,
  23 scripted requests.
- **Connected (2026-11-25, signed app, the user's key):**
  - A Feed post that had waited for JEV was routed on the next coordinator
    pass by one real ask.
  - The answer was `new_issue` at 0.97 from `jev-1.14.0`, using 627 input and
    61 output tokens.
  - The `jev.ask` row finished with 1 attempt, and the post's routing holds the
    receipt. The post handed off to Issue Maker.
  - No GitHub issue was created. There was no Keychain prompt.
- **Not done yet:**
  - Moving the routing wording into `jev_questions.go`.
  - Restart reuse of an answered row, seen live.
  - Clicking "Wrong call" on a real post (held: see the GitHub request
    finding below).
- **Connected (2026-11-25, second post):** a discussion-style post routed to
  `discussion` in one JEV ask of 0.2 s. "How I decided" and "Wrong call? Choose
  where it goes" (New work, Issue #1; JEV's pick disabled) showed in the
  desktop window.
- **Blocking finding, GitHub request amplification:** that one post made 24
  GitHub requests in 5 s (`github-wire-budget.json`), about 4 s before JEV was
  asked. One Feed refresh makes 8. Submit and `PostContext.Capture` check
  repository visibility four times per post, and each check fans out in the
  connector. The Feed also does not re-read after posting until its 5-minute
  timer, so JEV's answer appears late. Fix the call path and prove bounded
  counts with controlled replies before more connected posts.

**Behavior:**

- A new Feed post is routed by JEV, and the routed agent picks it up.
- The post shows "Decided" with "How I decided": question, probabilities,
  rule, model, tokens and cost. It also has "Wrong call? Choose where it goes" until the work starts.
- When JEV is unsure, the post asks who should take it.
- The five stall posts from `JevFeed` replace `stalled_jev`.

**Rust:**

- `jev_ask`: `POST /v1/systemone` with a 30 s timeout.
- The error classes from the design.
- One rate gate per Mac, which honors `retry-after`.
- A refused key stops all asks without calling TypeSafe.
- `inspect_jev` for Go, over `/api/native/execution`.

**Go:**

- `pkg/factory/runtime/native_jev.go`, with a single
  `ask(ctx, decision)` function:
  1. Resolve the model.
  2. Write a command-journal row keyed by purpose, subject and digest. A paid
     answer is reused and never asked again.
  3. Validate the answer with the kept `control` validators. They now take a
     reply body instead of an `*http.Response`.
  4. Apply the rule in code.
  5. On busy or offline, store `retry_at`, which the single retry scheduler
     picks up.
  6. Resume work when `inspect_jev` reports connected.
- Question wording goes in `jev_questions.go`; thresholds stay in `judgment.go`.
- The usage receipt lives in the command outcome, with no new table: versioned
  model, input and output tokens, and attempt.
- `PostStalled` gains the five reasons.
- `PostJudge` is wired in `native_server.go`.
- Delete the Go HTTP and key-file code: `postSystemOne`,
  `postPriorityRequest`, `readPriorityKeyFile`, `TypeSafeKeyReadable`, and the
  `APIKeyFile` and `Client` fields.

**Lit (`frontend/factory/feed`):**

- The stall posts.
- The "How I decided" panel, which extends the existing `jev` decision record
  in `factory_feed_record.go`.
- "Wrong call? Choose where it goes".

**Verify:**

- **Native check with controlled replies:**
  - 200 routes the post with exactly one request.
  - 401 marks the key refused, and the next decision sends no request.
  - 429 with `retry-after` makes exactly one retry after the gate opens.
  - 529 and offline wait, then resume.
  - 400 and 422 post a Problem without retrying.
  - A restart reuses an answered journal row without sending again.
  - The key appears in neither logs nor PostgreSQL.
- **Connected check, after asking the user:** one post on an authorized test
  repository, routed by real JEV. Check its receipt in the journal and on the
  post.

**Done when** both checks pass. Commit.

### J3 — Plan review, priority and delivery (Go, Lit)

**Behavior:**

- **Plan review:**
  - At or above 0.70, the plan starts.
  - At or below 0.30, JEV asks for a new plan.
  - Between the two, the post asks the user ("Start this plan" or "Ask for a
    new plan"). The user's choice is recorded as the plan-review approval.
  - This replaces the `ErrJudgmentUnavailable` refusal in
    `checkIssuePlanReviewTx`.
- **Priority** picks the next work. When JEV is unsure, the order the user set
  stays.
- **Delivery** uses `SelectDelivery` with the existing thresholds. When JEV is
  unsure, it asks the user before delivering.

**Verify:**

- The J2 native check, extended:
  - each consumer sends one request per decision
  - the unsure band goes to the user
  - the approval provenance is stored
- Restore the plan-review advancement test removed in `07e6ea6b` as a real
  check through the controlled replies.

**Done when** the checks pass. Commit.

### J4 — Context choice, contributions and worker consultations (Go, Rust)

**Behavior:**

- **ContextChooser and CurrentChooser:** one Noul per candidate. Candidates at
  or above 0.30 are included; when unsure, the agent gets the wider set.
- **Contribution judgments** run through the same `ask`.
- **Worker MCP:** `SystemOneForWorker` is restored in `native_worker_mcp.go`
  and charged to its run.
- Update the stale "matches Rust MAX_MUSE_INPUT" limit comment in
  `native_mcp_signing.go`.

**Verify:**

- The native check through controlled replies, with one request per worker
  question batch.
- The offline worker-profile journey gets back its Builder, Inspector and Fixer
  coverage.

**Done when** the checks pass. Commit.

### J5 — Settings, usage and status everywhere (Go, Lit)

**Behavior:**

- **Settings decisions block,** as on `JevSettings`. It covers both states,
  the table of what JEV is asked and what Factory does with it, and this
  project's month usage.
- **Project model pin** in policy.
- **Usage totals:** `GET /api/jev/usage` sums the receipts in the command
  outcomes. Accounts shows the total for all projects this month.
- **Status:** `repository_status.go` gains `jev {state, waiting}`. The project
  list badge and the quick-jump entries read it, as on `JevElsewhere`.

**Verify:**

- Developer CLI `ui tree` on the running app shows each state.
- Usage sums match the receipts from J2–J4.

**Done when** both checks pass. Commit.

### J6 — Connected qualification on the signed app

**Behavior:** the whole journey on a signed build, with a key the user pastes,
on an authorized test repository:

1. Connect.
2. Route a post.
3. Plan check.
4. Delivery decision.
5. Revoke the key in the TypeSafe console, which should give the refused post.
6. Replace the key, which should resume the work.
7. Remove the key.

Record the results once here. Update A25 in
`standalone-assumptions-audit.md` to say JEV is connected.

**Needs from the user:**

- the key
- the go-ahead for test-repository writes
- revoking the old key in the console

## Where to continue

Q01 is Complete within its source/native scope. Q02 is Complete within its
source/component scope; Q03 is Complete within its configuration/admission scope.
Q04 is Complete within local placement scope; Q05 is Complete within ordinary
boundary admission scope; Q06 is Complete within ordinary preparation scope;
Q07 is Complete within ordinary native onboarding scope; Q08 is Complete within
ordinary native planning/execution scope. Redesign D1–D8 is complete within its
recorded scope, including the canonical Fountain ownership/gateway references.
These are completed prerequisites, not work to repeat merely because broader
milestones remain open.

Current continuation is the active recovery ledger linked above. The following retained
Q16/Q26 checkpoint predates the later successful delivery and source-only edits;
it is preserved as history, not the latest installed state.

**Earlier work: Q16/Q26 installed automatic issue intake.** Actual current49
from clean `6301fde7baea4b528a63244cf1ea747ee260f845` qualifies idle polling and
51-issue authenticated pagination without dispatch or spending. All locked
fixtures are closed with causal receipts. Installed manual creation command
`eb68fc37473342029f292a79819de812` creates issue#54 once as sodaos; the poller
records original-text/current-creator initial acceptance `d9d11a87668e338ad89bfda8a`.
Installed Resume explicitly reopens the policy-withdrawal gate. Automatic Architect
55b9d608ba352512bafaec9885018add succeeds; Builderdedb187e1c39140c20a48cd0066fc38a
settles failed without writes after misleading workspace validation errors.
See Q16/Q26 recovery below; preserve both runs before fresh authorized Retry.
Actual current46
reuses the complete Builder candidate, finishes independent typed review, real
app-bound CI, a distinct merge command and original-issue closure. Original
uncertain publication and all charges remain preserved; see Q26's active recovery.
Q25's selected Linux host matrix is qualified. Native Fountain controller/claim,
publication/review/CI/merge and installed preparation slices have scoped evidence;
their complete automatic/installed journeys remain outstanding. Native GitHub
rate-limit hold and merged UI readback pass. Current48 also qualifies retained
completion capture and paid release; current49 prepares both roles on the actual
merge result. Continue this new automatic journey and independent Fountain work.
Q14 stays complete; Q24's missing appliance affects
only appliance-dependent work. Q30's final completion criteria remain intact.

**Retained Q14 evidence.** Q14 passed the approved append-only
authoring contract and actual prepared/funded plan, walkthrough review, accepted
graph, confirmed-prefix restart and complete adoption after a lost reply and
write expiry. Original source charges and write identities remain unchanged.
GitHub conditional text replacement remains unavailable; the owner-approved
refinements are journaled comments. See [Q14's exact evidence](#q14). Inspect
existing delivery work and original receipts before any Q15 effects or inference.

Q13's admitted contribution assessment,
invitation/reply, grouped single-repository priority choices, eligibility/source
fences, actual native dispatch and original-charge recovery are in its
[completion evidence](../untangle-codebase.md#q13-completion-contributions-and-single-repository-queue-2026-11-08).
Queue objectives/worker inputs are declared; its selected worker's retained
outcome is cancelled, not a completed delivery. Mixed-repository judgment funding
remains unresolved and unavailable. Q12's live selected-source Feed, planning,
context and authenticated worker consultations, long-input Begin, exact accounting,
withdrawal/eligibility races and crash recovery are in its
[completion evidence](../untangle-codebase.md#q12-completion-selected-source-judgment-owner-and-consumers-2026-11-08).
Its first failed-start capture remains fenced; later success does not settle it.
Q11's connected CI and merge producer
contracts, exact receipts, reused source-preparation checks and three retained
ambiguous capture fences are in its [completion evidence](../untangle-codebase.md#q11-completion-connected-ci-and-merge-contracts-2026-11-08).
Q10's connected reader/writer, OAuth/gh-grant
and author/other-actor permission cases, remote revocation and observer migration
are verified in its [completion evidence](../untangle-codebase.md#q10-completion-connected-permissions-and-retained-provider-evidence-2026-11-08).
The fixture team's write permission and original review request are restored.
Q09's interrupted launch and lost initial
reply now pass through the real standalone owners, including abrupt owner loss,
retained restart and exact original-source accounting. Its
[completion evidence and limits](../untangle-codebase.md#q09-completion-standalone-launch-recovery-2026-11-08)
reuse controls, withdrawal, lost workspace reply and correction from `e91534b`
and `feaa292`. No live provider review or installed recovery is qualified.
Q30 remains the finalization pass.

Continue every ready outstanding request. Reuse scoped prior evidence, verify
actual dependencies and preserve the human CONNECT history and unavailable
historical crash/encoding causes. No task number, status label or later queued
message creates or discharges a technical dependency.

The required product outcome is the full automated pipeline, including reachable
setup/funding, accepted planning, Builder implementation, candidate publication,
independent agent review/correction, real CI, allowed merge, accounting and
retained recovery. Keep the existing workflow's phase ordering and journals.
Planning/local-change/PR-only modes were not selected. One
personal GitHub account must support independent agent inspection as COMMENT;
provider approvals and optional automation identities retain actual host rules.
The local owner controls execution/spending; never enable automation, choose a
paying source or switch accounts silently. Preserve the selected sequential
single-Builder model and existing bounded journals/cancellation/retirement.

## Outstanding non-Daybreak execution queue

**Owner override (2026-11-09):** Q14–Q29 are outstanding requests until their
required scope is verified or their own genuine blocking dependency is established.
Q14 is already verified within its recorded ordinary scope. Q30 may audit now;
its final completion still requires every mandatory outcome and its evidence.
The older fenced prompts below are retained scope/history. Their blanket numeric
ordering, finish-every-earlier-task, stop-at-first-blocker and stop-after-one-task
rules are superseded. Preserve their behavioral requirements, current authority,
uncertain-send/inference fences, human text and Daybreak boundary.

For each action state the concrete prerequisite it uses. Record a blocker once
in that task’s existing record and name exactly the actions it prevents; continue
independent implementation and qualification. Do not repeat blocker replies,
create status-only commits or ask the owner to resubmit the remaining queue.
These Q labels divide the existing A/T outcomes into executable scopes. They do
not replace or silently close the original milestones. Early scopes such as
boundary admission, configuration and component freshness can finish while their
parent integrated/installed milestone stays pending until its later named piece.
For each completion, record actual implementation commit(s), smallest defining
check/evidence, limitations, parent milestones/gates affected and any blocker in
this document; retain detailed security evidence in the handoff. If an earlier
piece was marked complete outside that scope, correct its record and finish it.

Follow AGENTS.md and the selected language allocation: Go owns durable product
policy/transactions, Rust owns native effects/custody/authenticated connectors,
Lit owns shared presentation and Fountain owns its host authority. Preserve human
text and unrelated edits, retained profiles/keyrings/worktrees and all evidence.
Use current official inputs, existing journals/owners/checks and authorized
fixtures/sessions. Do not introduce a framework, weaken admission, fabricate
receipts or replay unknown sends. Existing owner decisions remain binding.

**Daybreak boundary:** ordinary security engineering and ordinary real admission,
isolation, custody/recovery checks stay in this queue. No whole security gate is
automatically Daybreak-only. Only work/checks that actually look like hacking
require a user-started Daybreak session under AGENTS.md. Record each such exact
check, why it needs that session, affected gate and evidence still needed. Do not
run it here, invent an adversarial suite, waive it or infer Daybreak access.
A piece may be COMPLETE for its stated ordinary scope with separately named
Daybreak checks still pending; its broader gate remains open. If the missing
check prevents required ordinary admission or a downstream journey, report the
specific affected action as blocked; continue work that does not use that admission.

Mixed-repository funding may remain explicitly unavailable under the current
owner boundary; it is not silently decided or qualified by single-repository
checks. The final pass must report any unresolved decision and whether it blocks
a selected requirement. Likewise, preserve the human CONNECT history while
recording any newly proved current conclusion separately.

**Owner deferral (2026-11-08):** standalone Factory work does not require a
running SodaOS appliance. Shared Project stop/start qualification moves from
Q09 to Q24; do not start or rebuild an appliance to finish Q09. Once Q09's
remaining standalone requirements pass, this deferred appliance check does not
block Q10. Its evidence and broader gates remain pending in Q24. The ordered
goal remains paused after the bounded correction increment below.

### Queueing and interruption recovery

Queued requests remain outstanding across blockers, later messages and turn
boundaries. Recover existing operations, receipts, claims, cursors and processes
before effects. A prior COMPLETE reply/build/component check alone is insufficient;
reuse qualifying exact evidence and never replay an uncertain send or inference.

On interruption leave one concise recovery note in the existing active task
record: completed work, exact blockers and affected actions, owned edits, running
processes/uncertain effects and the next executable action. Keep original state
and human history. When an answer, implementation or evidence removes a blocker,
resume its retained work. A missing appliance does not block desktop packaging,
store migration or unrelated GitHub/Fountain code.

### Actual dependencies for outstanding work

| Scope | Concrete requirement for its full qualification | Work that can proceed independently |
| --- | --- | --- |
| Q15 | Working GitHub publication/review/correction/check/merge composition with exact current-source admission; recover original operations before effects and respect existing owner authorizations. | Retained-review recovery and unrelated source work do not need a new paid planning run. |
| Q16–Q17 | Admitted GitHub policy, exact issue/PR provenance and fork authority; functioning delivery phases for their full journeys. | Polling/cursors, admission, withdrawal and adoption implementation do not require the Q15 label to close. |
| Q18 | Actual configured Fountain host OAuth/enrollment/refresh and immutable profile proof. | Canonical host/desktop implementation and authorized host checks do not depend on GitHub. |
| Q19–Q21 | Current Fountain enrollment, central placement and per-operation grants; issue-only scope needs an actual issue-only fixture; publication needs a native candidate. | Host grant/journal/read/UI and transfer implementation can progress before any GitHub journey. |
| Q22–Q23 | Fountain policy/source consent, admitted execution/publication and host review/check/merge or fork authority. | Issue intake and external-PR adoption are separate entry paths; neither needs the other’s task completion. |
| Q24 | A current authorized installed appliance and its actual installation owners. Retired soda is forbidden. | Its absence blocks that installed appliance journey and shared Project stop/start only. |
| Q25 | Fresh matching payloads, production UI/notices/integrity and actual supported-host installer checks. The latest Q25 request explicitly keeps fresh qualification pending on Q24's appliance. | Packaging source work remains independent; historical Linux installer qualification is preserved. Do not infer permission to rerun it from queued requests. |
| Q26–Q27 | Actual installed Q25 assets; provider authority and implemented delivery/adoption for full journeys. | Installed sign-in/UI/lifecycle checks can proceed before provider delivery is complete. |
| Q28 | Disposable retained profiles and actual known-prior/current installed assets for upgrade/activation. | Store migration/refusal/reconciliation and installer recovery do not require completed CI/merge journeys. |
| Q29 | Both installed consumers of the same shared presentation owner and current selected-repository permissions. | Shared UI fixes/builds do not need appliance stop/start or all provider journeys to close. |

### Remaining checklist

Each link opens its separate copy-ready prompt in this same document. Q01–Q08
completion records follow the checklist; the requirement/qualification mapping
and all security gates follow the prompts. A pending row may already have
implemented components: finish its stated journey, not a replacement subsystem.

| Piece | What is still needed | Status |
| --- | --- | --- |
| [Q09 — execution recovery](#q09) | Ordinary standalone controls, withdrawal, correction, interrupted launch/write, lost replies and retained recovery verified. Shared appliance lifecycle remains Q24; installed recovery remains later. | Complete within ordinary standalone scope |
| [Q10 — GitHub permissions](#q10) | Supported connected permission cases, read-role COMMENT, UI/API pre-capture refusals, remote revocation and observer migration verified; fixture team permission/request restored. | Complete within ordinary connected scope |
| [Q11 — CI and merge rules](#q11) | Real app-bound CI/test-merge evaluation, current rule/ref/status/policy/permission fences, human veto restrictions and causal merge verified; unchanged merge/squash/rebase and source-preparation evidence reused. Ambiguous captures stay fenced; full composition remains Q15. | Complete within ordinary producer/operation scope |
| [Q12 — judgments](#q12) | Live selected-source Feed/planning/context adoption and authenticated worker probability/choice/score, long-input Begin, typed refusal, exact charges, withdrawal/eligibility races and crash recovery verified. Seeded work/content and broader composition limits remain explicit. | Complete within ordinary judgment owner/consumer scope |
| [Q13 — contributions and priority](#q13) | Admitted contribution preflight/claim/live assessment/invitation/authenticated reply and 256-candidate grouped queue choices, eligibility/source fences, native dispatch and original-charge restart verified. Declared queue inventory/worker and cancelled worker outcome stay explicit; mixed funding remains unavailable. | Complete within ordinary contribution and queue-producer/dispatch scope |
| [Q14 — Feed and graph authoring](#q14) | Approved append-only authoring, actual funded plan/review/graph, original-source charges and retained recovery verified. | **Complete within ordinary scope** |
| [Q15 — full GitHub delivery](#q15) | Prove one complete connected plan → Builder → publication → independent agent review/correction → real CI → allowed merge journey, with paid delivery judgment, accounting and interrupted-send recovery. | Pending |
| [Q16 — automatic GitHub issues](#q16) | Explicit-policy authenticated polling, original issue delivery, cursors, wake/restart, withdrawal, deduplication and pre-spend admission. | Verified ordinary intake scope, 2026-11-13; broader installed gates remain Q26 |
| [Q17 — external GitHub PRs](#q17) | Automatic same-repository discovery and explicitly consented fork adoption through actual review/correction/CI/merge, exact head/base refusal and retained recovery. | Verified ordinary scope, 2026-11-13; hacking-like fork checks require user-started Daybreak |
| [Q18 — Fountain login](#q18) | Configured-host native OAuth/enrollment/refresh, old-format migration, expiry/withdrawal, lost-reply recovery and concurrent first reads verified; installed journeys remain Q27. | Complete within ordinary configured-host/native scope |
| [Q19 — Fountain authority](#q19) | Complete central runtime placement, operation grants/journals/lookups and shared views; prove expiry/withdrawal and competing-controller refusal. Read enrollment grants no execution authority. | Pending |
| [Q20 — issue-only collaboration](#q20) | Explicit host capability, real issue-only PostgreSQL/SDK/API and production shared UI reads/writes, code/PR denial and restored permission verified. Installed desktop/appliance variants remain with their consumers. | Complete within ordinary host scope |
| [Q21 — Fountain publication](#q21) | Complete digest-bound candidate upload/staging and conditional branch/PR publication, exact receipts and lost-upload/write/withdrawal recovery. | Pending |
| [Q22 — automatic Fountain issues](#q22) | Prove explicit-policy automatic issue → work → review/correction/checks → merge, exact charges and no duplicate appliance/desktop dispatch. | Pending |
| [Q23 — external Fountain PRs](#q23) | Complete eligible external PR adoption with exact fork/head/base authority, actual workflow progression, withdrawal and retained restart. | Pending |
| [Q24 — installed appliance](#q24) | Qualify the real installed Fountain/Forge journey and shared Project stop/start, retirement/accounting and restart. Needs a current appliance; the retired `soda` host is not a test target. | Deferred; pending |
| [Q25 — Linux package](#q25) | Ship a fresh architecture-matching app/runtime/provider bundle with notices, integrity and supported single-user systemd host checks; prove safe/interrupted install without developer tools. | COMPLETE — Linux x86_64 Debian13/Rocky10.2 scope below |
| [Q26 — installed GitHub app](#q26) | Prove the installed full GitHub journey, real keyboard/UI, consent/revocation, execution retry, Quit/restart/wake and installed custody/recovery. | Pending |
| [Q27 — installed Fountain app](#q27) | Prove installed Fountain login, placement, funding, execution/upload/review/merge and external adoption, grant expiry/withdrawal and credential retirement. | Pending |
| [Q28 — upgrades and updates](#q28) | Qualify retained old/schema-93 profiles, concurrent/interrupted migrations, pending effects and active-run-safe update/uninstall; finish installed freshness/download/status activation. | Pending |
| [Q29 — shared UI parity](#q29) | Demonstrate the same meaningful shared presentation behavior in installed Fountain and desktop, with correct repository navigation and policy options. Reuse qualifying evidence; invent no cosmetic work. | Pending |
| [Q30 — finalization](#q30) | Verify all prior pieces, 15 milestone outcomes, 13 security gates, cross-repository commits and fresh release inputs. Fix concrete regressions, reconcile docs/notices/update publication and preserve original uncertain outcomes. Record exact remaining blockers or justified Daybreak checks. | Pending; last |

## Completed prerequisite records (Q01–Q08)

These scoped completion records and original prompts explain what has already
been done. They are not a second remaining queue. Owner clarifications and later
completion evidence supersede historical blockers or next-step statements here;
in particular, Q08's missing historical encoding cause was explicitly accepted
as unknown. The current remaining checklist above governs resumption.

<a id="q01"></a>

### Q01 — Desktop connection and current session

Owner clarification (2026-11-08): original pre-consent crash logs/cores were
confirmed lost. Q01 may close on current native diagnostics and the complete
connected lifecycle passing, with the historical crash cause explicitly unknown.
This supersedes a requirement to reconstruct that unavailable crash; it does
not waive any current lifecycle check. The human historical row/note below stays
verbatim. D1–D8 sources and recorded checks are unchanged since their verified
completion; their scoped evidence is reused, not treated as installed proof.

Completion (2026-11-08): Factory `d5b4506`, `67b6b16`, `5544082` fix first native
binding, unknown-status retirement/stale reads, stale account actions and GTK
restore. Real pre-consent, approved connected UI/keyring/draft/minimize/Disconnect/
refresh/Quit and unavailable-execution/retry checks passed; both native builds
and existing PostgreSQL identity/adoption cases passed. Exact commands/artifacts
and the aggregate protection-evidence correction are in the
[Q01 decision log](../untangle-codebase.md#q01-completion-current-native-session-2026-11-08).
Historical crash cause remains unknown. Installed/revocation/sleep-wake and all
security gates remain open in their later prompts; current CI protection refusal
does not qualify a successful canonical protection read.

```text
Implement Q01 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

Verify D1–D8 are complete within their recorded scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Reconcile the retained CONNECT evidence and the human Active versus committed Complete conflict. Preserve the original row/note verbatim; record any new operative conclusion separately. Use current native pre-consent diagnostics before a new browser challenge; retain the unavailable historical crash cause as unknown under the owner clarification above. Fix concrete failures and prove the actual production connect, account/repository switch, minimize/restore, reconnect, unknown/failed status, explicit Disconnect, execution-unavailable/retry and Quit paths. Do not infer physical/native behavior from a browser peer. Installed variants belong to Q26/Q27.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q02"></a>

### Q02 — Fresh inputs and provider-tool update owner

Completion (2026-11-08): Factory `cf44374`, `699106a`, `031b03d`, `5fa71ea`.
Actual native initial acquisition/sign-in/reopen, five-minute/pre-work refresh,
interrupted/change/status/captured-byte races and joined helper retirement passed.
Current source inputs and owning discovery/validation paths are implemented;
affected native UI/runtime/database/operation checks passed. See the
[decision log](../untangle-codebase.md#q02-completion-current-inputs-and-owning-update-paths-2026-11-08)
for retained evidence and precise rerun scope. Default-branch scheduled activation
is now verified: run42789329677 (schedule, main, exact
574182f1393fb291f1a8c5b98c91d6316747f047) passed Dependency validation, including
native configurations and all Go checks with real PostgreSQL. This closes the
source-job publication gap only. Installed component delivery/activation stays
Q25/Q28; no release/security gate is qualified here.

```text
Implement Q02 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish the current-input and Muse tool-owner path under docs/development/freshness.md: official stable discovery, integrity/required-protocol verification, initial acquisition/sign-in when needed, five-minute/pre-work refresh, interrupted download and changed-release/status races. Prove an active run retains captured bytes and a new run selects current verified bytes, without changing the selected model/source or personal launcher/login. Supply missing automatic dependency freshness coverage through existing owning update paths. Qualify source/component behavior here; installed delivery/activation remains Q28. Historical successful builds are not a current release baseline.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q03"></a>

### Q03 — Local-owner policy, role funding and judgment selection

Completion (2026-11-08): Factory `d4b05f0`. Full native UI/Go/PostgreSQL owner
configuration, disabled policy, explicit role/judgment choices, current allowance
prerequisites, model availability, conflicts and key-independent withdrawal passed.
[Decision/evidence](../untangle-codebase.md#q03-completion-owner-configuration-and-explicit-funding-2026-11-08).
The GitHub peer is declared read-only; the approved isolated Muse home is reused.
No paid execution, billing identity, installed or security gate closes here.

```text
Implement Q03 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q02 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish the reachable local-owner execution/spending and disabled-policy setup journey, with explicit separate coder/reviewer source/model choices and a separate explicit judgment choice. Prove current ownership, allowance/role/grant checks, conflict/readback and withdrawal without fallback or auto-enablement. Reuse the existing Muse session; do not require a separately verified billing identity where the owner exception applies. Do not select or charge a source silently. This prompt covers configuration and pre-execution admission; actual run charges, withdrawals and role execution are Q08/Q09/Q12/Q13.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q04"></a>

### Q04 — Canonical runtime placement

Completion (2026-11-08): Factory `23508db`. Actual native UI/Go/PostgreSQL
controller retirement/new generation, stale placement/workspace consent refusal,
explicit policy enrollment/disable and account/repository retirement passed.
Existing PostgreSQL controller-race and disabled/unfunded dispatch checks passed.
[Evidence and limits](../untangle-codebase.md#q04-completion-canonical-local-placement-2026-11-08).
No real repository intake or model call ran; missing execution remains unavailable.
The parent T12 milestone remains pending for remote Fountain placement in Q19.

```text
Implement Q04 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q03 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish canonical runtime placement/generation and explicit policy enrollment for local GitHub work before dispatch. Prove single-controller ownership, repository/account changes, stale generation/placement refusal and disabled/unfunded policy refusal. Preserve appliance admission and make missing execution ports explicitly unavailable. Do not start unattended intake. Remote Fountain placement is Q19; keep that part of the parent milestone pending until Q19 rather than inventing remote authority from local metadata.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q05"></a>

### Q05 — Native execution, MCP and custody admission

Completion (2026-11-08): existing canonical worker/native/MCP owners verified at
Factory `6c4dc40`, including current binaries and real isolated reviewer
finite/cancel/Quit plus public-Go-admitted coder MCP/result/restart journeys.
[Evidence and limits](../untangle-codebase.md#q05-completion-ordinary-native-boundary-admission-2026-11-08).
No new execution owner or admission bypass was needed. Real provider tasks,
startup/crash outcome recovery and installed/security qualification remain pending;
the earlier timed-out fixture run is retained for Q09, without a terminal claim.

```text
Implement Q05 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q04 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish ordinary native execution-boundary admission using the selected isolated worker and existing trusted CLI/native owner. Prove exact instance/profile/run/role/worktree bindings, distinct worker identity, mounted/resource/network limits, canonical current-work/tool catalog, backend/instance/expiry/revocation checks, native signing-key custody and bounded joined retirement with the existing finite execution/MCP checks. Keep reusable/root/IPC credentials outside worker/Go/UI observations. Use the existing owners, not a new scheduler/lease system. This boundary piece does not certify the complete provider task or crash/outcome journey: those are Q08/Q09, and parent execution/security gates stay open until their required evidence exists.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q06"></a>

### Q06 — Representative preparation and resource recovery

Completion (2026-11-08): `82e68b3`, `cb841bd`, `def29b7`. Actual larger shared UI
lifecycle build/offline worker snapshot, public/offline/DNS/budget behavior,
saturation/low-space refusal, same-run waiter/replacement, two interrupted public
transfers with retained reopen, and in-flight 512 MiB snapshot cancellation/reuse
passed. [Evidence, ceilings and limits](../untangle-codebase.md#q06-completion-ordinary-preparation-and-resource-recovery-2026-11-08).
Private registries remain unavailable. Installed workload and whole security/D3
qualification remain pending; failed historical outcomes are retained for Q09.

```text
Implement Q06 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q05 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish representative larger supported setup/check workloads through the real preparer/worker snapshot path. Reuse completed small cold Node/Bun/Go/Rust checks. Resolve the retained public-artifact HTTP failures; prove approved public-HTTPS/offline behavior, supported lifecycle scripts, interruption/DNS/address/limit handling, saturation/low-space refusal, same-run wait/replacement and overlapping/restarted preparation, snapshot cancellation and exact retirement. Keep actual time/tree/memory/storage ceilings explicit. Private registries remain unavailable without separately admitted custody. Installed workload qualification remains Q26/Q27/Q28.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q07"></a>

### Q07 — Connected onboarding, source review and accepted inputs

Verified increment: `41a1a17c9bab8615071fd92c5c8c90024286b991` prevents
approval of edited or unsuccessfully loaded source selections. The real native
UI journey reached both ready role preparations with consent still unverified;
path-count refusal and the 128 KiB aggregate boundary passed before
the display fixture's broker visibility was corrected.
`c55b33619b141e2598c5c9f84c4079467cab6b8d` additionally captures exact
command provenance in existing consent records and recovers a lost approval
reply after native restart/source change without replay. Fresh consent produced
both ready preparations for the corrected source; original journals stayed
byte-identical. `e91315300058cb4c42acdc0a5e8a3a6f668cf064` verifies the real shared
work-detail acceptance preview without fabricating consent.
`e095d91a9bf7185a4f7645787ab9fa5ec7c01d08` verifies account/controller/approval
withdrawal during controlled source I/O through the existing native check;
provider responses in those negative cases are declared.
`4bed2b1967b6e63a5b10cdc249dbe473c8a204da` completes the setup-specific native
body limit, bounded source reads, pre-consent planning-size refusal and real
64-file preparation/material readback. `a312951` explicitly refuses automatic
recovery of legacy commands lacking exact provenance; the actual retained-profile
UI check preserves their pending command and historical decisions without replay.
`9ecb2989a03b3ab03a132d94e7e0f8b4423c74a8` closes the remaining connected
comment/dependency acceptance and hidden/stale-input checks after the owner
approved the [fixture comment](https://github.com/LevitateOS/factory-team-public-check-20261106/issues/3#issuecomment-6720378010).
The real UI accepted the current native comment and prerequisite; exact accepted
inputs and approved planning-source assembly passed. Together with the retained
setup/bounds/recovery and controlled withdrawal evidence above, Q07 is Complete
within ordinary native onboarding scope. No model or installed qualification is
claimed; all 13 security gates remain open. Q08 is the next active prerequisite.
[Evidence](../untangle-codebase.md#q07-connected-setup-increment-2026-11-08).

```text
Implement Q07 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q06 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Finish the actual connected user journey from selected repository/target and reviewed setup/source files to both ready role preparations, acceptance preview and approved planning inputs. Prove changed-source consent, nonempty comments/dependencies, hidden/stale input refusal, selected-file aggregation/max bounds, current account/placement/approval withdrawal during I/O, native preparation restart/reactivation and retained pending-approval recovery without replay. Consent alone must not fabricate Verified/readiness. Use the current user-facing path rather than seeding prerequisite approval rows. Installed variants and merged-result preparation are verified in their later owning prompts.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

<a id="q08"></a>

### Q08 — Muse typed plan and sequential Builder completion

Complete within ordinary native planning/execution scope:
`5bd4c825a2bb076984d56d850684608b110d6b00` passes the approved
live two-task native Muse journey, including typed planning, public Builder
advancement, exact task/final receipts, candidate export, source accounting and
restart without inference replay. Combined live transcripts cover missing-file
read, output-ready, early-finish and reused-ID cases. The original source is
unchanged; the earlier single-task pass does not qualify sequential completion.
The owner accepted these current checks with the historical string payload's
producer-side cause explicitly unknown. No historical encoding fix is claimed.
Q09–Q11 are complete within their ordinary scopes; Q12–Q30 and installed/security qualifications remain pending. See the
[current evidence and limits](../untangle-codebase.md#q08-current-native-journey-and-remaining-historical-attribution-2026-11-08).

```text
Implement Q08 from /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md. Read its execution rules, mapped requirements and current evidence before editing. Work in /home/vince/Projects/factory, plus canonical owning repositories explicitly required by this piece.

First verify D1–D8 and Q01–Q07 are complete within their stated scopes using actual code, canonical commit references and retained checks. Finish the earliest incomplete prerequisite first. If genuinely blocked, record exactly what remains and stop; do not skip it.

Trace the original string-versus-object finish failure from retained native/MCP/CLI bytes, starting with run 518ab9643f2a381dd81b4814df003979 under /home/vince/tmp/fmuse-ready-admission8.z4gCPL/. Fix the actual encoding owner without weakening strict schemas, changing sources or inferring completion from final text. Prove real accepted planning, public coordinator Builder advancement, sequential implementation, exact task/output/final checkpoint identities, candidate export, original-source accounting and retained restart without inference replay. Include the live requalification of previously fixed missing-read, early-finish, reused-ID and output-ready failures in that journey. Preserve the original failed runs and historical child manifests; new implementation stays max_children: 0.

Preserve all pre-existing edits and human text. Follow the selected language allocation and Daybreak boundary. Reuse completed checks unless a specific change/risk requires another run; fixture proof does not qualify connected/installed behavior. Commit verified changes and update the central queue/handoff with exact references, evidence and remaining gates. Report COMPLETE only for this prompt's full ordinary scope; otherwise INCOMPLETE or BLOCKED. Do not start the next prompt.
```

## Remaining work prompts (Q09–Q30)

<a id="q09"></a>

### Q09 — Live work controls, source withdrawal and recovery

Complete within ordinary standalone execution recovery scope (2026-11-08):
`0b289f6` closes initial-reply coverage at both the connector and public Go launch
boundaries. Actual worker startup, abrupt owner loss before any product process
observation, exact retained restart, immutable stop-based original-source usage
and joined root/service retirement passed. Service journals and launch intent
remain byte-identical across restart. Builds and exact commands/artifacts are in
the [completion decision](../untangle-codebase.md#q09-completion-standalone-launch-recovery-2026-11-08).
D1–D8/Q01–Q08 code, exact commits and retained checks were reverified; no earlier
ordinary prerequisite remained. Reused `d7ec0c1`, `feb3b94`, `e91534b`, `feaa292`
for controls, withdrawal, lost workspace reply, actual local correction,
failed/successful/cancelled recovery and active-service/incomplete-receipt refusal.
Historical unknown sends remain fenced. No owned check/service remains running;
stashes and retained state are preserved. T05/T09 ordinary standalone evidence
advances, but all 13 broad security gates and connected/installed qualifications
stay open. Shared Project stop/start stays Q24. Requested/actual ceiling: Q09;
Q10 is next only on authorization, and was not started.

```text
Execute through Q09 — Live work controls, source withdrawal and recovery. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q09 despite the document's historical paused snapshot; it does not authorize work beyond Q09 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q08 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q09. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q09:
Current remaining gap: interrupted-launch/lost-initial-reply completion review. Reuse the verified native controls, source/role withdrawal, lost workspace reply, actual local correction and reopen evidence in e91534b and feaa292; do not rerun them without a concrete changed risk. Shared Project stop/start is deferred to Q24, and installed recovery remains in its later pieces; do not require SodaOS for standalone closure.

Finish actual standalone pause/resume/stop/retry/takeover behavior on admitted workers. Shared appliance Project stop/start is explicitly deferred to Q24 and is not a prerequisite for this piece. Prove exact receipts, current repository/account authority, missing/stale recovery refusal, source/role withdrawal while another source remains usable, cancellation, exact stop-based accounting and process/root/custody retirement. Complete interrupted launch/write/lost-reply, active-service/incomplete-receipt, candidate/outcome and crash/reboot recovery through the existing journals; include actual correction, not a fixture-supplied terminal result. Historical unsealed/unknown sends remain fenced without invented intent or replay. Keep unsupported token-task execution unavailable. Close only those parent execution gates whose full ordinary evidence is now present; installed recovery remains later.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q09, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q09, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q09; do not start Q10.
```

<a id="q10"></a>

### Q10 — Connected GitHub permissions and remote revocation

Complete within ordinary connected permission scope (2026-11-08):
`8f8ed8af297921cf65855c141f57c6ec114581a3` selectively restores and verifies all
six Q10 paths from stash `56669001735070eec7e9b381e6ac9e08ad3e3d4c`.
The stash and its unrelated README edit remain intact. Fresh user-approved
`sodaos` Factory OAuth (`read:org,read:user,repo`) with effective Read permission
passed actual WebKit comment/review availability and a committed COMMENT review;
merge/reviewer controls refused, POST returned 403 and exact-command GET returned
404, with unchanged PR/head and local grant withdrawal. Original team write
permission and review request were restored. Current native reviewer admission
passed 63 declared cases, eight invalid descriptors, serialization and retirement;
TypeScript/Lit, UI, Go and both desktop builds passed. Reverified D1–D8/Q01–Q09
and reused exact qualifying author/other-actor, OAuth/gh-grant, remote revocation
and migrated-observer evidence rather than repeating successful effects.
[Exact commands, artifacts, scope and limits](../untangle-codebase.md#q10-completion-connected-permissions-and-retained-provider-evidence-2026-11-08).
All owned checks stopped; historical uncertain commands and human writing remain
unchanged. T06-GITHUB/T11/A14 ordinary permission evidence advances; all 13 broad
security gates, Q11 rules and installed admission remain open. Requested/actual
ceiling: Q10; Q11 was not started.

```text
Execute through Q10 — Connected GitHub permissions and remote revocation. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q10 despite the document's historical paused snapshot; it does not authorize work beyond Q10 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q09 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q10. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q10:
Saved reviewer-permission edits are in stash object 56669001735070eec7e9b381e6ac9e08ad3e3d4c. Inspect and selectively restore the six paths listed in the handoff's pending reviewer-permission section against the current base. The same stash contains unrelated README work; preserve it and the stash rather than popping or dropping everything.

Finish the real action/token/role permission cases and provider-side revocation/refusal, including retained Go-observer consumer migration. Complete the six pre-existing reviewer-permission edits as one verified journey without overwriting unrelated edits. Use the exact pending-check scope in the handoff: effective read-only permission, actual WebKit controls, POST 403 plus exact-command GET 404, normal PR readback/local withdrawal and restoration of the original team permission. Local saved-account removal is not remote revocation. Preserve all original ambiguous commands and causal evidence; a current target cannot settle them.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q10, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q10, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q10; do not start Q11.
```

<a id="q11"></a>

### Q11 — Connected CI, provider rules and merge contracts

**COMPLETE (2026-11-08), ordinary producer/operation contracts.** Commits
`a9ecf59ed5c8fab668cbfa4ac2c75a0b00b632ff` and
`41e600d2692e12b85a960136728a5a0cc47e0c19`. D1–D8/Q01–Q10 were reverified
from actual owners, exact ancestor commits and retained checks. Real app-bound
Actions CI, test-merge identity, human veto/approval restrictions, method/head/base/
status/policy/permission changes and a causal current merge passed. Retained real
merge/squash/rebase and native merged-source import/setup evidence was reused;
the new result was authenticated and its Git objects verified. Current receipt,
restart/replay, policy fence, cancellation and withdrawal passed in
`/home/vince/Projects/q11-owner/`; team permission and fixture settings are restored.
Three earlier ambiguous fixture captures remain fenced without replay; none is
settled by later success. Unsupported rules remain unavailable and personal agent
inspection stays COMMENT. [Exact checks, receipts, held commands and limits](../untangle-codebase.md#q11-completion-connected-ci-and-merge-contracts-2026-11-08).
Full coordinator/model/next-Builder composition is Q15; installed qualification
and all 13 broad security gates remain open. Requested/actual ceiling Q11;
Q12 was not started.

```text
Execute through Q11 — Connected CI, provider rules and merge contracts. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q11 despite the document's historical paused snapshot; it does not authorize work beyond Q11 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q10 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q11. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q11:
Finish connected nonempty/app-bound checks, test-merge evaluation, current branch/protection/method facts and policy/head/base/status/permission races. Prove supported merge/squash/rebase receipts, exact reviewed candidate versus resulting commit, provider approval/human-veto restrictions and merged-result source preparation. Personal-account agent inspection remains COMMENT; optional designated automation votes must obey real provider rules. Required CI must come from actual supported runners for its claimed scope. Unsupported complex rules stay explicitly unavailable. This qualifies the producer/operation contracts; Q15 proves their complete coordinator/model composition.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q11, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q11, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q11; do not start Q12.
```

<a id="q12"></a>

### Q12 — Judgment owner and planning/worker consumers

**COMPLETE (2026-11-08), ordinary judgment owner/consumer scope.** Commits
`51a80d4772af4b945484d56886b2525def50fbad` and
`39712e231a93b939fa72673dfc81de6433286709`. D1–D8/Q01–Q11 were checked against
actual owners, exact ancestor commits and retained checks. Live selected Muse
inference passed authenticated Feed admission, planning consolidation/advice,
eligible context choice and authenticated native worker probability/choice/score.
Production Begin passed a 271,060-byte prompt with JSON wire above 512 KiB.
Typed rejection, original-source/model/process accounting, active source and worker
withdrawal, superseded planning, retained restart and abrupt owner-loss recovery
passed without inference replay or alternate-provider fallback. Checks and joined
cleanup: `/home/vince/Projects/q12-{connected3,connected4,worker2,worker-race,long2,crash}/`.
The failed typed answer and original output-limit call are settled from their
original receipts; failed-start command `b5922f32fec1b1415c679bdedd8b2418` remains
reserved without an outcome and must not be resent. Planning content/context
scope and native work inputs are declared; the consulted answers and provider
calls are real. [Exact receipts, scopes and limitations](../untangle-codebase.md#q12-completion-selected-source-judgment-owner-and-consumers-2026-11-08).
Q13 contributions/queue, Q14 authoring/graph, Q15 complete delivery, installed
qualification and all 13 broad security gates remain open. Requested/actual
ceiling Q12; Q13 was not started.

```text
Execute through Q12 — Judgment owner and planning/worker consumers. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q12 despite the document's historical paused snapshot; it does not authorize work beyond Q12 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q11 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q12. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q12:
Finish selected-source judgment adoption through real Feed admission, planning/advice/context selection and authenticated worker probability/choice/score consultation. Prove production Begin including long input, typed result validation, exact captured source/model/accounting, current policy/source/worker admission, withdrawal/eligibility races, abrupt-crash recovery and retained no-replay settlement. Reuse the already completed tool-free judgment and declared formats; no TypeSafe/JEV or alternate-provider fallback is required. Contributions/queue selection are Q13, Feed creation/graph are Q14 and complete paid delivery judgment is Q15.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q12, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q12, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q12; do not start Q13.
```

<a id="q13"></a>

### Q13 — Contribution invitations and queue preference

**COMPLETE (2026-11-08), ordinary contribution and single-repository queue
producer/dispatch scope.** Commits
`50a2d209e69a2eca04248f71d9522844c7d5c93b`,
`6cb79cc2da1ed1dc2449b72c2418aeba246ad9c6` and
`ec4dc079f615cb4df099866fc9a2941b21b1618b`.
D1–D8/Q01–Q12 were verified against actual owners, exact ancestor commits and
retained checks. Real selected Muse assessment passed current worker/source
preflight, claim, the original three formulations, usefulness gate, invitation,
authenticated inbox/discussion/reply, single consumption and retained reopen in
`/home/vince/Projects/q13-contributions4/{result.log,recovery.log}`. Actual helper
withdrawal/accounting and allowance controls were reused within their recorded
scope. Roles remain sequential, with one bounded three-question batch per role.

`/home/vince/Projects/q13-queue4/{resume.log,resume3.log,settlement.log,final-journal.json}`
retains two real 256-candidate tournaments (255-member group and two-member final),
eligibility loss after selection, funding-role withdrawal/reactivation refusal,
the fresh selected native dispatch and exact original-source charges across
restart. Four choice calls and one interrupted startup context call each have
one original minute; the selected worker has one admitted-run minute through
its retained native stop. The fixture accounting assertion stopped its owner
after launch: the worker and context call were cancelled and reconciled without
relaunch or inference replay. This qualifies selection/dispatch and recovery,
not successful worker delivery. Accepted queue objectives/local CLI worker are
declared; authenticated account admission, model answers and native effects are
real. All owned processes/checks and fixture units are joined.

[Exact receipts, scope and retained attempts](../untangle-codebase.md#q13-completion-contributions-and-single-repository-queue-2026-11-08).
Mixed-repository funding is still an unresolved owner decision and stays
unavailable; no payer or provider fallback was invented. Q14 authoring/graph,
Q15 complete delivery, installed qualification and all 13 broad security gates
remain open. Requested/actual ceiling Q13; Q14 was not started.

```text
Execute through Q13 — Contribution invitations and queue preference. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q13 despite the document's historical paused snapshot; it does not authorize work beyond Q13 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q12 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q13. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q13:
Finish the actual admitted-role contribution assessment from current eligibility/allowance preflight through claim, real inference, invitation and reply. Finish same-repository queue tournaments, including grouped choices, selection/dispatch, current eligibility/source withdrawal and retained exact charges/results. Preserve sequential per-role questions and the existing usefulness/admission rules. Mixed-repository funding remains an owner decision: resolve it if required for this piece, otherwise retain its existing explicitly unavailable boundary and report the decision as pending; do not invent a paying source. Prove the supported single-repository journey without claiming mixed-repository qualification.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q13, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q13, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q13; do not start Q14.
```

<a id="q14"></a>

### Q14 — Feed authoring, conditional refinement and graph delivery

**COMPLETE within ordinary scope (2026-11-08), requested ceiling Q30.** Code:
`c04575c4dc245da8758c27aa806a8f21ed31d2bb`,
`b5c15c9ffa867ebbf7ec21bc445f1a2ef5542a6c`,
`e12c73fb325f520383f60526979371937523cd05` and
`b8a4ee1d42535e616d90bdde5aa9bf90ba18a760`.
The retained authoring below and the distinct actual accepted-graph journey now
pass through the real native owners. Graph planner `3b167d55c0fab4ae5d348b2c6f935a4c`
authored two tasks and one dependency at the approved source. The owner explicitly
authorized a fresh walkthrough review after the cancelled original; original
failure/charge `dd9b101f61f9cbbb6d48f060d1a4b8bb` remains intact. Completed review
`58f453d7698e66f856bc0a84866faf0f` and consistency
`6e39592718e395549178ac6a73bd9b2d` were reused without replay.
Graph `intent-d444444444444444444444444` created #16/#17 and their dependency.
`graph-generation.log` proves the first confirmed prefix, zero task bindings and
execution assignment, native restart and the second issue; its later reply was
lost after all three writes committed. `graph-known-receipt-recovery.log` proves
full verification/adoption after original write expiry; its final assertion used
the wrong acceptance identifier, corrected by read-only `graph-retained.log`,
which passes both actual task acceptances, another restart and native product
`completed` readback. All are under `/home/vince/Projects/q14-native-authoring/`.
`journal-after-graph-completed.json` preserves byte-identical original three
write payloads/outcomes, write revision 7 and deadline 1794175602; fresh read
verification is revision 8. The profile has exactly nine original-source minutes,
including the cancelled review, and no later model calls. Legacy unknown-send
refusal reuses `/home/vince/tmp/fgraph12.vYXmZU/result.log`; its unchanged refusal
owner was inspected. The attempted extra declared fixture stopped before provider
startup and established no new evidence. Negative source/conditional cases below
remain scoped declared-provider/real-transaction checks. Go/native builds,
TypeScript and dependency boundaries pass. All owned checks are joined, temporary
units removed and local grants withdrawn; both stashes and Fountain are preserved.
Detailed [completion evidence](../untangle-codebase.md#q14-completion-authoring-and-accepted-graph-recovery-2026-11-08).
Next: Q15's complete delivery journey. Installed qualification, unsupported
conditional replacements, Q24's appliance and broad security gates remain open.

**Historical authoring checkpoint, INCOMPLETE:** The owner
explicitly approved append-only refinement comments during Q30. Implementation
and verification are in progress; the prior contract blocker is resolved.
Existing conditional-edit refusal remains in place for historical commands.
Verified checkpoints: append-only refinement
`c04575c4dc245da8758c27aa806a8f21ed31d2bb`; funded recovery, native worker tools
and captured-source admission `b5c15c9ffa867ebbf7ec21bc445f1a2ef5542a6c`.
The actual connected authoring check at `/home/vince/Projects/q14-native-authoring/`
passed through real Feed judgment, issue #14, prepared/funded Issue Maker run
`b9fcc2ad2681f2021f203fdc98fb77e9`, additional slot #15 and append-only refinements.
Its original terminal receipt was reconciled after restart without model replay.
`accounted-retained.log` verifies the captured deadline and exact source charges:
one routing minute, one context-choice minute and two admitted-worker minutes,
all on source `cb2905e2aafc06470dc1df1a41ef5c64`. Full native command receipts are
in `journal-after-authoring.json`; detailed references are in the decision log.

The existing declared-provider check `q14-append-refinement3/result.log` proves
exact-step replay/restart and unchanged human title/body. Existing real PostgreSQL
checks passed at `q14-store-continuation-check.log` and
`q14-source-consent-check3.log`: unchanged one-funding refusals, fresh explicit
continuation, expired/withdrawn/changed/unknown-source refusal and source edit
exclusion while admission holds its row locks. Issuer/provider facts in the
negative transaction cases are declared; these are not connected graph proof.
The original `/home/vince/Projects/q14-authoring/` partial attempts, failures,
charges and issue #13 remain intact; completed inference `01696bf61c0c3aaf7afbdab10ca5a34b`
was retained without replay after its missing native-tool binding was diagnosed.
All owned checks are joined, local grants withdrawn and fixture services removed.
No owned uncommitted implementation remained at that checkpoint. Its remaining
funded/accepted graph and known-prefix recovery gates are qualified in the
completion above; the original authoring evidence and failed attempts stay kept.

**Historical blocker and evidence:** D1–D8/Q01–Q13 remain
verified within their recorded ordinary scopes. Safety change
`a977bba566b97cc4137596d5b2715458ae6a68dc` refuses native edits requiring an
unchanged base and holds Issue Maker before paid refinement. GitHub's documented
`UpdateIssueInput` has no revision/body precondition, and unsafe REST methods do
not support conditional requests unless explicitly documented. A preflight read
cannot guarantee preservation of edits arriving before the mutation. This blocks
the required conditional-refinement journey; no downstream work was started.

Historical initial snapshot: the actual connected partial check `/home/vince/Projects/q14-authoring/` retains
post `f2a674ef1e426788c5fd5de093e854df`, real judgment
`0ae6f5a335cfc7f8c7c3293ee245d689` (one original-source minute), and issue-create
`99dbf0effc37227a91bbc2d6392042b4` for fixture issue #13. Both native role
preparations completed at source `987c937481ec321607de68872bad7e5759d992fb`.
Planning stopped at explicit intent funding; no authoring assignment, additional
slot, graph or completed refinement is claimed. Original journals and the
uncommitted connected-check patch are retained outside the repository.

Existing checks passed in `/home/vince/Projects/q14-edit-refusal2/result.log` and
`/home/vince/Projects/q14-refinement-refusal3/result.log`: native no-send refusal,
Go pre-spend hold, exact-step replay/restart, human-content preservation and local
withdrawal. Provider/routing inputs there are declared; they do not close the
connected journey. Production Go/driver, locked Cargo/native builds and engine
boundaries passed. All owned checks/processes were joined, temporary fixture units
removed, local connected grant withdrawn and both stashes preserved. Detailed
[evidence and limitations](../untangle-codebase.md#q14-blocker-conditional-github-refinement-2026-11-08).

**Exact next action:** Q15; inspect existing delivery operations and original
receipts before new effects. Reuse Q14's completed model and graph facts. Never
renew expired old write authority or replay an unknown send. Q24's appliance
deferral and all broad security gates remain open.

```text
Execute through Q14 — Feed authoring, conditional refinement and graph delivery. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q14 despite the document's historical paused snapshot; it does not authorize work beyond Q14 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q13 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q14. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q14:
Finish the connected request -> judgment -> captured-account issue creation -> conditional refinement and native graph journey. Prove additional created slots, concurrent human edits, source revision/expiry, original command/step identity, conditional refusal and unknown-send recovery. For graph generation preserve completed issue/dependency writes, resume only known remaining steps and keep execution held until the whole intended graph is verified; do not restore the superseded all-or-nothing requirement. Include funded/prepared planning and retained restart. Preserve human content and unknown historical origin/result records; model/authoring declarations are not connected proof.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q14, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q14, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q14; do not start Q15.
```

<a id="q15"></a>

### Q15 — Complete connected GitHub delivery and correction

**Current ledger reconciliation (2026-11-13): required real delivery slices
VERIFIED; broader installed/security scope INCOMPLETE.** PR56 supplies genuine
correction/re-inspection and allowed merge; issue57's subsequent real
Architect/Builder proves resulting-commit preparation; PR62 supplies paid
delivery acceptance through causal merge/closure/accounting. These are separate
retained journeys, not a fresh simulated or candidate120 end-to-end run.
See the [current role/path ledger](../untangle-codebase.md#scoped-githubmuse-completion-ledger-2026-11-13).
Missing Strategist/Test Pilot live coverage and installed/security composition
are explicit; the dated paid-acceptance absence below is superseded by PR62.

**PR62 scoped completion (2026-11-13): VERIFIED.** The retained fork journey's
real review/correction, CI and paid judgment join to one merged result, original
issue57 closure, installed Delivered status and unchanged245-minute accounting.
See [completed item2](#githubmuse-consolidated-todo-2026-11-12) and the
[exact completion ledger](../untangle-codebase.md#pr62-retained-completion-reconciliation-2026-11-13).
This closes that candidate's journey; broader Q15/installed gates remain open.

**Current GitHub verification (2026-11-11): INCOMPLETE.** The retained PR56
candidate now has a genuine completed Inspector → Fixer → re-inspection cycle
and causal APPROVED COMMENT receipt. Fresh explicit generation3 merged PR56 to
88d626aeafeb94a22b5c1d6cf8a72399c42dd42c with native completion/original-issue
closure; generations1/2 remain archived and unsent. Temporary fixture permission
is restored. Exact receipts/current installed state and next action are recorded
once in the active recovery ledger. Actual issue57 Architect/Builder subsequently
succeeded at merged88d626a and published PR58 with passing real CI, qualifying
resulting-commit preparation. Fixes418450f/cc7871c release the completed private
Builder before new-role admission; finite real-PG handoff checks pass. The original
Inspector then succeeded, and COMMENT5864159837 carries its explicit clear.
8838cbc's existing-PG check and actual installed31 prove finite merge-only
recovery after Quit's pristine withdrawal, preserving the closed inference
allowance. Command8a4872b0815a426b8622f32a74472612 merged PR58 to609f18f at19:38:22Z,
confirmed issue57 closure and normal Delivered UI.37 roles/210minutes; fixture
permission restored push. No planning/Builder/reviewer replay. Paid pre-merge delivery
acceptance and remaining installed/race gates are still required. The
source-only override below is historical.

**Implementation-only owner override (2026-11-10), UNVERIFIED.** The owner now
requests source reading/editing only, starting at Q15, with all execution and
qualification deferred. No tests, builds, formatters, apps, provider requests or
inference were run for this pass. Earlier connected evidence below stays scoped;
Q15 is not marked complete. Source edits extend the existing explicit review
continuation to ordinary publications with distinct publication/root identities,
preserve the exact original execution and branch/PR receipts, retain current-source
admission and finite bounds, and align the shared UI decoder. Pending expired
review preparation is fenced without expiring an already-ready checkout.

The existing command/publication journal now also admits `retry-unsent-review`:
the API and shared retained-request UI capture an exact published head/base,
reviewer run, definitive no-send predecessor and current policy. The coordinator
requires the exact native no-send outcome before recording a distinct five-minute
submission; the original typed report, operation and deadline remain unchanged.
Command and new operation are recorded atomically through the existing publication
transaction, current grant/setup/acceptance gates and settled custody. The normal
native reconciliation owner performs any later send. API replay recovers the
same registration without extending it; missing/uncertain evidence refuses.
It adds no model allowance, review round or source charge. Initial review sends
also use the native five-minute ceiling. No effect was attempted in this pass.

Owned source edits are in the existing `pkg/factory/{retained_publication,
review_native,publication,grants,types}.go`, `control/{publication_retained,
publication_children,review_cycle}.go`, `service/{interventions,work_controls,
work_capabilities_view}.go`, `pkg/store/{factory_retained_publication,
factory_publications}.go` and shared `frontend/factory/{api/work-response,
work/retained-publication}.ts`. Prior unverified fixture edits in
`pkg/store/factory_publications_test.go` are preserved and were not run or changed
in this pass. Changes are uncommitted and unverified. No new process was started;
previous installed/host owners and uncertain outcomes remain as recorded in Q27,
without a new process inspection. Next: continue source implementation only under
the owner's override; runtime/connected qualification requires a later testing
phase, including correction, paid delivery acceptance, human/race gates and
retained review-retry adoption. Preserve all original Q15 receipts and charges.

The owner has authorized separate finite review/correction continuation for retained
publication `15151515151515151515151515151505` on original source
`4c823041ad0ba064c4f974399b0e3a2a`. The new explicit
`fund-retained-candidate` UI/API command preserves original publication authority,
receipts, plan, runs and fifteen charged minutes. Its captured offer is bounded
to 15 minutes per run, two reviews and one correction (or lower current policy
limits), pins the source grant/generation and never refills an existing allowance.
Original candidate/plan provenance is read without pretending the non-executing
publication owner ran a model. Runtime capacity counts issue sessions separately
from retained accounting roots; actual overlapping run/preparation guards remain.
Local scope passes `q15-retained-publication/{funding-store4,funding-ui-check2,
funding-types2,funding-engine-check2,funding-native-build1,funding-boundaries2}.log`:
actual PostgreSQL funding/replay/source refusal, original charge preservation,
funded reviewer packet and existing review/correction/dispatch/native guards;
production shared DOM lost-reply/remount; source/native builds and boundaries.
These do not qualify the connected paid journey. The first connected attempt
(`funding-connected1.log`) passed original-state recovery and source preparation,
then stopped before sending command `…1506` or inference: an original candidate
preparation still needed retirement, and native Muse sources correctly have no
broker grant/generation. `inspect-funding1.log` confirms both facts and no command.
The continuation now captures the existing native profile/authentication binding
and retires exact original candidate custody through the product coordinator
before the new allowance can admit work. Broker and native authority remain
distinct. `funding-store5.log` and `funding-ui-check3.log` pass the affected
PostgreSQL/DOM checks, including native source shape. Next executable action: recover
the exact original Q15 state through the normal native owner, then admit command
`15151515151515151515151515151506` once using its saved funding capture and
continue actual review/correction/CI/merge. Command `…1506` has now committed
in `funding-connected2.log`, with exact saved request
`q15-connected/retained-funding-request.json` and instance receipt
`retained-funding-result-2d51bfd197fc74ba79503af7214c40ea.json`. Preserve and replay
that identity only. The native owner confirmed original candidate-preparation
retirement. Its normal closed-allowance transition changed active/revision/clock
fields; no original publication/run/usage changed and the original source charge
remains fifteen minutes. The check incorrectly required the entire old allowance
to remain byte-identical and stopped the new watch. `inspect-funding2.log` proves
no new execution run and one admitted new reviewer preparation/charged review
round. The pending record is the original fenced branch command
`199f236017f48264f54fb9eb760e9af3`, not a new judgment. All native/PG/keyring/bus processes joined.
`funding-recovery1.log` now verifies the exact normal retirement checkpoint
against the original snapshot and native stop metadata, with zero pending native
judgments, four original runs and the same fifteen-minute charge. It starts no
coordinator, model or effect. Actual next action: resume the same command and
reviewer preparation under the remaining finite allowance; preserve the original
branch command and both before/retirement snapshots.
The owner's time decision is per-run minutes with bounded review/correction
counts. Fresh issue-operation admission now follows dispatch's per-run limit;
existing operation/preparation deadlines and typed issue-zero aggregate grants
remain unchanged. `per-run-store1.log` passes publication deadline/receipt
recovery, merge closure, funding and dispatch/lineage checks; its invalid typed
intent fixture is corrected and passes `per-run-focused2.log`. Production
UI/build/typecheck pass `per-run-{ui-check3,ui-build2,types1}.log` with explicit
minutes-per-run text. The legacy empty stop marker is preserved; command `…1506`
has its own stop marker. No new model call occurred during this change.

Latest recovery supersedes the earlier next action: `6d1479b` commits per-run
admission. `funding-connected4.log` / `inspect-live4.log` found root `…1505`
already closed/inactive at 1794221939 and its reviewer preparation retired;
the one prelaunch charged review remains. No new run/inference occurred; the
watch stopped through its scoped marker and all owners joined. Do not reopen
that allowance or renew command `…1506`. Fresh recovery now uses an explicit
distinct **review-only** owner, preserving prior complete PR/branch receipts,
closed allowance and spent round. It has no branch/PR send authority and checks
current source/policy and the exact authenticated PR before funding. Subsequent
child writes use their own allowance rather than the old publication deadline.
`fresh-owner-{store4,affected1,registration1,ui-check1}.log` pass real PG/production
DOM checks; builds/types/boundaries pass. `q28-migrate/retained99/check.log` proves
98→99/current reopen, all 75 public tables unchanged, exact prior-writer refusal
and unchanged original database files. `fresh-owner-connected-offer1.log` proves
the real UI/API offer: same native Muse source, 15 minutes per run, two fresh
reviews and one correction; no funding command/coordinator/model/repository write.
The owner approved that fresh review-only continuation. Command `…1507`'s saved
request then failed before funding: target-read validation required a fabricated
verdict on a self-authored PR. `definitive-no-fund7.log` proves no command, owner
or allowance was admitted, with four original runs and fifteen charged minutes.
The failed request/response remain exact. Target observation now validates only
identity/head/base; full submission keeps COMMENT/verdict and self-vote refusal.
`target-read-connected1.log` proves the actual authenticated read, target-only
submission/self-approval refusal and current UI/API offer, without funding/model.
**Next:** the same approved finite continuation uses fresh command `…1508` and
`delivery-fund-retained-fresh-replacement`, capturing its current policy once in
`q15-connected/retained-fresh-review-request-08.json`; the original `…1507`
capture cannot be edited after reconnect changes its policy revision. The
replacement first requires definitive no-admission proof for `…1507`. No paid
inference has been repeated. All check owners joined; no code edits remain after
this checkpoint. Independent queued work remains authorized; Q24 lacks an appliance.

**Current recovery (supersedes the preceding next action):** command
`15151515151515151515151515151508` admitted the approved finite continuation.
Reviewer `60bb3689d3464ee3e9b88a9a11a2049c` and context judgment
`c412cb61fb5454147ac7e739c6523faa` each cost one minute; source total is
seventeen minutes, including the preserved original fifteen. The reviewer
finished `needs-human / harness_no_report`: required current context looked
under the new publication owner instead of the original Builder owner. Its
incomplete result is retained; it is no approval and authorized no provider
review, correction or merge. `review-context-retained1.log` now proves the exact
retired capability reads the original trusted two-task implementation, cycle,
head and coverage digest at its original bounded historical time. Required
current context is checked before paid worker launch. The unused-budget command
carries prior spent review/head/correction/accounting fields into a distinct
owner; it adds no rounds, minutes per run or correction allowance. Real PG
`unused-review-store2.log`, production DOM `unused-review-ui-check1.log` and
types `unused-review-types2.log` pass; source/native builds pass. The first actual
offer refused while the closed reviewer root remained active with unrecorded
workspace retirement; recovery now retires that exact settled preparation and
closes its accounting checkpoint through existing owners. No new inference has
run. `unused-review-connected-offer2.log` passes exact native preparation
retirement, closed-allowance deactivation and the actual authenticated UI/API
unused-budget offer; all owners joined. Next executable action: commit this
slice, then use the already authorized second review through fresh command
`15151515151515151515151515151509` and its immutable capture
`q15-connected/retained-unused-review-request-09.json`. Old authority, model
results and uncertain branch command remain untouched. Owned edits: context
projection/launch guard, retained funding Go/PG/Lit paths and existing native
check. No code or new effects belong to unrelated work.

Latest Q15 recovery: `63b9b1dea6f7466d38aaca05a81c4d1d763ba954`
commits the context/unused-budget slice. Command `…1509` admitted and retained
the spent first review plus second charged round `55ac866ca94f9857bbb0e27f967f46ba`.
No second reviewer run/model occurred; five total runs and seventeen source
minutes remain. `unused-review-connected{1,2,3}.log` retains the actual sequence:
transient tool verification held dispatch; after verification recovered, restart
rebuilt a candidate preparation with a different native instance/admission and
fenced it. Preparation `f42edde398a9388449094f1e1` is now stopped with confirmed
retirement. `unused-review-inspect4.log` proves closed/inactive owner09, both spent
rounds, no new run and unchanged usage. All native/PG/keyring/bus owners joined;
original uncertain branch remains untouched. Candidate recovery now reuses the
original native address, admission and deadline and rechecks that original
authority; changed/expired/retired authority holds without renewal. The owner
explicitly authorized a fresh bounded continuation after this failure: up to two
reviews and one correction at15 minutes/run on the same Muse source. Fresh
funding can adopt a fenced retained owner only with complete branch/PR receipts,
closed settled custody, no typed findings/pending child sends or attempted merge;
the old owner/counts remain exact. Existing real PG `fresh-fenced-store2.log`
and source/native builds qualify this change; connected launch is still pending.
Its first store-check fixture moved an old checkpoint backward; that fixture
clock is corrected without weakening product monotonicity. Next executable
action: commit the coherent recovery change, then admit fresh command
`15151515151515151515151515151510` once with immutable capture
`q15-connected/retained-final-review-request-10.json` through
`q15-retained-publication/fund-final.sh`. Verify current Muse before spending;
preserve all older commands, deadlines, model results and counts.

**Active recovery — INCOMPLETE (2026-11-09):** continuation
`15151515151515151515151515151510` completed reviewer run
`0e330a1183d43779a8847b6a03790f92` / assignment
`6196c3fd60ea46b3714453d7f4715f9b`, reconciled and retired. Its exact
clear coverage is `b9bd804e14baf6c6fdd941b1a33dd18d695e7602b8182b94ca1d6e86c253c07e`;
GitHub COMMENT review5825933008 has a committed causal native receipt. Context
judgment `168d7fb7b0ce145bc459d34fd33831c0` and reviewer each cost one
minute: source total19, six execution runs. No review/model was replayed.

The delivery joins now resolve the original Builder/plan owner. A distinct
`prepare-unsent-merge` command preserves the exact old row in the existing
command outcome and captures current authority only before any operation,
authorization, history, attempt or effect. Native command-journal presence
refuses replacement. Command13 and its exact API replay passed; commands14–16
preserve each prior unsent preparation across fixture connection/policy changes.
Failed request11 was unadmitted; request12 timed out before changing the old row;
both original requests remain. The shared UI saves exact requests before send
and recovers identical captures after lost replies/remount, including newer offers.
Existing PG `merge-preparation-store3.log`, production DOM
`merge-preparation-ui-check2.log`, types3 and native/Go builds pass under
`q15-retained-publication/`. No whole installed or Q15 completion claim.

CI assessment now retains active candidates that already have a merge row;
current real check evidence passed policy33 and then34. Independent CI reads
run concurrently inside unchanged paired snapshots/native deadlines; Go allows
one second to receive native timeout refusals. The fixture's exhausted GitHub
rate budget reset at14:23:42 CET; no inference was repeated. A clean acceptance
is reused only when every semantic field is identical: its original policy31
capture stays immutable, while the fresh merge separately captures current
policy34 and requires current checks/permissions.

**Current recovery — Q15 remains INCOMPLETE.** Verified source commit
`52d3f27b7f86f4294c8dc8cdc29de9efdf3317ea` preserves retained delivery joins
and explicit preparation. Its first real merge, command16 / operation
`soda-15151515151515151515151515151510-merge-1`, was definitively
not_committed/complete: native outcome
`native-write-outcomes/eb73e4e6fb8b74b42dfc9882505a06c2.outcome.json` proves
not_sent/invalid_native_write, null receipt, capture SHA
`11311455f99a128b94c2328cde0251d23f91a0bc579055371b0c28cab2bb02fa`.
Ten minutes exceeded native admission's five-minute cap. Future send captures
use five minutes and cannot outlive the bound authorization; the old refusal,
old deadlines and original uncertain branch31dbde02be4170d92a37ac3da6154014 stay.

The finite merge-only grant now preserves definitive no-effect predecessors in
bounded history and unused preparations as exact prior-row command outcomes.
Closed inference stays closed; only CI enumeration admits this continuation.
Normal coordinator cleanup retired reviewer checkout ff7c5e9e987dac68fb2e43eee
only after its actual model run settled. PG `merge-only-store-cleanup3.log`,
production DOM `merge-only-ui-check2.log`, types/native/Go builds pass.
Disposable retained migration `q28-migrate/retained100/{check,unknown-check}.log`
proves99→100/current reopen, exact prior99 refusal and unknown101 refusal with
all75 public-table hashes and original files unchanged.

`merge-only-connected7.log` proves byte-identical recovery of command17's
original receipt, then distinct explicit command18 under current policy39 with
immutable NotAfter1794234920. Native command
`1bf3339aa6bf111d8bffdb72b45af50b` / operation
`soda-15151515151515151515151515151510-merge-generation-2` committed once.
Its causal native outcome records reviewed candidate
`84b5417756ceb4fa7b4ea574a56b4dc9a50ea26c`, original base
`4522d2f4e33424b4965b71deda0b8953b6a70498`, resulting merge commit
`fa77bb3d544c7ea6d4ba36d1bd873b69fcdda135`, actor16469623, PR19,
GitHub request E4FC:3D9802:20A08E3:2FAB4D1:6AF1D951 and applied state.
`merge-only-after7.log` verifies product stage merged/merge_completed,
committed/complete generation2, preserved failed generation1, original issue
closing occurrence4 and closed/inactive allowance10 unchanged at revision4,
ActiveSeconds5593. Source remains19 minutes/six runs; no model/review/publication
replay. Native/backend/PostgreSQL/keyring/bus owners joined and local grant removed.
Original uncertain branch remains fenced with its original deadline/outcome.

**Next executable action:** qualify resulting-commit/next-Builder preparation
using this exact merge receipt, then finish remaining Q15 paid delivery-material,
actual correction and human/race gates. Full Q15 remains incomplete. Continue
independent Q20 actual-host/SDK/shared UI and package/installed/update work on
its own prerequisites. Q24 has no replacement appliance; it blocks only actual
appliance/shared Project and consumers that require that installation. No owned
native/VM process remains at this checkpoint; current finite-grant/schema100/
closed-preparation source changes are verified for commit.

**INCOMPLETE; explicit fresh publication and continuation funding verified; connected review remains.**
Factory `e68c4e65b81d5780cc938262cffedc9e3bb22685` implements the owner-approved
reachable “Publish retained candidate” command. Command/publication
`15151515151515151515151515151505` created
[PR #19](https://github.com/LevitateOS/factory-team-public-check-20261106/pull/19)
on its own branch, reusing the exact completed candidate and original Builder run.
Native branch/PR receipts are committed and complete. Real reopen/API replay and
shared issue detail pass in `q15-retained-publication/recovery2.log`; production
UI retained-command/lost-reply checks pass in `ui-check4.log` (DOM fixture only).
The original uncertain publication remains fenced with its original intent,
deadline and receipts. All four execution runs, source-wide fifteen minutes
(six execution plus nine judgment minutes) and closed allowance are unchanged.
The allowance still retains its unresolved accounting checkpoint; it was not
renewed. Before the idempotence fix, lookups changed only the old fence's
timestamps/revision; those before/after records are preserved, not rewritten.
Fixed recovery now preserves the current original journal byte-for-byte.
GitHub reports successful real workflow run `42560897307` for this exact candidate;
this is not yet a recorded native check assessment or the full delivery journey.
No new inference, independent Factory review, correction or merge ran. The
separate finite review/correction funding decision remains pending. Q24's missing
appliance does not block this or independent Fountain/package/migration work.

Q14 is complete. Verified corrections are in `2c06d399dd6efec2687120c0561dc84469532541`.
Owner-authorized replacement Retry `15151515151515151515151515151504`
completed Architect `efc2a62327f2c18f7390fc1ff58a0e20` and Builder
`fec34d4ab861894c29c38cd7edaf4db4` / `bf339c1b9a0023a95bf95ad815ca5458`
through current native admission/retained-plan advancement. All four original
and replacement runs are sealed, reconciled and retired. The completed candidate
is `84b5417756ceb4fa7b4ea574a56b4dc9a50ea26c`; actual task and integration
checks passed. Exactly 15 minutes remain charged to source
`4c823041ad0ba064c4f974399b0e3a2a`, including the original seven minutes.

Publication `31dbde02be4170d92a37ac3da6154014` is fenced at
`soda-31dbde02be4170d92a37ac3da6154014-publish-1`. Native command
`199f236017f48264f54fb9eb760e9af3` is reserved without a causal send receipt;
its original ten-minute deadline is 1794183711. Exact branch readback was empty,
which does not prove no-send or authorize retry. At that historical fence no PR,
independent review, CI or merge had occurred. Preserve this capture and uncertain outcome. Future
captures now use the native writer's five-minute limit without extending original
workflow authority; the old capture is unchanged. Native causal outcomes are
retained before returning to Go, with exact-command read-only adoption through
the existing typed product journal. Real one-send/lost-callback/restart evidence
is in `/home/vince/Projects/q15-write-recovery2/check.log`: branch
`q15-causal-a0042305dfc7fae44a110c1440b0647c`, original command
`a0042305dfc7fae44a110c1440b0647c`, commit
`4522d2f4e33424b4965b71deda0b8953b6a70498`. Initial HTTP 503 becomes
committed through the original native receipt after restart; replay preserves
intent/outcome bytes. `q15-nosend-recovery/check.log` and
`no-send-recovery.json` prove expired native command
`1933dbfcbb7ee9f8c23611bd03516fc5` retains causal `not_sent`, original
expiry, duplicate refusal and unknown lookup absence across restart. No model,
PR, merge or original uncertain send was repeated. Checks/runtime/PG/proxy/keyring
and bus joined; fixture local credentials withdrawn. The first proxy attempt
was refused for nonprivate socket permissions before any command reservation
(`q15-write-recovery/original-command-recovery.jsonl` is empty); it is retained.
The owner explicitly authorizes a new “Publish retained candidate” command on a
fresh branch/identity, preserving the old uncertain publication and reusing
completed inference. That publication action is now verified above; the full
review/correction/CI/merge journey remains incomplete. The old uncertain send
holds only its original operation. Actual delivery/installed dependencies remain
with their consumers; intake/adoption implementation and independent Fountain,
packaging, migration and shared presentation work can proceed.

Evidence: `/home/vince/Projects/q15-connected/journal-after-publication-fence.json`,
`replacement1.log`, `retry-pg2.log`, `retry-retirement.log`,
`capacity-recovery{,2}.log` and original `advance-retained.log`. The latter
reported failure after committing a real Builder packet; the log is preserved,
and its check now inspects the exact admitted packet before another pass.
The check (session 48651) joined; its local GitHub grant is withdrawn and database
stopped. Temporary CI variable was removed again and original absence confirmed
HTTP 404 in `ci-variable-restored2.*`. Q25's actual execution-service installation
remains intentionally enabled. Do not replay models, this send or prior commands.
The fresh publication is authorized; its old closed attempt is not renewed.
A concrete owner question is pending about a separate finite allowance on the
same source for subsequent independent review/correction versus publish-only
with inference held. This decision affects that new allowance, not independent
Fountain, package, migration or UI work.

Verified production corrections: `9137c916d79412de60bfa360bc9e864ddb49f076`
retains/polls one native coordinator startup and exposes existing dispatch waits;
`84b04c439229f79e9a503ecdc30cc0f43016aa47` preserves exact per-issue priority
revision checks when no global observer exists. Production Go and locked Cargo
builds pass. Planner prompt v8 now distinguishes immediate task checks from
integration checks; its new model journey remains unqualified.

Actual connected profile `58dbb6051262e8a338cb861e359a0ac5`, issue #18,
create command `15151515151515151515151515151502`, acceptance
`d151515151515151515151515`, source `4c823041ad0ba064c4f974399b0e3a2a`.
`/home/vince/Projects/q15-connected/resume5.log` proves real coordinator
investigation `a2ee5daec512df78287ededdbcf0daeb` /
`d49c27ebece977b817a7d34b43d61c78` succeeded. It advanced to Builder child
`b80eecd44521ddaf9fd40b063ed192f6` / `abd8dd765833bd1b79caf59d42fa6098`.
That Builder was cancelled after task `implement-note` failed its check;
`add-example-doc` was cancelled as its dependent. The model's task check required
that later task's documentation. Original plan, task output digest and cancelled
result are preserved in `journal-after-builder-cancellation.json`. Both runs are
reconciled, retired and sealed; all commands finished; six original usage rows
retain exactly seven minutes on the selected source. No candidate publication,
independent review, CI or merge was reached. Actual paid context/worker judgments
are not delivery-material judgment completion.

Original README/Q11 remote files, profiles and both stashes remain intact. Older
fixture #13–#16 acceptances were explicitly withdrawn only in this Q15 profile
before dispatch (`withdrawal-{13,14,15,16}.json`). Remote CI workflow commits
`df452dd82157e0c9689786d9247712f17abe92bd`,
`918165b27124bcaccfec8f2a94f62a5b48e3d262` and
`4522d2f4e33424b4965b71deda0b8953b6a70498` are additive fixture inputs.
The first temporary CI gate was removed and original absence verified HTTP 404
in `ci-variable-restored.*`. `Q15_EXPECT_PASS=false` was removed after the replacement settled; original
absence is confirmed in `ci-variable-restored2.*`. Checks are joined and their
local grants withdrawn. Actual Q25 installed services replace the removed
temporary fixture units.

**Exact next action:** retain/adopt command `15151515151515151515151515151505`
and PR #19; never publish again to compensate for `connected4.log`'s post-commit
check failure. Its original receipts and successful `recovery2.log` settle that
attempt. Store-version refusal is verified in `3f5eb86` on a disposable real
profile copy; use the current backend when resuming, preserving all old captures.
The owner has now authorized finite review/correction continuation on the
same selected source, preserving the original charge and without replaying the
Architect or initial Builder. Implement and admit that separate explicit command;
the publication-only command still supplies no inference authority. Preserve all four settled runs, fifteen-minute source charge and both
Retry identities. Do not use zero-execution `delivery-resume`, recreate #18,
renew retired preparation or change the original model plan. Finish paid delivery
judgment, publication/review/correction, real checks/merge, human/pending/inline
blockers, changed target/head/base, next-Builder preparation and send recovery.
Independent Q18–Q29 work remains outstanding and can proceed on its actual inputs.

**Historical hold:** The Q15 prerequisite check re-read
`a977bba`/`99a03cb`, the current refusal code and original Q14 receipts. The safe
refinement contract is still unresolved. No owned Q14 process remains active;
no inference, provider write or successful check was repeated. Resolve Q14's
recorded blocker before starting Q15.

```text
Execute through Q15 — Complete connected GitHub delivery and correction. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q15 despite the document's historical paused snapshot; it does not authorize work beyond Q15 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q14 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q15. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q15:
Prove the actual connected accepted-plan/Builder/candidate-publication/independent-review/correction/real-CI/allowed-merge journey through the existing coordinator phase ordering. No fixture-supplied phase advancement, verdict, synthetic CI or fabricated terminal result may stand in for the complete journey. Include real paid delivery-material judgment -> funded receipt/acceptance -> resolution/merge, human blockers, pending reviews/inline findings, changed repository/PR target/head/base and merged-result preparation for the next Builder. Finish interrupted/expired publication/review/merge send adoption and definitive no-send retry/fresh authorization without renewing old authority or replaying a model. Capture exact receipts, original-source charges and retained restart/reconciliation.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q15, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q15, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q15; do not start Q16.
```

<a id="q16"></a>

### Q16 — GitHub automatic own-issue intake

**Ordinary automatic-intake scope VERIFIED (2026-11-13).** The original
issue57 creation/initial acceptance joins to real planning, Builder, publication,
independent review, CI, merge and original-issue closure. Current installed
restart preserves all original product journals and adds no inference/charge.
Policy withdrawal/re-enrollment at the connected discovery persistence boundary,
positive creator/policy I/O races, recursion, deduplication and pre-spend refusal
are covered by the existing owners/checks. Physical wake, paginated intake,
native account withdrawal and real source cancellation reuse retained evidence;
they were not replayed. See the [completion ledger](../untangle-codebase.md#automatic-github-issue-intake-completion-2026-11-13)
for exact artifacts and limits. Broader Q26 provider-revocation/worker-I/O and
security gates remain open; following checkpoints are historical.

The existing initial-intake PostgreSQL harness now also revokes current creator
permission during the evidence read. The final authority check refuses admission
without retaining a decision/head, and a fresh authorized read recovers that same
issue (`request55-intake-creator-io-pg.log`, clean shutdown). Provider permission
is declared; this supplements the retained policy-I/O race and connected Q12
source-withdrawal evidence, without replaying either connected journey.

**Current installed evidence (2026-11-11), INCOMPLETE.** Original issue57 creation
7422f81917ae4f2893a0490d4e2e3331 and initial acceptance d8a29fb7a80198bb86a422c1b
survive Quit/upgrade/reconnect. Sourcea5bf3a6's stage23 isolates complete repository
priority rounds, preserving unavailable foreign work and the original global
journal, and prepares the next coder on actual merged result88d626a without
manually approving that tip. No new model call yet: the external-completion
material projection holds reassessment_pending. See the active recovery ledger
for exact receipts/current installation and next correction; full journey remains open.

Additional source-only correction (2026-11-10): readiness enqueue now checks the
existing completed-delivery receipt under the same budget lock used by work
completion. This closes the check/enqueue race after a completed delivery and
preserves conflicting root refusal. The existing bounded receipt-retention
window remains unchanged. No check or effect was run for this edit.

**Implementation-only continuation (2026-11-10), UNVERIFIED.** Q16 was resumed
before Q17 under the owner's no-execution instruction. Source edits bind each
polled page and fresh initial acceptance to the policy revision captured before
provider I/O. The existing Store transaction locks/rechecks that policy and the
dispatch gate before publishing observations, moving the cursor or admitting
the acceptance; pause/replacement/withdrawal refuses the old admission. Current
creator permission loss and policy withdrawal remain retryable so queued
original work is not permanently consumed during an I/O race. Native discovery
also respects paused policy, and an empty configured-repository set returns idle.
Original/unedited evidence, canonical creator mapping, causal Factory-origin
holds, same-account human eligibility, page bounds, durable cursor/restart,
deduplication and pre-spend dispatch gates continue through their existing owners.

Owned edits: `pkg/factory/control/{creation_recovery,acceptance_initial}.go`,
`pkg/factory/runtime/native_creation_discovery.go` and
`pkg/store/{readiness_creations,issue_acceptances}.go`. No test, build, formatter,
app, provider request, inference, process inspection or new effect ran for this
pass. Changes remain uncommitted/unverified; prior Q15 edits and all retained
state/stashes are preserved. Full Q16 completion still requires its affected
connected withdrawal/wake journey and the outstanding Q15 qualification. Q17
source work remains outstanding and has no edits yet at this checkpoint.

**INCOMPLETE — installed intake (2026-11-10):** current49 from clean
`6301fde7baea4b528a63244cf1ea747ee260f845` (inventory
83c353eed9729f7b5242ae6d7c01be3b85be291794baf972926afac9427cb019,
archive41c580adc7115f44b4dd148c9c5313ead322b31919b2b4ad9b949aeabc3fe6c6)
proves the new one-minute idle cadence on the actual authenticated poller
(`q28-format102/current49-idle-cadence.log`). Policy was disabled at revision4
before creating 51 locked fixtures. Re-enrollment at revision5 immediately
resumes the original durable cursor; real paginated reads advance1→18→34→53.
No acceptance/model dispatch occurs for those locked issues:19 runs,69 judgments
and123 charged minutes remain unchanged. All51 creates, locks and state-only
closures have causal replies in
`/home/vince/Projects/q25-package/intake49-fixture/operations.jsonl`; no open
fixture remains and its text is preserved. Actual native read-only diagnostic
`q28-format102/intake-native49.log` independently returns a complete first page
with no events; this diagnostic is not the installed workflow proof.

The installed New issue UI then creates original issue#54 as sodaos through
command `eb68fc37473342029f292a79819de812` (native issue6306581044). Its title/body
match the keyboard/clipboard-verified draft. Automatic polling reaches54 and
admits initial acceptance `d9d11a87668e338ad89bfda8a`, original content version0,
creator1/current write permission, native revision1010. The ordinary human issue
command is correctly absent from automatic-origin journals even though it uses
the automation account. Re-enrollment does not silently reopen the earlier
policy withdrawal. Installed Resume confirms dispatch revision4/open and
automatically launches Architect55b9d608ba352512bafaec9885018add; its typed
two-task plan succeeds. Builderdedb187e1c39140c20a48cd0066fc38a then settles
failed/harness_no_report without edits or a candidate. Its retained terminal
(`intake49-fixture/builder-terminal.log`) shows valid submission IDs repeatedly
receiving `workspace edit lacks its operation identity`. The validator also used
that error for forbidden read-field arguments. Separate the failures and explain
that edits omit limit/expected_digest; schema descriptions name the
operation-specific fields. Identity, preimage and refusal semantics stay intact.
Affected Go/catalog checks pass. The existing no-model sequential-native check
now includes both rejected fields before its later exact edit/replay; that added
native assertion is compiled, not yet executed. Next: install the correction,
use one fresh explicit Retry under standing funding permission, and finish
actual planning/Builder/publication/review/CI/merge, then remaining
withdrawal/provenance/duplicate/restart gates. Do not repeat its creation or
initial acceptance. Current51/5ff232665eb22137adfe589df25d4beba78da197 is installed
(inventory480639a522c43e16caf19e9cecef2c21e49d799673a959d2d4e83e22fd6aa0d8,
archive7584beeb0438f8953cb6ea48ff7b540941c682482c76573833dcd28034ccd5c3).
Normal current49 GUI Quit joined app/backend/PG with21 settled runs,77 finished
judgments/135 charged minutes. Reopen preserves those facts and cursor54. Fresh
installed Retry f848d0a968e6437eb7a275711a1206d9 stays pending while retained
preparations are unavailable after restart. Actual source reload and clipboard
verification preserve the saved scripts; explicit preparation produces ready
coderf139eba7d1dcae37d9682e80f/reviewerf77ac76063747a7dbe67adab8 oncc3b81e9.
That same Retry then launches with fresh private preparationf53eb1260da9d8c3a5c44d941;
no second Retry or old authority renewal. Existing allowance150/revision5 is
unchanged. Architectd1345ff8d355a3802decd828de2801de and
Builder57c159c10e13c682b5a4f7fcd97a04fc both settle succeeded. The actual Builder
corrects refused edits, commits both task checks and final native integration,
and seals54b82ef2a3f36bf767a463facaaa55e2cbbf007f. Publication
6ca7139540319f02a9b23d7d932bba3e causally commits branchb8787ed538450394f9ef1d7a22c55d8a
and PR-createa32d38bb673a3fa843b32e5d10544e6a once, yielding PR#55.
Real CI42819121752/job129839777446/q15-note-example passes on that candidate.
Review cycled1bf0bf25658e812b138d8934327d746 allocates reviewer7df478987f01a8016f224266a6cc2dd8
but has no preparation/assignment yet. Read-only `review-source51.log` confirms
current reviewer authority and both source preparations; no inference is replayed.
All23 runs and84 judgments are settled,147 minutes charged. Current52 installs
cleanb648dae0f8167ed7099237d5a5f0d6ff93056727 (inventory
4ec87da546c394c24028f9fc1e76034c77430a324fe537519dcd5958852962b0,
archive0abb80f8d43c89e65d8bcc68262dddc097ee08f56df4b8fc0d1e0e7ac97bd77d).
Actual fresh standing preparationsfc342547c321d44908ff31032 and
ff3919df194251b2c8280632d are ready. Diagnostic readback and the retained root
prove the hold: open issue allowancef848 is accounting-idle, so publication
enumeration excludes it before child admission. Align those gates with the
selected per-run contract; preserve Closed/current grants/exact bindings/counts
and all old send deadlines. Current53/04298499cc0a58d93cec91aa89b2f53c6ceb252d
installs with inventoryba4dc14c94a0602fc5e446cc4867392e03891f3017c2ae0d1b4e83942f15cde9,
archive266d99fe2e3acdddd0ba4dbe18ec2600d13d8b64d0fe46a062db4395bc9ac7df.
Normal Quit joins current52 before upgrade. Same-source allowance becomes180/
revision6 under standing permission. Actual fresh approvald3b33e09d166828ad8eec742f,
coderfb391fadd50789999d89f1455 and reviewerfadf8965ebd0969bf57433ddf preserve
cc3b81e9 and the clipboard-verified saved scripts. Original review cycle resumes
once under private preparationf3aa28439edb8073bde75b51f; independent reviewer
cb275dee75337b93eb46fc0897391190 settles succeeded/typed clear for54b82ef2/basecc3.
All24 runs/86 judgments are settled; exact source usage150 minutes. Registration
of its COMMENT still returns stale before a native send: SQL incorrectly checks
the original Builder's setup head. Use the completed reviewer's exact captured
setup/source for this new operation; never rewrite old publication authority.
Existing PostgreSQL separate-reviewer-source/fresh-approval/withdrawal and
publication/correction/lineage/journal checks pass (`intake49-fixture/review54-pg.log`).
Current54/e05efc54d2bbc22d358cb780d5c1210acf66227e installs with inventory
83ab3a59f8a07b47cc4759ab167833be74a5feac271dd48311dd65c514b7322e,
archive1ceecd2afd054164777121d0b52174f01eeca08083d931c3261a0ca90398de2d.
Normal current53 Quit joins app/backend/PG with24/86/150 preserved. After actual
account/repository reconnect, the installed owner automatically consumes the
same saved review: review-cb275dee75337b93eb46fc0897391190 causally commits
GitHub COMMENT5842988198 at13:55:33UTC, exact54b82ef2/basecc3b81e9/cycled1bf0bf2.
No new inference, setup approval or Retry. Ordinary merge17d796207dfc32c91a73f3d0125ae886
is pristine under its earlier setup. Fresh merge preparation currently only
supports explicitly retained publications; extend that same command to ordinary
published attempts. New offers capture current approved setup and refuse a
changed head before transactional admission; prior row, effects and allowance
remain unchanged. Existing ordinary/retained PostgreSQL cases, setup race,
withdrawal, command replay and no-send checks pass (`intake49-fixture/merge55-pg.log`,
`merge55-capture-pg.log`); Go/typecheck/Lit pass. Next: install current55 and use
the actual fresh merge control, then qualify current provider rules and causal
merge/issue-closure receipts. Current55/ea7ebff1b0a89ee71fdb191bcb4a615a4adf1452
is now installed (inventory2ad342df9380908cb906d4c03fadfe53192e0c3b5258f1f143b0867735964ca9,
archive093650618c47f3274c09c69af4aa3bb3ad8fdbf41c03501f29d514e592ec3db2).
Actual UI command2cb02c1842c34bcc9dd0f6ca7fc19fc9 archives pristine17d79620,
captures current approved setup and admits native merge1a0e5e6668cafa4847d5d15ce65a21b4
once. Result0954a2d9ef2f6a9343b20e178c3c224d49b5f28d is causally committed
14:10:19UTC; original issue#54 closure14:10:21 is confirmed. Reviewed candidate54b82ef2,
test-merge evaluation51eef7fa and resulting merge0954a2d9 remain distinct.
Actual UI reads Delivered; current native provider observation is complete,
eligible and method-available. Temporary fixture-only admin is restored to
original push and its timed restore is inactive. No human text changes.
Retained ledger `q25-package/current55-delivery-ledger.json`, SHA256
5709d01b2840b8dda7b62011ac60c492cb7730ccb29516939643cb78542a9313, contains
causal review/merge receipts and the prior unsent row. Happy-path automatic
entry→plan→Builder→PR→independent review→CI→merge/closure passes with retained
restart and explicit fresh merge recovery; full remaining scopes stay open.

Post-completion dfac09904f6fda2639024cea0992649a selects continue/.92 but holds
on scope change. One explicit UI Retry696ed44d68a44383ba416e26832a3b18 completes
1a916c3f0313e509da896c331b8cb5ca with the same hold. All24 runs/88 judgments
are settled; exact source usage152/180 minutes. Read-only material comparison
proves only original fenced0bc01294's revision changes1610→1678; source, model,
all operation semantics, material and receipts otherwise match. Withdrawal
reconciliation repeatedly writes identical state. Preserve its unknown outcome
and historical churn; persist only real withdrawal/outcome changes. Go compilation
passes. Actual current57/6dd064f6a05590a83b194cb94c80f5efbb21aedb installs after
joined current55 Quit (56 was built but not installed), inventory
de9cc15829fb08dcc7230d03359cf2a3d7da0f0adeb92d37ea8c5cf327279dd9,
archive042bcdd0d8c2e6675010f03b489c3427562ae2b439ec550f9a42610954a8dc4f.
The full original uncertain document stays byte-identical across real polls and
completion: SHA25616141fe2a38688aa5682935cfc22198e8fcf07c49285a9c2d240262ce419966c.
Actual UI Retry81dd99b502c747e1a2838054ce588443 runs judgment
291aa7c5838071915b9000b08d4bc1c2, continue/.92, then releases. Earlier attention
results are explicitly superseded, never replaced. All24 runs/89 judgments are
settled; exact usage153/180 minutes, same source/revision6. Ledger
`q25-package/current57-completion-ledger.json` SHA256
f30ede0e1db880cee5c5f11621d48ebd854a61254ada4377aafccc7c4cbd6ab5 retains original
commands, receipts and allowance. No current inference/send is active. The old
unknown remains fenced. Shared Fountain assets build from55; installed
parity remains open. Full correction/external/withdrawal journeys remain incomplete.
Existing real PostgreSQL allowance, publication,
review/correction and merge checks pass (`intake49-fixture/idle53-pg.log`), as does
the existing candidate-owner/read-failure check (`idle53-owner-pg.log`); affected
Go compilation passes. No fresh Retry, new publication or replay is needed. The existing
dispatch diagnostic now retains publication wait reasons without raw Detail;
affected Go checks pass. Current57 app/backend/PG remain under
`/home/factory/q28-format102`; no new provider write/model is pending beyond the
separately fenced original3ddb87ba.
no fixture cleanup or diagnostic process remains. Original unknown publication
3ddb87ba remains fenced, independently of this fresh issue.

Outstanding. Polling/provenance/cursor and withdrawal work is independent of Q15’s Retry decision. Full own-issue delivery still needs working admitted GitHub delivery phases and real paid/host evidence.

```text
Execute through Q16 — GitHub automatic own-issue intake. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q16 despite the document's historical paused snapshot; it does not authorize work beyond Q16 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q15 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q16. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q16:
Finish explicit-policy authenticated GitHub polling, cursors, wake reconciliation and eligible own-issue-to-PR/review/CI/merge automation on the admitted runtime. Prove original/unedited creation and current creator authority, no origin-based recursion, no duplicate dispatch or unauthorized spending, larger/paginated reads and account/source/permission withdrawal during I/O. Keep unresolved Factory-origin operations held; do not filter human work merely because it shares the automation account. Reuse Q15 delivery proof while demonstrating actual automatic entry and retained restart/wake behavior. Do not make Fountain a prerequisite.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q16, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q16, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q16; do not start Q17.
```

<a id="q17"></a>

### Q17 — GitHub external PR adoption

**Ordinary external-adoption scope VERIFIED (2026-11-13).** PR61's original
automatic principal and discovery command hash establish actual opt-in entry,
joined to its real Architect, Inspector, CI and merge. PR62 establishes explicit
exact-command fork consent, real correction, CI and paid merge. Current real-PG
coordinator checks cover missing consent, automatic-fork refusal, changed
head/base, withdrawn authority, restart deduplication and preserved charges.
See the [completion ledger](../untangle-codebase.md#external-github-pr-adoption-completion-2026-11-13)
for exact retained receipts, controlled-check boundaries and the reserved
malicious-fork checks. No new provider request or inference was needed. Broader
installed/security gates remain open; following dated checkpoints are history.

**PR62 fork journey (2026-11-13): VERIFIED.** Its real corrected fork candidate
merged once to `2513e1d640756e2e79d99b9398d846f7de5784db`; original issue57 is
closed, installed UI reports Delivered and accounting remains245/active0.
The [completion ledger](../untangle-codebase.md#pr62-retained-completion-reconciliation-2026-11-13)
joins the original receipts without another send or inference. Its formerly
pending discovery/refusal/restart reconciliation is now closed in item4 above.

**Current installed automatic adoption (2026-11-12): same-repository journey
VERIFIED; Q17 INCOMPLETE for the remaining fork journey.**
PR61 has real green CI at6165f7c/base609f18f and links only unchanged-text reopened
issue57. Explicit normal-UI policy10 enables same-repository adoption on the same
finite Muse source. The earlier429 hold cleared; native discovery and normal
Inspect PR61 pass. Source fa348d3471b762c13fca83d93986725def5c3f68 fixes the
external-command-owned source handoff without reopening the settled issue57 root.
Its focused existing realPG admission/recovery check and backend build pass.
Original command2e03e7af3f5cb85fa8c62350d268d460's real Architect run
720cfefabd648b2b94c9f81624b3f3e2 succeeded sealed/retired/reconciled22:29:15Z
with a real admitted plan and paid completeness opinion, no initial Builder.
9c1fa7395b2f0535c4af4551ee3cdee3c35fe21b fixes promotion's contradictory source
custody gate; the focused realPG check and backend build pass. Exact-prior
installed41 adopts that completed run after confirmed source retirement,
preserving the first origin/address/setup deadline and every original receipt.
The actual independent Inspector7ba2db944625520345fb8e145dc0cbf1 succeeds,
seals/retires/reconciles and posts causal COMMENT5866320688 at the exact head.
CI43090799720/app15368 passes. Original merge4e13a0c18374a6deed0198b7ecd091f8
remains unallocated/unsent; its22:53:55Z generation expired and cannot be renewed.
The hold is now resolved on this original automatic publication; no replacement
or manual adoption was used. Installed46 proves classic protection is concealed
from the fixture writer even with healthy quota. The owner explicitly authorizes
temporary admin on only this fixture repository. Generation5 command
4d9330175ac24abca7eee504fdfdcc79 merges once at00:40:45Z, with committed native
receipt, complete reconciliation and resulting commitdb730481aba37fb67fc596775add85d331374a34.
Original issue57 closes at00:40:46Z; the original allowance closes, no assignment
remains unsettled, and219→220 minutes includes the new post-completion opinion.
The fixture team's original write role is immediately restored and verified.
All four earlier expired/unsent generations remain unchanged. Exact original
command, role, CI, merge and restored-permission evidence is retained in
goal47-protected-merge-completed.json and the active ledger.
The owner's excessive-request
investigation found excessive idle traffic. Its causal closed-issue correction
6707791 passes the finite realPG check and actual ordinary installed39 comparison:
77 requests in60.047s versus155 in60.052s before it (about50% fewer). Residual
61 REST/16 GraphQL requests per minute remain substantial; request efficiency
is not declared complete. A later selected-Work capture on41 still records50
wire requests in31.613s with zero active/unsettled runs. Verified/pushed
96c624460e5cb73680241ea5de5b0c1543c76486 additionally skips full offer/authority
reads for an already-retained exact automatic PR/head command; changed heads
still require fresh admission. The focused existing realPG check and backend
build pass. Exact-prior installed42, same selected Work view, measures54 wire
requests in101.8885s (31.8/min), including source-setup observation. This is a
substantial reduction, not full request-efficiency closure. Both paired snapshots
and unchanged run/usage/original-merge facts are retained in the active ledger.
The local counter inspection uses no provider calls or inference. The qualification app is normally
Quit and all app/backend processes/socket are retired. Repository734 usage is219
minutes after the original Architect and Inspector; old allowances/receipts remain.
The active decision ledger retains precise inputs and the remaining merge hold,
paid premerge/fork/withdrawal journeys and request-efficiency work. Further
verified/pushed a604598 fixes the normal merge-only recovery offer for external
Architect ownership; finite realPG check and exact-prior installed43 pass. Its
actual commandfb5140dc80514c17b18e249bfaab1262 preserves generation1 but also
expires unsent at23:51:53Z; no model or charge is repeated. 80362ec's bounded
existing-log hold reasons qualify on installed44: fresh normal UI generation3
command1d004fedf8814b0eb3b0d4e5ec9bbd26 holds at native observation with
provider_merge_requirements_pending,0 attempts/no work, deadline00:11:59Z on
2026-11-12 unchanged. bd51c2f preserves behavior while logging the five existing
provider eligibility booleans; its backend build and exact-prior45 pass. Fresh
commandebf305af3b4144568c5e0588d8353c20 expires/withdraws unsent at00:23:08Z:
native method/permission/veto gates pass, but protection completeness/check
eligibility do not. A proposed fixture-only admin increase was rejected by
automatic approval review; no permission changed. Verified829d0a7 fixes direct
non-executing external merge recovery, with the existing finite realPG check and
backend build passing.388ca44's shared Checks explanation passes typecheck,
existing Lit validation and production UI build; installed46 is in progress.
Its actual installed explanation and protected merge now qualify as described
above. Further6ef2615 removes one duplicate fresh repository observation from
work access while retaining the independent current writer/scope check; one
backend build passes. Installed47's work detail, requirement preview and revised
acceptance pass; no total request-delta closure is claimed. Both native roles
prepare the actual merged db730481 source with setup/check exit0. Normal saved
GitHub login refresh recovers expiry without new authentication. Append-only
comment6811304781 is accepted asdd35489bbd3f43df2e2397b53 with unchanged issue text.
Existing fork PR62 at31fe14a/base db730481 has real CI43132134695 passing.
Its explicit fork command6ea59f48dd0941778357cc2a4be51835 records source setup but
refuses before any model/assignment/charge; the UI incorrectly discards that
pre-packet command. The recovery fix distinguishes persisted, unretired source
preparation as preparation_pending so the same command remains recoverable.
Production backend build and focused existing production-DOM pending/remount/
identical-command recovery pass. Installed47 is normally Quit and all processes/
developer socket retire; installed48 qualification is next. Original setup
f6e2ea24c2eba700c2f4364e5 and first deadline1794447102 remain preserved; usage220.
Sodaos has accepted fixture-fork write, with original read retained for restoration.
The original refused command is never renewed. Installed48's corrected pending
reply retains fresh command6aac8384eed84a6fb5616856e9fa6992; normal original-command
recovery records one real Architect27e955b40cd9bd5e6f7c80ef2a896bac, then confirms
its delayed receipt without replay. The Architect succeeds01:43:52Z, sealed/
retired/reconciled, with typed plan9f2c4a7d1e6840b3a5f19c2e7d4a6b31 and selected-
source completeness opinion051f6798; usage220→229. First Inspector9c796952 is
allocated but unlaunched: the completed Architect's still-ready private source
occupies the repository slot. The shared source-retirement correction preserves
capacity and exact custody; external-source-handoff-pg-3.log proves normal
PublishPass retires it once, then reviewer admission passes without changing
original capture/deadline/allowance. One production backend build passes.
The first two declared-fixture checks refused a copied old native intent; the
fixture now has its own validated settled run. Those failed logs are retained.
Installed48 normally Quits with zero active/unsettled/held work. Next: install49
and continue this exact publication/review allocation; never replay the Architect.
Installed49 resumes that allocation without reapproving setup or new planning.
Real Inspector66617d4e076d59c63a0ff4533ecea900 finds the bare --uppercase defect,
seals/retires/reconciles and posts causal COMMENT5867939794 at02:11:28Z on the
captured fork head. Usage229→235 on the same Muse source. Correction source
selection still demands a live owner checkout despite the required prior
retirement. The three-predicate correction permits only that exact approved
retired recipe for phase correct under its committed-review parent, then admits
a fresh exact-SourcePull workspace; native entry/callback retain current grants,
source equality and new bounded deadline. One backend build passes; its actual
Fixer execution is still unqualified and is next. No model or review is replayed.
Installed50 retains the same root/Inspector and235-minute charge, but reconnect
hits exhausted provider quota before any Fixer launch. Its local counters show
893 wire attempts; duplicate background child sweeps perform fork/input reads
before local holds. Normal Quit confirms zero active/unsettled/held work and
process/socket retirement. Recovery evidence is goal50-quota-held-original-state.json.
The active correction now also aligns child authority/readiness with fresh
candidate preparation, moves local holds before provider reads, and preserves
one post-check child sweep plus its existing Work diagnostics. Native repository
connection now reports the provider429 instead of a malformed-catalog error.
Combined backend/native builds and the existing finite progress-gate and
external-preparation PostgreSQL checks pass (request51-{progress,external}-pg.json).
Actual installed51 correction remains unqualified: resume original root6aac,
finding5a2 and the remaining bounded correction/review without new planning.
Installed51 reconnects with valid original review/CI/root/allowance, but no Fixer
starts; usage stays235. Local traffic still reaches1860 requests. Pure retained
contract validation passes. A zero-role backend stack capture identifies desktop
readiness bypassing its unchanged-authority negative check; normal Quit then
retires all processes/socket. Existing funded-acceptance lookup also fetched
native material despite an absent receipt. Both negative preflights are corrected;
child holds now log only validated IDs/whitelisted reasons without extra reads.
The backend build and affected existing progress-gate check pass
(request52-progress-pg.log). Next: exact-prior52 installation, then inspect its
original correction hold/receipt before any further effect; no role is replayed.
Installed52 remains Ready but the original fork admission refuses before any
Fixer/preparation or charge (235 unchanged). One exported read-only admission
call captures native invalid_github_response. An authenticated fixture Git read
identifies valid repeated receive-pack .have object hints; the parser wrongly
treated them as duplicate refs. It now ignores only those validated hints,
preserving duplicate real-ref and malformed-OID refusal. The focused extracted
production parser check passes (goal52-fork-advertised-check.log), as do one
native53 production build and the existing realPG progress-gate check
(request53-progress-pg2.log). The first PG startup was sandbox socket-denied;
no check ran there. Failed fork admission now has an exact-input, negative-only
one-minute passive retry bound; success still requires fresh native admission.
Normal Quit52 confirms process/socket retirement. Next: exact-prior53 install
and resume correction eeaeff3a under original root6aac and review finding5a2;
connected correction remains unqualified. No model, receipt or deadline replay.
Installed53 verifies that fork refs now reach authenticated PR/source reads.
Preparationf47379049226bb2adfa2433d2 retains first deadline1794455702, with no
Fixer/run or charge (235). A single read-only source query reports429; it does
not establish the earlier fetch failures. Normal Quit53 retires processes/socket.
Source review also finds the shared native retired-recipe predicate still
excluding Coder SourcePull, contrary to desktop/backend admission. It now admits
exactly one of SourceRun/SourceMerge/SourcePull, preserving all native source,
bundle, approval and deadline checks; its extracted predicate check passes
(goal53-retired-source-pull-check.log). The existing negative retry clock also
covers preparation failures before repeated input/bundle reads. Native54 and
backend builds plus existing realPG progress-gate pass (request54-progress-pg.log).
Installed54 reaches Ready and confirms f473 stopped/retirement-confirmed with
the unchanged expired deadline; publication6aac is fenced/revision6 and its
allowance is closed. Usage235, zero active/unsettled runs. Original state is
retained in goal54-original-expired-preparation.json. Normal Quit54 retires all
soda/Muse processes/socket. **Active work remains Q17 INCOMPLETE:** extend the
existing explicit funding/history path now retains genuine external Architect
and Inspector provenance instead of requiring an initial Builder. A new owner
and finite remaining budget link through the finished funding command; old
review/cycle/operation ownership stays intact. Fresh correction admission and
retry/retirement use that exact authenticated history. The backend build and
existing realPG external-preparation check pass (request55-external-pg3.log):
original Inspector→fresh Corrector, exact spent counts/old rows/receipts,
idempotent funding and source/head/base/unrelated-parent refusal. Earlier logs
retain two invalid declared-fixture seeds (chronology, missing manifest);
production guards were preserved. Native54/UI/provider assets are unchanged.
Next: exact-prior55 installation and one fresh bounded continuation under
standing permission; actual connected correction remains unqualified.
Never renew f473's deadline or replay completed planning/review.
Installed55 reaches Ready from source2008d95. Explicit command
`c72a78b2655146f7af808a237c967eff` carries the spent original Inspector and unused
budget; fresh Corrector `e6f159a53de4b0df2f1a81f96748f016`, run
`e8144122aa89d607ccb8f336c7b0ea40`, binds that Inspector, exact fork head/base
and a new SourcePull preparation. This is admission, **not model execution**:
the original native owner reports no observed run and has no launch intent or
Muse process; usage remains235. The exported current-context reader identifies
only `current_plan_head_unavailable`. Fixer context incorrectly demanded a new
Architect head although this continuation reuses the old Architect. It now
projects its atomically bound correction manifest; Builder projection still
requires its durable Architect head. No synthetic plan row or old authority is
created. Backend build and existing external-preparation PostgreSQL check pass
(`request56-external-pg.log`), including complete staged Fixer context and no
synthetic head. Normal Quit55 retires app/backend/PostgreSQL and the developer
socket; the lost Quit reply is resolved by that original retirement observation.
Installed56/source8218fb8 reaches browsing readiness but execution is held by
`native recovery intent unconfirmed or differs`: original e814 remains
ContextPending/staged/unsettled, no native intent or process, usage235. Native
recovery discarded the durable marker cleared before any launch. The existing
private retirement acknowledgement now verifies that marker and absence of
intent/pending/manifest/process/custody/Muse evidence, then atomically records
the exact cancelled no-start run, zero original-source charge and consumed
reservation. A conflicting capture still refuses. Replay finishes interrupted
capability retirement. Only that proved-unused correction can support a new
explicit finite funding command; its old identity/count/deadline stay spent.
Local repository occupancy also refuses fresh child planning before provider
reads, using the same final concurrency invariant without positive caching.

Canonical D07/D08 also requires complete proposed fixes to reach funded delivery
judgment before buying another review. The delivery owner now joins the genuine
original Inspector to its causal committed correction and current tuple/CI;
material, acceptance, resolution and native merge gates retain the original
review head/COMMENT/deadline while judging the corrected candidate. CLEAR keeps
the clean path; missing proof, current pending review, stale inputs and native
human blockers remain unavailable. Native57 and the backend compile. Existing
real-PG checks pass: `request57-external2-pg.log` (no-start, zero accounting,
reopen, fresh funding and refusal cases), `request57-progress-pg.log`, and
`request57-delivery-full3-pg.log` (controlled roles, causal funded acceptance,
refusals, restart/WAL recovery). Earlier logs retain fixture type/observation/
monotonicity mistakes; no production guard was weakened and no model replayed.
Installed57 reaches browsing readiness but the retained Muse scan refuses after
64 historical services; this profile has182. Original e814 stays positively
unlaunched and unsettled, usage235. The scan now streams retained history with
the same private-file, exact-binding and duplicate refusal checks. The extracted
production check passes182-history absence/match and duplicate/conflict/malformed
refusals (`request58-retained-process-check.log`); native58 compiles. Separately,
the supervisor now refuses coordinator startup during its already-known global
execution/recovery hold, before any Go start/provider polling. Product/account
and retained reads stay available. Native59 compiles with both fixes; backend/UI are
unchanged. Normal Quit57 confirms all app/backend/PostgreSQL/socket retirement.
Installed59/source0b6345a proves actual original e814 no-start recovery:
cancelled/reconciled, sealed/retired, no process/acquisition, zero same-source
charge, consumed reservation and revoked capability. The original04:47:17Z
deadline stays exact; c72's allowance closes with its spent correction identity.
Fresh normal-UI command3662c6cf509a4e9186eeba318c77a47d funds15 minutes/run,
two reviews/one correction on the same source, without carrying old budget.
Actual Fixer8146a66f/run f1da22e5 uses original Inspector9c79 and executes
05:44:53–05:45:30Z. It stops blocked: task-start/workspace admission wrongly
requires the non-executing fresh owner to have its own Architect result/head.
All resources retire; exact usage235→237 includes this one-minute run and its
context judgment. No candidate or publication send is produced. Original facts
and tool log are retained in `goal59-original-recovery-and-fixer.json`.

Task admission now resolves the authenticated original Architect head plus the
current-root correction singleton, preserving current capability, cycle, target,
source and process checks. A separate explicit fresh funding command may follow
a failed nonreported Corrector only after closed allowance, exact accounting and
sealed retirement; typed/final candidates, journals and uncertain sends still
refuse. Spent corrections cannot transfer unused budget. Backend build and the
existing real-PG `request60-external-pg.log` pass, including actual task/workspace
admission to the declared observation boundary, fresh funding, refusal and
unchanged original captures. This does not claim native task execution.
Installed60/source4cd9e89 reaches Ready with the genuine original Architect head
9f2c4a7d unchanged at generation0. Its pre-inference funding offer correctly stays
unavailable until the retained outcome mapping is fixed: `finish_incomplete`
recorded NeedsHuman/NoReport before the native run became Failed. The fresh
funding guard now accepts that exact no-report/failed combination; all other
guards remain. Backend build and `request61-external-pg.log` pass with this actual
shape in the existing fixture. No new command, model or charge ran on60; usage237.
The same blocked/no-report compatibility now has one store implementation shared
by ordinary Builder Retry, delivery Retry and retained funding. Final backend
`correction-retry-server` and `request62-external-pg2.log` pass, including ordinary
Builder Retry/replay and unchanged retained outcomes/deadlines. The first62 log
keeps a fixture-only comparison of constructed clock metadata to stored JSON;
the rerun compares full stored before/after records. Product guards stay strict.
Backend61's earlier compiled artifact is preserved but not installed; package61
uses this final common-helper backend with native59/UI unchanged.
The separate execution-retry native-check assertion follows readiness and passes
the affected pinned-compiler typecheck (`request60-execution-retry-check.log`);
its UI scenario was not rerun and native59 stays unchanged.
Installed61/source74a1bdc proves the running backend is the qualified a6cf837c
binary. The read-only actual store offer is positive for3662, same source15/2/1;
the UI hides it behind that publication's withdrawn zero-send draft merge0c57fe42.
The shared UI now exposes funding as a separate explicit action alongside merge/
review recovery. Both retain the existing single pending-command journal; an
unknown reply cannot select another action or identity. Typecheck, Lit validation,
production UI build and `request63-retained-ui.log` pass both-offer, exact-source/
bounds, double-click and remount/same-command recovery. Actual61 sends no new
command or inference; usage237. Details: `goal61-funding-offer-and-ui.json`.
Installed62/sourceeb76b59 embeds the qualified UI in native66b61fac; backend
a6cf837c stays unchanged. Actual normal UI presents both merge recovery and
separate funding. Command2a2ae20a06be4623917f1204ec96f3c1 funds the same source
15 minutes/run, two reviews/one correction, without old-budget transfer. Real
Fixerfa8d345d/run3a1d845c reuses original Inspector9c79 and finding5a2cce1b,
commits390aaf4110b7a087d8d56b2665a20f4be079455e with native final-check receipt,
and succeeds sealed/retired/reconciled06:49:15Z. Exact usage237→244 is two run
minutes plus five one-minute judgments. The completed correction journal remains;
branch publication is held before any correction operation is allocated. No plan,
initial Builder or Inspector was replayed. `goal62-real-fixer.json` and the
original private terminal retain the actual facts. Normal Quit62 resolves its
lost reply through joined app/backend/PG/Muse/socket retirement. Only verified
duplicate public stages20/22/23 were reclaimed; complete host originals and all
installed releases/private state remain (`goal62-public-space.log`).
Installed63/source887ad68 exposes `store_conflict` before recording any correction
operation. Its atomic sponsorship join omits the external continuation's captured
connection because this non-executing owner has an empty execution connection.
Publication and merge registration now share the complete three-owner source
projection. `request64-registration-pg2.log` passes the actual registration
transaction, withdrawal refusal and unchanged owner, with declared candidate/native
facts and no provider send. Backend `corrected-context-registration-server` builds.
The separate context handoff now exports the exact successful settled candidate
and reads its captured live or confirmed-retired recipe in bounded temporary
Git-only isolation. Original source/setup receipts, native address and retirement
stay exact; setup/execution authority is not renewed. The final affected Rust
typecheck passes (`retired-corrected-context-rust-final-check.log`). Existing
native context assertions include prior-instance reads and unchanged source;
their runtime execution awaits matching app/broker/preparer/context-unit assets.
Installed64/source5336f457 applies the exact-prior app/helper upgrade, preserving
the original execution manifestd7311d18 and installing2697ff1c. Native correction
operation`soda-2a2ae20a06be4623917f1204ec96f3c1-publish-2` commits once07:22:58Z,
with exact-old-head/fork/source/actor/consent receipt and complete reconciliation.
Real CI43174849337/job131036496761/app15368 succeeds on390aaf41. The read-only
actual native context request succeeds using the original62 preparation/address,
with unchanged stored preparation and no setup/model. The owner-approved fixture
admin grant is guarded and restored to write/admin=false. Real funded decision
892ed414a044433dd448e6d29a25ba7f selects ready_to_merge at0.92 and records
acceptance06d87b1343fd13593c6af45c2185871f at07:32:36Z, binding original Inspector,
corrected tuple, complete material, CI and policy10. Fingerprint657d3d427aef97cae74427424a1aa0c1860df6fffab3d94edad26a13a223804c
and the one-minute charge remain retained; total245. Evidence:
`goal64-correction-ci-paid-delivery.json`.
**Q17 remains INCOMPLETE:** original merge31019ff6 remains open/unbound with
zero attempts/no operation; current funded-acceptance admission reports
funded_delivery_unavailable despite the saved ready decision. Installed65/c5c46d9
adds bounded admission-stage/fingerprint/context diagnostics, but its first
identity request finds core quota exhausted (5000-used);62 further attempts are
suppressed, not sent. This does not attribute all5000 requests to65. Normal
Quit64/65 resolves lost replies through joined app/backend/PG/Muse/socket
retirement; fixture team is restored to write/admin=false. Usage remains245.

The owner's request-volume correction now gives production native transport a
private, restart-preserved600-attempt rolling-hour ceiling for every wire kind,
plus a provider20% reserve. No credential/request text enters its bounded journal;
corrupt/missing retained state refuses, and an already-sent causal response remains
readable if saving a hold fails. Local429 text identifies Factory's own limit.
Passive bulk scans wait five minutes after completion while local worker/MCP/
retirement observation keeps10 seconds; explicit commands and fresh settled
results wake bulk work. Existing merges get budget before repeated child advice.
The merge authority owner returns its existing validated acceptance, removing one
duplicate full capture (at least7 wire requests) without cross-pass caching or
relaxing later revision/permission/send checks. Go backend builds;
`bounded-polling-progress-pg2.log` proves original merge lookup before checks and
the existing cancellation/refusal gates. `bounded-polling-delivery-pg.log` passes
all three controlled-role/paid-acceptance/restart/WAL phases without inference or
provider effects. `request66-github-budget-final-build.log` and final-check.log
pass the exact production budget's600/601, rolling expiry, provider reserve,
competing/reopened owners, pending replacement and missing/corrupt refusal cases,
using synthetic time/responses and no network/keyring/model.
Installed66/source5379d7ab proves the hard ceiling: ordinary account/repository
selection reaches600 attempts and subsequent requests are suppressed; core
remaining4415 confirms the local ceiling acts before the provider is exhausted.
This also exposes an unacceptable remaining idle-volume defect: Feed's10-second
refresh repeats repository authority per row, and status repeats it per field.
Quit retires app/backend/PG/Muse/socket; the original private budget is preserved.
The correction groups Feed observations per repository separately before/after
assembly and shares only request-owned status/access inner reads. Outer checks,
writers and setup stay fresh. Feed passive refresh becomes5min; planning/repair
progress1min. `request67-native-read-capture-pg.log` proves four fresh repository
reads per native status/access HTTP, final-withdrawal refusal and scope isolation.
`request67-feed-page-pg2.log` proves two observations per distinct repository,
complete Post projection, fresh final names, filtering/unknown refusal and retained
cursors through real PG; provider replies are declared, no network/model runs.
The first Feed fixture failed because plain posts lacked intake records; corrected
fixture rows preserve production guards. UI typecheck/Lit/production build pass
(`request67-ui-{typecheck,lit,build}.log`); backend builds as
`grouped-read-server` SHA256de658b726794b033d1ab2be5cbae4ca27cbb2ea75f80b7fb8dc1b1d31b8619e1.
Installed67/source50f0d7857cf4eecf25ce195148725874f29e6fae passes exact-prior66
upgrade, archive/inventory integrity and Ready, with the new UI and unchanged2697
helpers. Local status proves attempts0 and retained600/600; the original budget
SHA25615fff11751abcf7bdf7a075dc7d5165044c23cbeb77fc66c1609ebe8ff07e066
is unchanged before upgrade, after restart and after Quit. Local store readback
confirms245 charged minutes,0 active/unsettled runs, and original merge31019ff6
still open/unbound revision1 with0 attempts/no operation. Normal Quit's lost reply
resolves through joined app/backend/PG/Muse/socket retirement. Exact build inputs,
hashes and readbacks: `package67-*`, `goal67-budget-restart.json` outside Git.
**Recovery:** source and checks committed on main; no running app/check, model or
uncertain new effect. The original consumed budget prevents positive quiet-volume
measurement until first expiry09:35:01Z/all debits09:39:33Z on2026-11-12. After
09:40Z (10:40 Amsterdam), launch installed67 once, select the saved account/fixture
once, measure settled quiet traffic through local status snapshots, then trace
the original merge using its retained ready decision. Never delete/reset/copy
around the hold. Genuine user-side provider revocation is separately pending.
The owner's further request minimization removes the separate full status HTTP
read after every native Feed page (up to8 followed repositories). A bounded local
allowance-only projection shares the request admission and the Feed's separate
fresh final visibility seal, including empty pages; subscription scope is retained.
Older hosts omit this optional field and keep their previous UI fallback. Feed
passive refresh now waits5min after completion rather than running on an interval;
known settled plan/generation pages stop minute polling. Native CI snapshots
share their fresh PR between projections, eliminating2 duplicate PR GETs per
automation-check read while retaining full paired snapshots and permission guards.
`request68-{native-feed,feed-holds}-pg.log` pass actual native HTTP/PG count,
subscription, empty/advisory withdrawal, unknown refusal and compatibility cases
with declared provider replies. `request68-native-check.log`, final UI typecheck,
Lit and build logs pass offline. Backend `lean-feed-server` builds as
SHA256a6c0f8f14ae3764d387418160b4750a0fbdfbfd63a0e624ebd0ae0f1704737a1.
No GitHub/model/app action was needed for these checks. Installed68/source8d062767
passes exact-prior67 upgrade/integrity/Ready with the unchanged2697 helpers, zero
wire/semantic reads, unchanged original budget bytes and natural debit expiry.
Local store confirms245 minutes,0 active/unsettled, original merge31019ff6 still
open with0 attempts/no operation. Original Quit's lost reply resolves through
joined app/backend/PG/Muse/socket retirement. Exact source/build/inventory and
readbacks remain in `package68-*`, `goal68-installed-minimal-reads.json` outside Git.
Positive quiet-traffic qualification remains separate; preserve original receipts
and the09:40Z retry boundary above. The typed, request-owned handoff now reuses
funded delivery material's final provider projection in merge admission, removing
its immediately repeated5 semantic reads. The continuation is single-use under
the original context/aggregate deadline, exact stored publication/revision,
source/fork/account, policy, target and native revision. Existing causal review
and acceptance proof still run after funded authorization; the final pre-send
observation remains fresh. Legacy hosts retain their original path. Source review
fixed the missing synthetic PublicationID before effectful qualification.
`request69-funded-role-pg.log` passes all three controlled-role/paid-acceptance/
restart/WAL phases plus actual native cancelled/stale-publication entry refusal
with unchanged publication/merge/funded-receipt rows. `request69-progress-pg.log`
passes legacy admission/race/cancellation gates; both use declared provider facts,
no inference or provider effects. Backend final build passes, SHA256
a7162e4acb38811d096cfc86fb7c08865d0a86aadf41d0db62ed8dd64dda8db3.
These negative/legacy checks do not prove the positive new continuation: matching
installed backend, original connected merge, safe reuse marker and actual request
counts remain next. Reuse unchanged app68/UI/helpers; no model or send replay.
Installed69/source878390313b88552218f61fd7411774475c623f94 proves the positive
single-use handoff at10:00:40Z on2026-11-12, reusing the original paid ready
decision without inference. Settled navigation uses45 wire requests; two quiet
minutes add1 scheduled background request. The resumed merge nevertheless reaches
372 total attempts and times out in the final fresh provider observation before
native merge preparation. Original merge31019ff6 is now allocated once:
operation `soda-2a2ae20a06be4623917f1204ec96f3c1-merge-1`, deadline10:05:31Z;
no merge effect or no-send proof is claimed. Normal Quit retires all app/backend/
PG/Muse/socket owners by10:05:58Z. Fixture admin restores write/admin=false;
245 charged minutes/0 active runs and the original372-debit journal remain.
The next correction consolidates those five merge-readiness projections in the
native connector: one authenticated reader, shared raw PR/repository/base branch
and CI sources per snapshot, two complete snapshots including private test-merge
binding, final authority recheck and unchanged fresh pre-send observation. No
cross-request cache, extra send authority or longer deadline. Expired allocated
intents now go directly to their original cancellation/receipt owner, avoiding
another material/permission traversal. `request70-native-check.log` and backend/
harness builds pass; `request70-progress-pg.log` proves expired unknown remains
open and only causal confirmed no-send withdraws, preserving original intent and
deadline with zero provider/material reads. All three controlled-role/restart/WAL
phases pass in `request70-role-pg.log`. These are offline checks, not installed
qualification. Next: install matching native/backend assets once, recover the
original operation through its causal cancellation owner before any fresh merge
preparation, then measure the bounded connected path. Never renew its old deadline
or replay the paid decision. Installed withdrawal/user-side revocation remain open.
Installed70/sourcefeaac61effd6006ddc1a3d6016347e51856cca28 passes exact-prior69
upgrade, full inventory integrity and Ready with original UI/helpers/profile and
budget bytes preserved. At10:25:28Z its real cancellation owner records human
command `caee4a0abd8dd9481ec6601e2844362d` as unclaimed, complete/not_committed/
cancelled, reason cancelled_before_dispatch, with cancelled_before_preparation
capture. Original merge31019ff6 withdraws revision6 with unchanged work, paid
generation and10:05:31Z deadline. This is causal no-send evidence. Status proves
0 wire/semantic reads; repository734/source3d348082 remains245 charged minutes
with0 active/unsettled runs. Quit action goal70-local-recovery-stop-1 loses its
reply; complete process/socket retirement resolves it. Exact inputs/readbacks:
`package70-*`, `native70-inputs.json`, `goal70-expired-merge-recovery.json` outside
Git. **Recovery, INCOMPLETE:** no app, guard, check, model or uncertain new effect
remains running; no owned edits after commit. Compound connected request counts/
full fork merge remain unverified. Preserve all372 original debits rather than
run another partial pass against only228 remaining requests. All debits expire
11:01:12Z (12:01:12 Brussels) on2026-11-12. Next after11:02Z: launch installed70
once, select the retained account/fixture once, recover fresh confirmed-no-send
merge preparation through the normal Work UI, then measure one bounded journey.
Use a new explicit command/generation; never renew original authority or repeat
the paid ready decision. Source withdrawal/provider-side revocation remain open.
The11:26Z resumed local inspection finds the next concrete recovery gap before
provider reads: a withdrawn allocated no-send is excluded from the fresh-command
offer, and its still-open inference allowance is rejected despite settled runs.
The store now admits only complete, causally cancelled/not_committed, expired
allocated generations through a new explicit merge-only command. Current standing
authority and settled custody still apply; the exact predecessor is archived and
the existing inference allowance stays byte-identical. `request71-external-pg.log`
passes real PostgreSQL preparation/replay/history/allowance behavior and unknown/
unexpired refusal with declared provider facts, no model or provider effects.
Backend/harness build and UI typecheck/build pass. GitHub login is expired locally;
the owner's fresh installed approval saves the same sodaos connection. Public
verification code/expiry and account-state text now have status roles for local
developer inspection without screenshots. Matching installed assets and the
bounded connected fork journey remain next; no old send authority is renewed.
Installed71/sourcecd241c866122e99ca689bbabfb7a91fcac542ed3 passes exact-prior70
upgrade/integrity/Ready, renewed saved sodaos/workflow login and semantic account
status after restart. Original merge remains withdrawn revision6, usage245/0 active.
Normal UI navigation reaches the confirmed-unsent merge offer for issue57 without
sending a command. An older similar-title issue was opened first; its saved route
reveals issue1, then the retained acceptance title digest identifies the exact
issue57 on page3. This detour and automatic delivery-material reads consume more
requests than intended: local status reaches509, then the original retained budget
reaches600 (16 login +584 installed-session attempts) before normal Quit joins all
owners. No new merge/model command or charge; fixture admin was never enabled.
The next defining correction removes the separate identity read before an already
authenticated selected-repository observation, avoiding that duplicate GitHub read
in each HTTP admission. Read-only Work inner callbacks share their request's repository proof;
outer visibility and all writers remain fresh. A finalized exact-target merge now
holds background child advice before material reads, while native retirement and
original merge reconciliation remain live. `request72-progress-pg.log` proves0
separate identity reads,3 repository reads for Work including final withdrawal,
scope refusal and actual PublishPass holding a cancelled exact candidate before
acceptance/material I/O. The existing three-phase role/restart/WAL suite passes in
`request72-role-pg.log`; backend/harness builds pass. Provider/status facts are
declared in these checks, no model or provider effects. Matching installed volume/
fork merge qualification remains INCOMPLETE. Preserve the600-debit journal and all
old command/decision/deadline receipts. All debits expire12:53:29Z on2026-11-12;
resume at12:54Z with one correct issue57 Work journey and a fresh explicit merge
command only. Guest disk was grown40→64GiB without removing any release/profile.
**Installed72 follow-up (2026-11-12), INCOMPLETE:** natural expiry preserved the original600-debit journal. Installed72 reached correct issue57 directly and admitted fresh merge-only command `6dd5095cffa74daaac6e778c85d1edcb`, preserving original31019ff6 cancellation/generation exactly. Its13:01:11Z→13:06:11Z authority expired before allocation because progress waited behind the five-minute passive poll. Last saved row is open/revision0/attempts0, not a committed merge; source734/3d348082 remains245. Normal Quit joins all owners; fixture team is restored to write/admin=false. Navigation used161 calls; session ended with513 retained calls, no new model. This is still excessive and does not qualify volume or full fork delivery.

The follow-up wakes the running coordinator on its next ten-second tick after a newly saved merge-only command, without waking on replay; the existing real PG external-preparation check proves that behavior and unchanged history/allowance. Passive CI now excludes finalized exact candidates until fresh preparation; the real progress-gate check passes this and existing withdrawal/scope guards (`request73-{external,progress}-pg.log`). GitHub delivery discussions share their Go-only read preflight across the two bounded traversals; native reads still authenticate/read the repository, final provider recheck and write admission stay fresh. Backend/harness builds pass; positive installed discussion/request savings remain unverified.

**API amplification correction (2026-11-12), INCOMPLETE:** owner bans quota waiting. Cooldown timer3077/PID755958 was stopped (exit143); app/backend/PG and fixture admin guard remain stopped, original513-debit journal unchanged. No live provider/model call followed this instruction. Do not resume on a timer or treat renewed quota as a passing gate. AGENTS.md now preserves that rule.

Current source removes duplicate initial visibility checks within the same authenticated HTTP request: the existing production Go/native HTTP/PG check asserts exactly2 repository observations for status/access (previously4) and Work (previously3), including fresh closing withdrawal refusal and foreign-scope refusal. A configuration PUT also makes a fresh writer observation and refuses withdrawal without recording its grant. Delivery material keeps both complete discussion traversals, but only one closing paired CI/protection observation; its existing native decoder/PG check asserts13 declared native reads through closing permission refusal, returning no material. These are native semantic counts, not a measured GitHub wire total. The previous discussion-preflight addition was ineffective because readScope was already local; it is removed. A fresh merge-only command now wakes only its exact durable row rather than a global discovery/delivery pass; the running-coordinator check settles declared withdrawal on the next ten-second tick without waking unrelated comment/intake polling. `request75-progress-pg.log`, `request75-external-pg.log` and final backend/harness builds pass without provider/model effects. No full-volume or installed-delivery completion is claimed.

**Current recovery:** current source is committed locally on main; automatic approval review rejected remote push because the active goal was cleared. Installed74 inventory69fa8f4104026cb8b00198f7217b1b698569935f4bca7dccdb4d26cf4a2019b9 still contains sourceb3df34e and remains stopped; current source is not yet installed. Original fresh command6dd5095c is retained open/revision0/attempts0 with its expired13:06:11Z deadline; predecessor31019ff6 cancellation and original paid decision/candidate remain exact, source734/3d348082 charge245. Next executable action: qualify a complete bounded native wire transcript against the existing no-forwarding declared provider before another live attempt, including startup/navigation, idle polling and exact merge command. Continue eliminating measured amplification locally; no quota waits, journal reset, account rotation, inference replay or deadline renewal. Full fork merge, acceptable complete wire volume, installed source withdrawal and actual user-side revocation remain open. No owned process, check, timer or uncertain new send is running.
Never
renew an old send deadline or replay the Fixer/paid decision. Installed56
authenticated browsing passed before remote revocation
(`goal56-installed-revocation-positive.json`); account interaction is pending.
Saved credentials remain. Exact release/check inputs are retained outside Git;
current native context, fork publication, CI and paid decision pass their scopes,
but the full fork/merge and installed withdrawal/revocation gates remain open.
Manual PR56 and own-issue PR58 deliveries retain their completed scopes; neither
substitutes for this automatic/fork requirement.

**Active GitHub-only verification (2026-11-10), INCOMPLETE.** Baseline
`256ae2ad401d1b2ece9dc472fd2a646f49a9dc23`; evidence is retained outside Git at
`/home/vince/Projects/github-verification-20261110/`. Go verification found and
fixed grant use before loading in candidate admission and an invalid host-ID
conversion in the shared compilation closure. The existing retained-review PG
fixture now uses `UpdatePublication`, including normal allowance retirement,
rather than bypassing it with SQL. Existing real PG cases additionally cover
policy withdrawal/re-enrollment after discovery I/O, initial-acceptance refusal,
and completed-delivery replay/conflicting-root refusal.

`go-final.log`, `store-final.log` (353 top-level real PostgreSQL checks),
`review-pg.log`, `intake-races2.log`, `ui.log`, `lit.log`, `boundaries.log`,
`unitban.log`, `native.log`, `desktop.log`, `retained-ui2.log` and
`external-ui2.log` pass their respective source, PG, native compilation and
production shared-DOM scopes. `migration.log` qualifies concurrent actual
installed103-to105 migration on a disposable copy: all75 table hashes unchanged,
exact prior103 and unknown106 refusal, current reopen and joined PG. Native
transaction/restart/WAL recovery passes in `native-pg-crash.log`.

Actual production bundle inventory
`a227c6753da25e240748580c9324c834c33cc9dd55a75c61a424e90862da599f`
is installed in the existing Debian13 guest through exact prior app/helper
manifests. `build-inputs.json` retains baseline256ae2a plus the two compile
corrections; its Go1.27.0/Bun1.4.2 inputs are not a fresh-release qualification.
Original stopped profile/keyrings are preserved in private `original103.tar.gz`
(SHA2563014daab2c262add64b327c7e6185c1f4f5cb96e5b2ab9e2e3f6fc43881730f6).
Normal GUI Quit, actual105 reopen, saved GitHub refresh and fixture reconnect
pass. Both native roles prepared exact merge0954a2d9; see `prepare-state.log`.
Authenticated native issue/original-creation reads pass at cursor54 without
dispatch. GitHub charge remains153 minutes; no new inference has run.

Provider readback reuses the original PR55 COMMENT5842988198, successful real
CI42819121752 and causal merge0954a2d9 of reviewed54b82ef2. New external
fixture [PR56](https://github.com/LevitateOS/factory-installed-github-check-20261109/pull/56)
is veighnsche's same-repository candidate3dd5ed757827304b472d6d7ff5e982539a66abaa
at base0954a2d9. It omits one required help line; real CI42889791337 fails.
Issue54 was reopened with its text untouched; all create/update/reopen replies
are retained in `external-*-receipt.json` and `issue54-reopen-receipt.json`.
No adoption/model command has yet been sent. Original uncertain publication
0bc012940c247259280c0c90166c388c remains fenced and unreplayed.

Historical pause record, preserved from the earlier session: the current
GitHub/Muse continuation and recovery state is recorded in
`docs/development/untangle-codebase.md`, “Retained review recovery fix
(2026-11-11)”. That later record supersedes the process/next-action details below.

**Paused at owner request; INCOMPLETE.** Verified fixes and the evidence above
are committed locally as `d3df93875d3c9e5920d16880fb2d6018bd407336`, not pushed.
A clean production bundle from that commit is ready at evidence directory
`stage-clean` (inventory SHA256
`28e12cf6b76f1e10c1522c34f745920963fd0d9f524cccb9ecab0a62dd183cb1`),
but is not installed. No check or paid inference remains running. Last retained
readback (`pause-state.log`): zero active/unsettled runs, zero external adoption
commands, unchanged153-minute GitHub charge. No new uncertain effect exists.

Recovery: the original installed app/backend/PG remain live and idle in guest
port22209 (QEMU2062457, app965603, backend965748), profile
`/home/factory/q28-format102/profile`, session owner
`/home/factory/github-verification60/session.pid`. The only owned uncommitted
edit at pause is this recovery record. Preserve PR56, the reopened issue54,
preparations and all original receipts. On resume, recover their current state
before effects, then use issue54's installed Work panel to inspect PR56 and
admit its exact explicit external command. No adoption has been sent. Actual
review/correction/CI/allowed merge, fork execution, automatic new-PR discovery
and remaining installed/security journeys stay open. No Fountain host or
consumer qualification is included.

**INCOMPLETE — source implementation (2026-11-10), unverified.** Shared
`external_publication.go`, `control/publication_external.go` and
`store/factory_external_publications.go` now compose explicit same-repository PR
selection/admission, a distinct non-executing owner, current accepted issue/real
completed plan, exact native PR/issue/author/head/base/profile/connection, current
policy, selected source and a finite review/correction allowance. The existing
command journal replays admission without a new observation or model. Own PRs,
duplicate heads, active/unsettled runs/preparations and uncertain sends refuse.
`FactoryCandidate.SourcePull` and `native_external_source.go` fetch authenticated
exact-head bytes between matching PR observations, then use the existing
preparation/custody owners. Review/correction/check/merge consumers distinguish
external target identity from Factory creation receipts. Paid delivery material
and merged-result preparation permit an external candidate without inventing an
initial Builder/export/checkpoint. The shared work panel retains the exact
adoption command across lost replies and labels its external origin.

In this source implementation, a current completed investigation at the exact
base is reused when available. When none exists, `ExternalPullPlanning` now
records a real bounded Architect packet and command in the same transaction,
holds initial Builder advancement, admits the completed plan/completeness
opinion, reobserves the original PR and promotes it under the same charged root.
Lost replies recover that assignment/run; generic Retry cannot discard its
external purpose. No additional allowance is created at promotion. The selected
policy revision binds model choices before packet admission. This path requires
the ordinary approved source preparation at the captured base; it does not send
unowned setup work. Both roles and delivery judgments currently require the same
explicitly selected inference source.
Fork execution stays unavailable even with captured consent because the native
source adapters support only same-repository PRs. Automatic discovery of new
external PRs is not established by the explicit selection path. No tests,
builds, apps, migrations, network effects, inference, process inspection or Git
commands ran; these changes are uncommitted and do not close Q17/Q23.

Recovery/withdrawal uses the same publication owner for external candidates
without requiring an initial Builder run. Published external continuations now
participate in ordinary withdrawal selection; confirmed withdrawal retires only
Factory's continuation and retains the external PR/human text. Correction
receipt adoption keeps its actual run when cancellation races commitment.
Unknown native outcomes remain pending. Fresh planning's command receipt is a
typed planning/publication admission; its retained UI verifies the original
policy/source/target request before releasing the local capture.

`control/external_pull_events.go` and `store/factory_external_events.go` now
translate PR-number or exact check-commit hints only into existing readiness
work for admitted external publications. They cannot create an adoption,
allowance or worker; normal serving rechecks provider facts and current selected
runtime authority. Canonical SodaOS `internal/web/api/factory_pull_intake.go`
and the existing intake route pass signed PR/sync/review/comment/check locators
through this wake path after HMAC verification. Factory-created and unselected
PRs remain ineligible here. These consumer edits are also unverified and
uncommitted; the retired appliance was not contacted. General discovery/adoption
of an unselected external PR still requires explicit policy/source admission.

Outstanding. Exact PR/head/base/policy/fork admission and adoption implementation can proceed independently. Full correction/review/CI progression needs those delivery phases, not blanket Q01–Q16 completion.

```text
Execute through Q17 — GitHub external PR adoption. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q17 despite the document's historical paused snapshot; it does not authorize work beyond Q17 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q16 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q17. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q17:
Finish adoption of eligible external GitHub PR updates/reviews/checks into the real workflow, replacing ignored-PR behavior. Bind exact head/base, canonical repository/actor/issue, current policy and explicit fork-execution authority before any worker launch. Prove stale/update/withdrawal refusal, no recursive or duplicate adoption, actual correction/review/CI progression and retained restart recovery. Do ordinary functional admission checks here; separately record any hacking-like fork/adversarial test for Daybreak without weakening the launch boundary.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q17, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q17, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q17; do not start Q18.
```

<a id="q18"></a>

### Q18 — Fountain configured-host login and grant lifecycle

**Complete within ordinary configured-host/native scope (2026-11-09).** Factory
`920d8c6e76b5c457f419104cd9d3b271d62d5eaf` pairs with canonical
Fountain `b7d7b2cbd005c41dce59cee2eb062572276d2143` adds operator-selected
public OAuth discovery and authenticated immutable-self identity without broader
user scope, plus conflict-safe first reservation reads. Retained D6 ownership
`e88b50dadb91b5ea4bb39dcf80307939d3270fed` and gateway merge
`2e57559c0e4844baba861a86632d083192537ff3` remain ancestors, including both
gateway parents and `778e08aa98329848ddca1c07295120cf5fd082a8`.

Factory's native connector now performs configured HTTPS PKCE/loopback login,
verified actor capture and client-bound encrypted v2 grant refresh. Retained raw
and v1 credentials keep their connection identity and require explicit sign-in
before provider refresh. The desktop exposes login/cancel/refresh/removal and
read-only repository enrollment using one immutable native command/proof. A lost
enrollment reply adopts the original command by lookup; refresh/reopen/replay
cannot reactivate a withdrawn enrollment. Read enrollment grants no execution
or publication authority.

Actual canonical TLS-host/native checks passed in
`/home/vince/Projects/q18-fountain/journey6.log` and `native6/native-check.log`:
old-format migration, real code/token/self exchange, native profile proof, lost
committed enrollment reply/readback, provider access expiry/refresh, old-revision
refusal, retained reopen and withdrawal during a real committed refresh reply.
Exactly one original enrollment send precedes lookup; two explicit exact-command
replays preserve the active and then withdrawn states, and two refresh requests
include the withdrawal race.
`reservation-check2.log` proves both concurrent first-read PostgreSQL caller
transactions survive with one idle revision, followed by one winning ordinary
claim. Existing TLS/keyring/proof evidence is reused. Owned native runtime,
PostgreSQL, keyring and bus are joined and the fixture credential is withdrawn.
Production desktop build `q18-desktop-build4.log`, locked native build
`q18-native-build9.log` and TypeScript `q18-typecheck4.log` pass. These are
actual host/native checks, not an installed Fountain or desktop journey; installed
UI/provider/lifecycle evidence remains Q27/Q29, placement/privileged grants Q19,
and all broader security gates remain open.

```text
Execute through Q18 — Fountain configured-host login and grant lifecycle. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q18 despite the document's historical paused snapshot; it does not authorize work beyond Q18 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q17 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q18. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q18:
Work on Fountain host source in canonical /home/vince/Projects/forgejo-ext and its existing Factory connector. First verify retained D6 e88b50dadb91b5ea4bb39dcf80307939d3270fed and gateway merge 2e57559c0e4844baba861a86632d083192537ff3 with both original gateway ancestors. Finish real configured-host desktop OAuth/enrollment/refresh, immutable profile proof, old-install migration, in-flight withdrawal/expiry and concurrent reservation first-read behavior. Reuse the existing TLS/keyring/reopen/enrollment evidence rather than repeating it without a new risk. Preserve existing reservation semantics and caller permissions; no global-lock redesign, new grant framework or patch-copy implementation. Placement/operation authority is Q19.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q18, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q18, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q18; do not start Q19.
```

<a id="q19"></a>

### Q19 — Fountain placement and authenticated operations

**Implementation-only continuation (2026-11-10), UNVERIFIED.** The owner’s
no-execution instruction remains in force. Source reading of canonical Fountain
`services/nativeoperation/controller.go` confirms that controller selection uses
current repository administration, while desktop operation authorization uses
current code-write permission on the selected controller. The shared controller
UI now treats these capabilities separately; an explicit `canAuthorize` no longer
inherits a selection-only refusal. Older consumers without that capability retain
their prior `canSelect` fallback. Native `OperationGrant::allows_current` also
checks its original expiry locally so a previously active observation cannot
authorize work after that deadline. Journal lookup and physical retirement keep
their existing separate paths and remain available for expired authority.

Owned edits: `frontend/factory/work/runtime-controller.ts` and
`lib/desktop-runtime/src/fountain_provider/controller.rs`. Canonical Fountain
authority remains unchanged; no engine-owned host selection or new grants were
introduced. Existing exact captures, claim/operation journals, generation checks,
same-command recovery and competing-controller refusal stay with their original
owners. No tests, builds, formatters, app launches, provider calls, inference,
process inspection or Git ancestry checks ran in this pass. Changes remain
uncommitted/unverified. Existing Q15/Q16 edits and retained state are preserved;
Q17 remains outstanding. Q19’s full connected/installed qualification is still
incomplete, including the affected writer/admin UI and expiry journeys. No new
process or effect was started; retained owners remain as last recorded in Q27.

Installed control/preparation increment (2026-11-10): actual clean787a15bc976f
current37 bundle, inventoryf6942ddb52ac60a4e8ca1f87d04518656d2473866b0ca849e34ea2474295f254,
and canonical Fountain27074cd5dd pass
`q25-package/fountain-ui37c-journey.log`. A distinct public control OAuth client,
read enrollment, desktop generation1 and explicit operation grant were selected
through real keyboard/UI. Disabled/unfunded policy and exact clipboard-verified
setup/check scripts prepared both roles at source28ff702d84c024b15f2620c5d0a9a0a50fa8a94b.
Both setup/check exits are0; original requests/completions remain byte-identical.
Withdrawal physically retired both roots and host claims; Finish retirement
made the controller inactive. Root `host-retirement-receipts.log` retains both
manifest/retirement digests. Normal Quit/reopen, refresh, exact enrollment replay,
withdrawal/inactive replay, credential removal and final Quit pass; app/PG/host/
keyring/compositor owners joined. Zero runs/charges. Execution used the actual
installed launcher in the ordinary host user session; the compiler-hidden
recipient view remained browsing-only because its PID namespace could not
authenticate the privileged broker. This does not qualify a clean guest or
appliance, active expiry during blocked I/O, or funded delivery. Earlier37/37b
fixture-discovery/port failures remain preserved; neither dispatched work.

**Current preparation increment verified (2026-11-10); Q19 remains INCOMPLETE.**
Native workspace consent and immutable setup decisions now capture the selected
host operation grant. Go re-admits the exact approved request after host claim
I/O; Rust journals one digest-bound preparation claim before constructing either
role, watches withdrawal/expiry independently of provider I/O, and confirms
physical retirement before settling that claim. Background reads recover the
exact enrolled Fountain account/repository. Local capacity/workspace consent is
separate from host-owned controller selection; read enrollment grants no setup.

`q19-authority/product40-connected.log` passes actual public environment consent,
source/recipe approval, both privileged role preparations and exact approval
replay. Current schema101 `product43-connected.log` adds actual live-worker
withdrawal, physical/host retirement, reopen receipt adoption and old-constructor
refusal. `product42b-connected.log` loses the original preparation claim reply:
no constructor/worker is admitted from lookup, exact approval replay sends no
second claim, and definitive no-start/reopen preserve the original outcome.
All owners joined; no models. Canonical host fixture owner is
`e8b967567e39ef3aa9780fee5193b582c5addc37`; Factory inputs are1743ed2 plus
`q19-authority/preparation43-source.patch` (ffdfdeb1145ad829e79c9220c5866795358a7805a8449d8cad306ed4b606c13e).
Types, language boundaries, affected contract builds and selected real-PG
store/migration checks pass (`product42-*`, `product41-store.log`). Earlier39/42
logs preserve missing fixture enrollment, shutdown-executor and absent-directory
check failures; none was retried under its original command or promoted to a pass.
Installed configuration/preparation, expiry during in-flight I/O and full
publication/delivery integration still need their required journeys.

Explicit policy grant selection (2026-11-10): shared role settings capture the
chosen native Fountain operation grant, including execution, rather than using
read enrollment as operation authority. The connector re-observes exact current
host actor/repository/runtime/generation, operation list and original expiry.
`q19-authority/product38c-connected.log` passes a real policy refusal for the
limited host grant, a real disabled-policy save/readback for a freshly authorized
full grant, and the existing source/worker/withdrawal/recovery journey. All
owners joined; types pass, no inference. Checks38/38b preserve their successful
policy checks and subsequent fixture dispatch holds. The declared single-role
worker now clears only its exact policy-disabled fixture hold through the
existing CAS owner; this does not qualify full automation resume. Captured
privileged preparation and connected delivery remain incomplete.

Preparation source adapter (2026-11-10): the enrolled Rust connector now
projects target-tip, bounded optional setup/selected files and exact digest-bound
source bundles into the existing product contract. Actual canonical-host
`q19-authority/product37-connected.log` passes these reads and stale-source
refusal, then the retained finite-worker/withdrawal/recovery journey; all owners
joined, no models. Source bundles retain the host source owner's default-branch
reachability restriction. This supplies input observations only; privileged
preparation still waits for captured operation-grant admission.

Native shared-read integration (2026-11-10): the enrolled Fountain repository
now binds through Rust custody and the existing Go product/canonical services to
the shared desktop. Repository selection checks the exact current enrollment;
identity/repository, paginated issues, detail and comments are authenticated and
bounded, with current enrollment checks after I/O. Unsupported writes/execution
remain unavailable; issue-only enrollment is not claimed by a code-reader fixture.
New sign-ins explicitly discover repository+issue OAuth scopes using protocol2;
legacy discovery and existing refresh scopes are preserved. Canonical Fountain
a95a153528 corrects OAuth scope parsing and adds opt-in comment pagination while
preserving unpaged callers. `q19-authority/product31-connected7.log` passes actual
TLS/OAuth/native custody/shared Go reads, two issue pages, detail/comments, finite
worker/retirement and provider revocation/reconsent without renewed old authority.
All check owners joined; no inference. Checks1–6 preserve their original scope,
configuration/paging refusals and fixture-only URL/session failures. Types,
language boundaries and production current31 build pass. Installed Fountain
presentation, captured preparation grants and full execution/publication/intake/
adoption remain outstanding; this read integration does not close Q19/Q27/Q29.

The shared configuration now also withholds GitHub-only binding choices and
native setup from Fountain read connections, and refuses preparation writes.
`q19-authority/product32-connected2.log` passes actual shared status/setup reads
with no operation bindings or available preparation, then the existing connected
read/worker/revocation/recovery journey. It preserves the separately declared
finite-worker setup fixture; real product preparation still needs its captured
host-grant integration. All owners joined; no inference.

Installed shared reads exposed a local controller button incorrectly enabled
on Fountain connections. The native composition now refuses standalone placement
and environment-grant admission for Fountain, preserving host-owned authority.
`q19-authority/product34-connected2.log` passes `can_select=false`, actual PUT
refusal before changing placement, and the existing connected read/worker/
retirement/revocation journey; all owners joined, no models. Check1 stopped at
an SSH fixture port collision before native admission; check2 uses its own port.
Actual installed current34 `fountain-ui34/shared-current-controls.png` shows
the disabled local actions while enrolled shared Feed/issue reads remain usable.
Production build and language boundaries pass. Input0c6f4d1 plus
`q25-package/current34-source.patch` (dbe128089e2f45dcfe16eaf9a7ac205ad6da8aa690d9feda0f15fdd510739a51);
inventory8a8979f68f61243b429c00f81b1fbe021ae8e253b5548575992668d4c35f672a.
This fixes presentation/admission, not the still-missing privileged preparation
and full delivery integration.

**Verified native bridge increment; full Q19 remains INCOMPLETE.**
Factory 65f4c0ced5a9deb83aa748929ec04cf26f481dae owns this increment.
`q19-authority/native-worker-connected9.log` passes canonical Fountain
b81819dacfa759eb5fa1d0231d098181fac16678 (parent b8790bcbe1a5b900f8ef1a40e2493f25e3d9c49b):
actual TLS/OAuth/keyring/profile proof, host-observed central placement, original
grant/connection/packet claim, post-claim Go policy/funding/secret and canonical
host/account/repository checks, finite local worker/MCP artifact/result, physical
retirement, exact host claim retirement and coordinator settlement. Three distinct
claim POSTs (including the earlier lost-reply case), one completion-note POST;
lookup/reopen never dispatches again. All native/backend/PG/keyring/bus owners
joined. Source patch `controller-qualified9.patch` SHA256
80646288725c0332f949d0aa51c0d986bd2b128323c82a14679f7a05d422b16e;
`controller-bindings1.log` separately verifies Go/Rust v5/v6 task captures and
historical/missing-authority refusal. No paid inference or installed proof.

Central placement is observed, never selected locally; native Fountain dispatch
requires a separately captured execution grant. Claim capture no longer consumes
the worker intent. Retirement recovery waits for terminal proof without blocking
live inspection; its owned watcher joins on an independent executor. Existing
stashes 04ed6c66cc8a6c4a3c091a8f1d1523ee66497095, aca7e2563ec8d64d1156b371a1a43e8d89ed6615
and685e1e4480fb63a91744607d4839b08e5e589356 remain. Earlier native-worker checks1–8
remain failed evidence: central-placement gap, stale build/blocked fixture calls,
isolated user-manager environment, live terminal-read refusal, async watcher-drop
panic and fixture settlement ordering. Their original operations/receipts remain;
no uncertain old launch was retried. `q19-authority/native-withdraw-connected10.log`
now also passes actual central placement withdrawal after the finite native worker
publishes its MCP artifact: the existing watcher cancels its process, joins worker/
root retirement and retires the exact host claim. Go adopts the original cancelled
outcome and immutable stop-based source charge without replay. The existing check
uses one fresh claim (three claim POSTs total including its two connector cases);
the completion note still sends once. All owned backend/PG/keyring/bus processes
joined. This is a controlled-worker qualification, not paid inference, provider
source custody or installed delivery. Next: real Fountain source/read/product
adapter and preparation grants, then expiry/competing-controller
and retained full-journey qualification. A declared source bundle in check9 does
not establish provider-source custody or Q19/Q21/Q22/Q23/Q27 completion.

Host-source continuation: canonical Fountain27ea15b26ecd7c717f9f1837cc61f81af4c6fb29
extracts its existing bounded Git reader into one service used by callbacks and
the enrolled desktop source endpoint. Current code permission/account/enrollment
is checked before and after I/O; issue-only access remains excluded. Factory's
Rust connector validates exact repository/commit, selected files/writers and
decoded bounds while retaining native credential custody. The existing worker
check now imports this actual host bundle, preserving explicit declared setup/
policy/funding. `native-source-connected11.log` passes normal completion and
`native-source-withdraw-connected12.log` passes live central withdrawal plus
original-source accounting. The latter also passes host invalid-path/foreign
selector, withdrawn enrollment and missing-proof refusal. All owned check
processes joined; no model calls or repeated uncertain sends. Exact source
capture `native-source12-owned.patch` SHA256
3d04edae79a7e3dadb550466bf38aec4fd0315622c18c4bf0ddb6b8c3e04052c.
This replaces the declared source limitation of checks9/10 only; shared product
selection, real preparation-grant admission, publication/intake/external adoption
and installed Fountain journeys remain unfinished.

Standing-preparation correction (2026-11-10): saved setup decisions previously
passed admission after the local workspace permission was withdrawn. Admission
now reuses the existing transactional native decision check for current placement,
generation/profile and environment grant. Disposable installed-host check
`q25-current9/standing30-before.log` reproduces the refusal gap before native
staging; `standing30-after.log` passes withdrawal refusal with no native job or
inference. `standing30-positive.log` passes actual authorized native setup/check,
exact inputs/replay/retirement and joined pending-preparer Quit. All check owners
joined. This corrects local standing authority; Fountain's separate captured
host preparation grant and lifetime integration remain required.

**Current native claim recovery (2026-11-09):** canonical Fountain
`b8790bcbe1a5b900f8ef1a40e2493f25e3d9c49b` adds authenticated read-only
execution-claim lookup through the existing profile-proof/operation-grant owner.
It returns acquired=false, preserves original scope after expiry/withdrawal and
new OAuth consent, and refuses absent/foreign history without resubmission.
Factory's Rust connector retains exact claim/retirement requests in the existing
private command capture before I/O; only an original successful reserve reply
can acquire a launch. Concurrent callers, lost replies and reopen use GET only.
`q19-authority/native-claim-connected1.log` passes actual OAuth/TLS/PostgreSQL/
native proof/keyring, first acquire, changed-capture refusal, lookup absence while
send is paused, lost reply without acquired authority, reopen, exact no-start
retirement/replay and reconnected original history. Exactly two claim POSTs for
two distinct claims; the existing completion note remains exactly one send.
`claim-lookup-host1.log` and the same defining native check cover host scope,
expiry, placement withdrawal, revocation/re-login and foreign-grant refusal.
Captured-controller recovery also passes `native-claim-connected3.log`: the native
owner loads the original connection/application/enrollment/account/repository
and immutable grant request from its existing private authorization capture,
then performs only GET. It does not create an enrollment or select another source.
New reserve admission requires the host activity fact and the explicit named
execution capability; all current named operations share the host code-write gate.
All owned PG/keyring/bus checks joined. Manifest/no-start values in this connector
check are declared; no worker launched or inference occurred. This qualifies the
connector boundary, not the full Q19 worker/controller journey. Next product
integration is binding the existing captured controller manifest into native
launch/observation/retirement, with host withdrawal stopping its exact worker;
ordinary Fountain reads/shared bindings and full delivery still remain.

Current capture continuation: Factory `c4e328232e6db140b1b72218c34720aa2fd7c9c3`,
Fountain `d09c7cbb009136fd0f53b19971d47bdab21dc6ca`, SodaOS
`893b2c2a52a907909f57cec210a75927f115ee1f`. Explicit grant selection preserves
the captured policy revision and concurrent human changes. Admissions bind the
exact task/source/model/runtime digest. The appliance claims once, rechecks local
policy/funding after claim I/O and requires native stop plus sealed custody before
retirement; absent lookup never permits a second launch. The existing private
SDK/API journey passes in `q19-authority/consumer-check8.log`; it declares no native
dispatch and qualifies metadata/permission/fencing and policy CAS only. Shared
production DOM/typecheck/build and engine boundaries pass (`capture-shared-ui-*`,
`capture-types-final.log`, `capture-boundaries-final.log`). Actual PostgreSQL
packet/retry/native-preflight and consumer checks pass in
`q28-migrate/retained98/{dispatch-check5,consumer-check7,current4}.log`. Native and
appliance builds pass. Full real worker/competing-controller and installed
qualification remain outstanding; the desktop external-claim bridge remains
explicitly unavailable. No model or uncertain original send was replayed.

**INCOMPLETE — desktop controller slice verified (2026-11-09).** Canonical
Fountain `60844fe6b48972f9417d08222c5b96945cb5590b` and Factory
`b043431bbfad322a651fe8c4f538d1b06a5718fc` add central repository placement,
finite separate OAuth operation grants, existing effect-journal integration and
native/shared controller commands. Read enrollment grants no control. Separate
public read/control applications preserve both credentials and connection captures.

Retained checks under `/home/vince/Projects/q19-authority`: `host-check6.log`
passes actual OAuth/PostgreSQL selection and exact replay/refusal, competing
desktop refusal, journaled comment/replay, claim/retirement gates, finite expiry,
operator withdrawal, provider-side revocation, re-login history lookup and
old-grant dispatch refusal. `host-native4.log` passes actual TLS/native proof,
save-before-send, lost initial selection reply/reopen/exact adoption, finite
grant/withdrawal/retirement and separate read/control credential preservation.
The native check uses host-exchanged fixture tokens; it checks control consent
discovery/URL, not native control code exchange. Later host revocation/configuration
changes are qualified by `host-check6.log`. `ui-check2.log` qualifies the production
shared component's saved command/remount/receipt/unknown-text behavior with DOM;
`native-controller-build3.log`, `ui-typecheck5.log`, `ui-build5.log` and
`boundaries3.log` pass. Claims in this probe do not launch workers or infer.
The failed revocation check's nil-grant panic is fixed; its original receipts and
stopped database remain in `failed-check4-receipts.json` and `failed-check4-pgdata`.
All owned PG/native/keyring/bus checks joined; no uncertain new effect remains.

Native effect continuation: Factory `92c350927eafd5ffaed776e2cac635e0cd2e89e0`
and Fountain check `c26c897fcc5ebc88df9dc4b44b81db47687ea4a2` qualify the typed
native completion-note connector through the existing host journal.
`host-native5.log` passes an actual committed note, lookup absence while the
original send is paused, deliberately lost write reply/adoption, exact receipt
after native reopen and **one** counted effect submission. Native intents and
terminal receipts remain in `native4/profile/fountain-operations`; original
deadline, profile/account/source/grant and command identity are preserved.
This also runs the host revocation/configuration/expiry cases above; no worker
or paid inference is claimed. The canonical SodaOS consumer at
`e931481ab52922f20c9e21b4f512be3537fbc369` builds against the current local
Factory/SDK owners (`soda-consumer-build.log`); it has no new edits or installed
qualification. All owned checks joined.
Factory `1038cc010b21f7882bd8fbb34a06c76fa19b2b29` adds explicit read-only
history recovery after local credential withdrawal/reconnect. `host-native6.log`
passes with one counted effect submission: a new connection cannot rebind the
old submit capture, but reads the original grant/receipt through the original
profile proof. Original intent bytes, source connection, deadline and backed-up
receipt stay exact; this is local reconnect with the fixture OAuth token, while
actual provider revocation/re-login remains qualified by the host cases.

Appliance selection continuation: Fountain `7be4d331b5` / `ff3235bfb8`,
SodaOS `76bfb462` / `a44aed11` and Factory `4d652ee` connect live human SDK
admission, the canonical Factory API and shared settings/controller. The host
derives runtime identity from the admitted installation; background admission
cannot select it. `controller-callback1.log` passes the real SDK process/socket,
native admin-to-reader loss and capability/method refusal (fixture session).
`replay-check1.log` adopts the exact pre-refactor expired desktop command with
unchanged operation, placement and receipt, without dispatch. `consumer-check3.log`
passes actual native login and canonical Soda bridge/Forge/Factory binaries with
PostgreSQL: canonical repository mapping, selection/exact replay, hidden-repository
and stale-session refusal, withdrawal and retirement. This exposed and fixed the
extension route allowlist omission. `ui-appliance-check1.log`, shared UI build and
consumer Go/TypeScript checks pass. Original databases and failed attempts remain
preserved; all owned check processes joined. These are development/DOM checks,
not installed, worker, role-grant or full Q19 qualification.

Finite role authorization continuation: Fountain `5448668474`, SodaOS
`61c13caa` and Factory `3b662b5` add explicit enrolled actor/token selection in
the shared settings, finite host grants and atomic human-attributed journal
receipts. `execution.launch` requires its own administrator-enrolled binding;
an unrelated operation binding cannot authorize a worker. `consumer-check5.log`
passes the canonical live service journey with actual PostgreSQL token/binding
checks: note-only execution denial, refused-grant rollback, explicit execution
binding admission, exact replay, withdrawal refusal and original inactive grant
adoption after token deletion. `role-ui-check2.log` passes explicit actor choice
and exact scoped command/deadline retention after lost reply/remount. TypeScript,
production shared UI and affected Go builds pass (`role-*` artifacts under the
same retained root). All owned processes joined. No worker was launched, no
model/provider call was made, and dispatch capture remains unconnected.

Remaining: captured consumer execution authority and actual competing
appliance/desktop dispatch; worker launch/retirement bound to the host claim;
current role/permission and in-flight races; native control code exchange;
canonical host/shared-view consumer integration and the full ordinary journey.
The legacy signed Factory intake callback refuses when central authority is
configured until its Q22 successor is admitted. No installed or full Q19 closure
is claimed. **Next executable action:** connect separately bound appliance role
grants and captured central controller/claim admission before existing dispatch;
reuse these journals and preserve unresolved original work. No GitHub or Q24
appliance dependency prevents that source/integration work.

```text
Execute through Q19 — Fountain placement and authenticated operations. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q19 despite the document's historical paused snapshot; it does not authorize work beyond Q19 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q18 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q19. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q19:
Finish centrally coordinated Fountain runtime placement/generation, exact enrollment/profile/repository binding, revocable privileged operation grants, operation journals/lookups and the real desktop/shared-view integration. Prove current permission, expiry/withdrawal and competing appliance/desktop controller refusal without duplicate dispatch or inferred callback authority. Extend the canonical Fountain host/SDK and actual owning Forge integration; keep host authority outside Factory's standalone engine closure. Complete the local-plus-remote placement requirement and ordinary gateway scope with exact cross-repository commits/evidence. Read enrollment alone never grants execution or publication.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q19, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q19, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q19; do not start Q20.
```

<a id="q20"></a>

### Q20 — Fountain issue-only collaborator capability

**COMPLETE within ordinary host scope (2026-11-09).** Canonical Fountain
`023ac21efabd8bfc8cfd7a180a20e4ef94d9a0a6` and
`7dd258c6d18c6c250a5226bc8fc80f4994312421`, SodaOS
`af73c91d283deeadcf67f0b4a44a3de2610671a2`, Factory shared-owner baseline
`55c5adc91980dd7ea8bcd6b13b2a32e3e85fa8a7` qualify the separately declared
`native.repository.issues.read` capability and issue-permission repository page.
Issue-only action facts permit issue operations and keep PR/check facts denied;
code Pull and execution CodeWrite remain false. Existing code-reader behavior
keeps its original path. No GitHub or appliance prerequisite was used.

Defining retained check `q19-authority/q20-live14.log` passes the existing
`TestSodaExtensionLiveBridge` against actual PostgreSQL18.6, native human login,
private SDK, canonical Soda/Factory services and real TLS browser requests.
Org17/repo24/user2 has a present code unit and an actual nonempty Git repository,
issue-write authority and no code-read permission. It proves original issue
creation/read, title-only edit preserving Markdown, comment and exact replay,
close/reopen, lock/unlock, account/session and issue-team withdrawal refusal,
restoration and unchanged code/execution permission. PR reads remain unavailable
(HTTP503 without data), action facts deny PR/check access, and native code
navigation refuses disclosure. No runtime/background capability, grant, worker
or inference is introduced. Original team units are restored.

Production shared browser modules built with the canonical Soda asset builder
and hash-verified locked terminal assets (`q20-ui-build1.log`). Actual keyboard
creation, automatic canonical issue navigation, comment and reload preserve full
Markdown in `q20-live14/a/issue-only-browser.png`; the browser and all native/
backend/PostgreSQL owners joined. Earlier failed fixture/socket/browser checks
remain retained; socket failures preceded user writes. API-only defining check
`q20-live5.log` and native `q20-callback-check2.log` remain scoped evidence.
No installed desktop/appliance claim: native desktop issue-only enrollment and
installed parity remain Q27/Q29, with actual appliance qualification in Q24.
Those consumer requirements keep broad security D5 open. Next ready host work:
Q21 candidate transfer/publication through exact admitted Q19 grants; it requires
native candidate custody, current controller and code-write authority, not this
issue-only capability or GitHub completion.


```text
Execute through Q20 — Fountain issue-only collaborator capability. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q20 despite the document's historical paused snapshot; it does not authorize work beyond Q20 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q19 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q20. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q20:
Finish the separately authorized Fountain host capability needed for genuine issue-only collaboration without code-unit read. Bind the supported issue-only reads/writes and shared UI to current exact account/repository grants; prove denial outside that scope and unchanged code/execution permissions on the actual host. Preserve existing code-reader behavior. If the required host authorization/capability or real authorized fixture is unavailable, stop with its exact blocker; do not claim parity from code-reader fixtures or silently broaden the grant. Keep implementation in its canonical host/integration owners.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q20, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q20, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q20; do not start Q21.
```

<a id="q21"></a>

### Q21 — Fountain candidate transfer and conditional publication

**INCOMPLETE — implementation-only, unverified (2026-11-10).**
`lib/desktop-runtime/src/fountain_provider/publication.rs` now requires host
completion `complete` before translating a `not_committed` publication into a
definitive native no-send result. Partial-transfer cleanup or retirement that
still needs intervention remains indeterminate; both original send fences,
captured authority/deadlines and lookup-only recovery remain unchanged.
The later actual worker→candidate→transfer→PR3 evidence is retained in Q27's
`fountain-installed58` record; earlier declared candidates below retain their
original scope. No tests, builds, applications, provider effects, inference or
commits ran for this source-only change. Owned edits are that Rust file and the
existing task/decision records, alongside the preserved Q15/Q16/Q19 edits.
Full Q21 qualification remains open, including interrupted/partial transfer,
expiry/withdrawal and restart at the relevant revisions. When execution resumes,
recover original operations first and exercise the existing conditional-publication
journey with unfinished host cleanup; never resend an uncertain transfer or infer
no-send from lookup absence. No process retirement is claimed. Q17 remains queued.

The same original-operation journal now also carries native COMMENT reviews.
Canonical Fountain `e61341b76f` and `q19-authority/product48d-connected.log`
pass changed-file transfer→PR→same-account COMMENT, each original reply lost,
one send per phase, exact receipt adoption/replay, shared Go review list/detail,
native restart and central withdrawal. Review command
`76a70fca44695e2b6a8cb4dab34b7c8e` committed review23/comment2100 on PR8/id13/
issue27, actor2, head4af055f93698f7d639bc002b5ad17904777221f6 and
base/merge-base65f1bf27bc3bf70f64657658635e66094edbcb4d. Original full receipts
remain in `product48d-native/publication-*-reply.*`; all owners joined. Host
model/parser/SDK existing checks pass (`product48-model-contracts.log`,
`product48b-host-contracts.log`, `product48-sdk-contract.log`). Native authority
and original grant deadlines stay captured; personal-account reviews cannot vote.
Candidate/run/verdict remain declared fixture inputs: no inference, actual worker
candidate export, CI, merge or installed full-delivery closure is claimed.
Earlier48 passed publication/review;48b preserved those effects and read HTTP200
but its detail assertion expected a collection instead of the endpoint's single
object.48c failed before host effects on a fixture binary path. Those original
roots/receipts remain intact;48d uses fresh commands, never resends old ones.

**Current PR increment verified (2026-11-10); full Q21 remains INCOMPLETE.**
The same native operation journal now creates same-repository Fountain PRs with
captured source connection/grant, bounded original deadline, exact head/base
pins and title/body intent. Host atomic creation receipts supply original PR,
issue and author identities; recovery never substitutes current target state or
renews policy authority. Unknown owner metadata stays unknown. Fork publication
and unsupported effects remain unavailable; GitHub wire defaults are preserved.
`q19-authority/product46-connected.log` passes real Go/native pack transfer and
PR creation, both original replies deliberately lost, exact receipt/link adoption,
command replay, two-role preparation/finite worker, native restart and central
withdrawal with exactly one receive and one PR-create send. Canonical host
product source remainsffe374e9e0bb; fixture
`66263eeb19a07ccbe494b9a7a793fe6e1e8e0d73` retains the changed-file candidate.
Branch command `e1304f6d6fec3ddb12b49c408cca7378` publishes
`ac21b5c947e0e2bb70182d0dfa5af27c532f174d` against
`65f1bf27bc3bf70f64657658635e66094edbcb4d`. PR command
`917067a10441f4797dc1b4daf3cf84fa`, host intent digest
`bf63fd7f9916e7a67cad7f799023662de6b0b4bc0f055cba8e6fb1bbbff00d18`,
creates PR8/id13/issue27, actor2, original grant123456789abcdef0123456789abcdefa.
Owners joined; no models. The candidate/run are still declared fixture inputs,
separate from the real finite worker. Next integrate actual native worker
candidate export, remaining transfer/expiry/withdrawal races and independent
review/check/merge; installed full delivery remains Q27.

**Verified native publication increment (2026-11-10); Q21 remains INCOMPLETE.**
Rust transfers the digest-checked retained bundle through the existing public
host conditional receive, using the original locally captured operation grant,
account/profile/enrollment, command, deadline and exact branch/comparison tuple.
Registration and receive each have a retained send fence. Native/Go recovery
adopts the exact host journal; absence never permits another send. Historical
lookup retains its original connection/grant rather than selecting current policy.
The Go publication path captures this authority and verifies the causal receipt;
GitHub captures and receipt conditions keep their existing wire meaning.

`q19-authority/product45f-connected.log` passes actual Go publication → Rust
bundle validation/transfer → public host registration/conditional Git hooks,
deliberately lost receive reply, exact receipt adoption and original command
replay, preparation/finite-worker retirement, native reopen and central withdrawal
with no receive replay. Host source is canonical
`ffe374e9e0bb74fa20739d7a9ef11635034c6e55`; retained fixture owner is
`694f82489ca1fd92f551d5e39ab6ef13ec7194c0`. Original command
`19eb685a7b72b4b35b5e82f01295ea6b` publishes candidate
`6aae2193a05eed1062b3bd2ff6cb8171beedf5d6` against base
`65f1bf27bc3bf70f64657658635e66094edbcb4d`, actor2, exact grant
`123456789abcdef0123456789abcdefa`; host intent digest is
`b795959478a047baeff14e6a50d405c63087f7102b36a9080b3ddafe6d7298f0`.
All owners joined, no inference. This candidate/run completion is a declared
fixture, separately from the actual finite worker; it is not the complete
native worker→candidate→PR or installed journey.

Earlier45e really committed command `45385ca7c77f5c300617a59a8acced51` before
fixture policy restoration failed CAS. Its original native/host receipt was
inspected, then `product45e-native/original-publication-recovery.log` reopens the
original product store, adopts that same receipt and completes only the known
remaining policy disable at its current revision, without provider I/O.
`original-effects-preserved.log` verifies every original effect file unchanged;
recovery PG joined. Nothing was resent to replace this result. Remaining work:
native PR creation and actual worker candidate export into this path, partial
transfer/expiry/withdrawal races, full review/check/merge and installed journeys.
The next product action is PR creation through the same admitted host journal.

**INCOMPLETE — active Q21 recovery (2026-11-09).** Host source
`b44c7f53310021c91d797b205649da927f6ee50c` (canonical Fountain) adds public
OAuth/native-proof conditional publication to the existing receive owner. It
requires the exact operation grant, original OAuth principal/profile proof,
current controller/code-write authority and original registered operation;
appliance admission cannot substitute or mix. The SDK owns
`X-Factory-Operation-Grant`. Existing receiver/reservation/hook/journal semantics
remain the defining effect owner; no second send is authorized by lookup absence.

`q19-authority/q21-host3.log` passes the existing real PostgreSQL
`TestNativeDesktopEnrollment/FiniteControllerAuthority` with current canonical
native binary/hooks and live private callback. Candidate
`d0d828bf4cb192b12f766bc655f83e9da66b4753`, base
`65f1bf27bc3bf70f64657658635e66094edbcb4d`, actor2, grant
`55555555555555555555555555555555`, operation `q21-public-grant-1`
and branch `refs/heads/q21-public-grant` have a committed/complete causal
host receipt. Wrong profile proof refuses before receive; exact replay409
reports already_committed. All host/PG owners joined. This local candidate was
declared by the check; it is not native worker-to-PR or installed evidence.
Original first attempt remains `not_committed/native_refused` in
`q21-host2/original-publish-outcome2.txt`; its fixture hooks used the old binary
and invalid absolute configuration path. It was not resent. The first shell
quoting failure preceded the check and its PG owner joined.

**Next executable action:** build the final SDK header alias, then integrate
Rust-owned digest-bound candidate capture/transfer and exact host-journal adoption
through this public operation grant. Wire publication/PR into the production
native port. Full native execution qualification needs Q19's actual authenticated
external-claim/native-worker bridge, not the Q19 status label; implement that
bridge before claiming the full journey. Partial upload, lost upload/write reply,
withdrawal/restart and native execution→candidate→PR remain required. No Q21
model or native worker has run. Factory baseline `e7171c9`, SodaOS
`af73c91d283deeadcf67f0b4a44a3de2610671a2` remain unchanged by this host slice;
no owned edit or native/VM process remains after its local commits. Q15's causal
merge and original unknown branch fence remain preserved; Q15–Q17/Q19/Q21–Q29
remain outstanding on their concrete inputs. Q24 alone lacks its replacement
appliance. Q30 final criteria and all broad security gates remain open.

```text
Execute through Q21 — Fountain candidate transfer and conditional publication. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q21 despite the document's historical paused snapshot; it does not authorize work beyond Q21 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q20 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q21. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q21:
Finish digest-bound native candidate transfer/staging and conditional Fountain branch/PR publication through admitted Q19 operations. Prove actual native execution -> candidate -> transfer -> PR, exact source/head/base/actor/grant receipts, retained operation lookup, lost upload/write replies, partial/interrupted transfer and restart/withdrawal recovery. Reuse the existing command journals and native custody; unknown sends remain fenced and lookup absence does not authorize a second send. No Factory-owned duplicate host gateway or provider framework.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q21, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q21, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q21; do not start Q22.
```

<a id="q22"></a>

### Q22 — Fountain automatic issue intake

**INCOMPLETE — implementation-only, unverified (2026-11-10).** Background
creation discovery, initial creator admission, acceptance evidence and dispatch
inputs now revalidate the original Fountain operation grant after provider I/O,
including its runtime, placement generation and original expiry. This check
cannot select a replacement grant and does not apply to historical receipt lookup.
New Fountain creation delivery IDs include the canonical host, avoiding collisions
between host-local issue IDs. The existing enqueue transaction preserves matching
queued creation identities and checks their original facts instead of forking work.
GitHub delivery IDs are unchanged. Owned source edits:
`pkg/factory/runtime/native_background.go`, `native_creation_discovery.go` and
`pkg/store/readiness_creations.go`, plus these existing task/decision records;
earlier Q15/Q16/Q19/Q21 edits remain preserved. No tests, builds, applications,
inference, remote effects or commits ran. Retained `fountain-installed58` work
and all original grants/charges/uncertain sends remain untouched; no current
process state or retirement is inferred. Full qualification remains open for
automatic review/correction/check/merge, controller withdrawal during I/O,
cross-host delivery collision, legacy queued-work recovery and exact charges.
When execution resumes, recover the retained operations and run these cases
through the existing connected intake/delivery owner without replaying inference
or uncertain sends. Q17 remains outstanding; Q24's appliance blocker is separate.

Shared delivery observations (2026-11-10): `q19-authority/product50-connected.log`
passes the existing actual-host native branch/PR/review/Actions/merge journey with
two additional ordinary inline comments. Complete native review opinions,
official/stale state and digest-checked thread bodies now reach Go's existing
delivery-material owner before merge. The shared API exposes issuer-bound Actions
statuses on the exact candidate and nonempty thread/member pagination after
merge, preserving both comment bodies verbatim. Required-rule enumeration remains
explicitly unknown; this display grants no merge authority. Thread mutation and
unproved original diff pairs remain unavailable; native recorded coordinates
are retained. Review/thread enumeration is bounded and refuses incomplete data.
Canonical Fountain's accompanying commit only extends its existing integration
fixture; host authority remains at `d1aff71b8aa275a4c0f0441b4878be28a9b62d22`.
Material: `product50-native/profile/native-delivery-material.json`; PR8/id13,
review23/24, thread2103 with members2103/2104; candidate/result
c8a1d8da65fae8d6ef7b509379153ce18d575072, old base
b7f28a175fb0ec93f5194b849a5079f810b9369d, original merge command
2e3a3cf7f97f7180607ad8324246ac76. All four effects retain lost-initial-reply
adoption and one send each; cancellation, restart/withdrawal, both preparations,
the separate finite worker and physical/host retirement pass. Every owner joined
(`product50-host/pg-stop.log`). Existing declared candidate/run/verdict inputs
remain explicit: this is no paid/full coordinator/intake/installed qualification.
Dependency validation of published Factory `7e1248b` is run42776020117; inspect
its final result before claiming release qualification. Clean production bundle
current38 from that source finished in `q25-package/current38-build.log` and is
not yet an installed/active-worker upgrade.

Connected native delivery increment (2026-11-10): canonical Fountain
`d1aff71b8a` and `q19-authority/product49g-connected.log` pass real native
branch→PR→COMMENT→Forgejo Actions→conditional fast-forward merge, original PR/
issue closure, causal receipt adoption/replay, cancellation, native restart and
central withdrawal. The existing actual finite worker and two preparations also
pass; their candidate/run/verdict inputs remain separate declared fixtures.
There is no paid inference or complete automatic/coordinator qualification.
The real v12.11.1 runner's task58 (`ci/tasks.json`) succeeded on
841c9a42d07bc2a27b4afc7b63164ec5613cb262; the source is bound as
`actions:Native CI / exact-candidate (pull_request)` to the host's built-in
Actions actor-2. Ordinary actor statuses receive distinct source keys. Shared
policy offers only the host-enabled fast-forward method. Captured host revision
and exact checks fence late CI/review changes; original deadlines never extend.
Merge command b1379be0a307cf2619a67eef251aaa17, intent
4e33eab1494c18e522a6c6d45e1817778b05fed670977d34989e08a3624e03e9,
PR8/id13, native actor2, old7b0faebf2eeab5bb259c193087a17c6648e82074 and
result841c9a42d07bc2a27b4afc7b63164ec5613cb262 remain in the original host
receipt. `profile/native-merge.json` retains original effect/result before
completion reads and confirms original closing occurrence14. All four replies
were lost; each phase sent once and every owner joined. CI starts after the
committed fixture review, using normal runner registration and job execution.
Earlier49/49b review refusals,49c's lost selected fixture bindings,49d's committed
merge with an unresolved fixture dependency, and49f's committed merge during
derived-closure readback remain preserved.49e's review
f017525f77fd27f3aec3fa1a6811ec7a remains **unknown and fenced**, with its original
native intent/capture and generic host refusal; it was never resent or declared
not-sent. The dependency was completed by the normal issue API in fresh49g,
and completion retries only reads. Full paid planning/Builder/review/correction,
actual worker candidate export, next-Builder preparation, automatic intake,
external adoption and installed qualification remain outstanding.

**Verified input increment (2026-11-10); full Q22 remains INCOMPLETE.**
The enrolled public snapshot endpoint reuses native history/visibility/permission
ownership under actual OAuth scopes and profile proof. Canonical Fountain
`ffe374e9e0bb74fa20739d7a9ef11635034c6e55` retains new issue creation history
in its creation transaction; legacy rows are not backfilled. The Rust connector
validates original provenance, exact body/title/comment versions, lifecycle and
dependency occurrences, scoped dependency locators, target ref and current
creator write permission before existing Go acceptance selection.
`q19-authority/product44e-connected.log` passes actual API-created issue/comment/
dependency reads and the shared Go acceptance preview, another-creator refusal,
then privileged two-role preparation, finite worker and retirement/reopen.
All owners joined; no inference or automatic dispatch. Earlier44b–44d failed
checks and their partial fixture writes remain retained. Native publication,
automatic acceptance/dispatch and full review/check/merge remain required;
this increment does not establish installed or full delivery qualification.

Outstanding. Full automatic Fountain delivery requires host issue provenance/policy, admitted operations, native execution and review/check/merge. Its implementation and ordinary admission checks do not depend on Q15 or Q23.

```text
Execute through Q22 — Fountain automatic issue intake. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q22 despite the document's historical paused snapshot; it does not authorize work beyond Q22 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q21 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q22. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q22:
Finish eligible Fountain issue-change intake on the selected admitted runtime through actual work, publication, independent review/correction, real checks and allowed merge. Prove explicit policy/source consent, no duplicate appliance/desktop dispatch, no recursion or unauthorized spend, grant/placement withdrawal, exact source accounting and retained automatic recovery. Use current native authority and canonical host operations rather than adopting private session callbacks as desktop authority.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q22, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q22, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q22; do not start Q23.
```

<a id="q23"></a>

### Q23 — Fountain external PR adoption

The active Q17 source implementation above is shared with Fountain's native
connector and existing Q19 controller/preparation grants. Its same-repository,
real-plan and single-source limitations apply here as well. Current public
issue-only enrollment cannot select PR/code/controller operations. The original
Fountain correction intent encodings and uncertain review remain retained;
connected, restart and installed qualification remain open.

**INCOMPLETE — implementation-only, unverified (2026-11-10).** New Fountain
correction captures carry the exact PR number, native PR/issue IDs and immutable
author, in addition to the existing head/base/source/grant tuple. Rust sends this
binding to the existing conditional receive owner; canonical Fountain checks it
at launch, prepared-ref admission and restart recovery. Native receipt adoption
checks the same PR/issue IDs. Historical captures remain unchanged; a delayed
first send cannot acquire missing correction authority. Old host/SDK correction
intents retain their original optional-ID encoding. Review and CI observations
also recheck their original admitted controller after provider I/O, reusing Q22's
owner. No execution, inference, remote effects, process inspection or commits ran.

Owned Factory edits: `pkg/factory/runtime/native_branch_transfer.go`,
`native_ref_publication.go`, `native_reviews.go`, `native_checks.go`,
`lib/desktop-runtime/src/github_provider/git_publish.rs`,
`lib/desktop-runtime/src/fountain_provider/publication.rs` and existing records.
Canonical Fountain edits: `sdk/publish.go` and
`services/nativeoperation/{publish_exact,guard,publish,admission,recovery}.go`.
Prior Q15/Q16/Q19/Q21/Q22 edits and all original operations/receipts are preserved;
no process retirement or installed revision is inferred.

Concrete remaining implementation prerequisite shared with Q17: an external PR
needs durable origin/admission and candidate preparation from its captured head.
The current workflow requires a completed Builder run and its own branch/PR
creation receipts; provider reads cannot substitute for those facts. Shared
external adoption and correction/review/check dispatch are therefore unfinished,
not enabled by this correction transport change. Fork execution remains
unavailable without exact explicit source authority; issue-only enrollment grants
none. Next implement that shared external-origin/preparation path and wire its
current-policy/funding/withdrawal admission into the existing workflow without
inventing publication receipts. Once execution resumes, recover retained work
before qualifying exact-head/base correction, stale/withdrawn refusal, duplicate
adoption, restart and real review/check progression. Hacking-like adversarial
checks remain reserved for a user-started Daybreak session.

Basic enrolled PR reads are implemented and verified (2026-11-10): Rust projects
bounded list/detail/conversation observations through the existing canonical Go
reads and shared UI, checking base repository identity and exact head/base OIDs.
Mergeability remains unknown; read access supplies no execution or publication.
`q19-authority/product35-connected.log` passes actual host list/detail/comments
and the existing finite worker/recovery journey, with all owners joined and no
models. Installed evidence and exact current35 inputs are in Q27. Full adoption,
current privileged policy/launch binding, correction/review/check progression,
withdrawal and restart remain unfinished; this increment does not close Q23.

Outstanding. External Fountain PR adoption needs exact current host/fork/head/base authority and working review/correction/check phases. It does not require automatic own-issue intake to finish first.

```text
Execute through Q23 — Fountain external PR adoption. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q23 despite the document's historical paused snapshot; it does not authorize work beyond Q23 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q22 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q23. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q23:
Finish eligible external Fountain PR update/review/check adoption with exact head/base and current host/fork execution authority. Replace ignored-PR behavior for this provider and prove actual correction/review/check progression, stale/withdrawn refusal, no duplicate/recursive dispatch and retained restart. Preserve issue-only capability boundaries and existing native ownership/recovery semantics. Scope hacking-like adversarial checks separately without bypassing mandatory ordinary admission.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q23, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q23, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q23; do not start Q24.
```

<a id="q24"></a>

### Q24 — Installed Fountain appliance/Forge journey

BLOCKED for the actual installed appliance journey and shared Project stop/start: the owner confirmed on 2026-11-09 that no replacement appliance exists yet. The retired `soda` target remains forbidden. This does not block Q25 or unrelated host/desktop implementation. Reconsider when a current authorized installation becomes available.

```text
Execute through Q24 — Installed Fountain appliance/Forge journey. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q24 despite the document's historical paused snapshot; it does not authorize work beyond Q24 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q23 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q24. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q24:
This includes the owner-deferred shared Project stop/start check: actual admitted workers, current authority, dispatch withdrawal, maintenance hold, service stop, retirement/accounting and verified restart. The old soda appliance is retired. If no current authorized appliance is available, record BLOCKED here; do not contact the retired target, manufacture installed evidence or skip to Q25.

Build/install using the actual owning Fountain extension/appliance tooling and run its complete issue-to-PR/review/correction/external-adoption journey with shared UI and retained execution. Verify the canonical host and consumer repository roots before edits; use /home/vince/Projects/forgejo-ext for Fountain source and preserve existing gateway/ownership commits. Prove current policy options, selected-repository navigation, real user inputs, withdrawal and restart on the installed host. Do not impose a Linux desktop package prerequisite. Record exact host/consumer/Factory commits; component fixtures are not appliance qualification.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q24, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q24, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q24; do not start Q25.
```

<a id="q25"></a>

### Q25 — Fresh Linux distribution and installers

**Current request PENDING:** the latest Q25 instruction explicitly requires the
Q24 appliance prerequisite, whose existing blocker remains unresolved. Earlier
package/installer evidence below retains its recorded scope; it does not close
this request or qualify the current unverified edits. No new build, installation,
check, provider effect or commit ran. Resume when a current authorized appliance
is available and that prerequisite is satisfied.

**COMPLETE — Linux x86_64 package/installer qualification (2026-11-09).** Independent of the
missing Q24 appliance. Fresh official selection in
`q25-package/tools-current8.json` remains Go1.27.3/Rust1.99.1/Bun1.4.4/
PostgreSQL18.6. `direct-cargo-current8.json` verifies all24 directly pinned
workspace crates unchanged. New frontend releases are oxfmt0.78.0,
oxlint1.93.0 and Vite8.3.7. Go's reachable graph updates x/sys0.50.0,
x/sync0.25.0 and x/oauth2 0.38.0; the six other old upstream graph entries
reported by discovery are absent from the compiled backend module inventory
`dependency-go-runtime8.txt`. No unused dependency was introduced to change
that graph. Existing binaries, bundles and captured active-run executables stay.

TypeScript and defining engine/SDK boundaries pass (`dependency-types-check8.log`,
`dependency-boundaries-check8b.log`). Go packages passed except MCP's sandbox
socket refusal; the same affected real HTTP check passes with local socket
permission in `dependency-go-mcp8.log`. Real PostgreSQL merge/command/closed
custody/publication checks pass in `dependency-store-check8.log`, using private
ephemeral databases and joined fixture owner. Source changes are only package/
lock and Go module/sum updates plus this evidence record. The first Cargo
metadata scan included upstream development dependencies; its failed log stays,
and the corrected workspace-only scan is the defining result.

Inputs are committed in `f9bfdd8034ef35b5e5574c92261d1080c0b9f2c9`.
Its clean production `stage-current8` built with inventory SHA256
`e6cf0a1b6cb55a9ec4f7eff031152840f9c3ae41e29b0fae342d88c263e89f5e`.
All seven execution helpers match current5 byte-for-byte; both installer scripts
also match. Actual Debian fresh-prefix/repeat installation, root helpers and
original profile/encrypted-keyring equality pass in
`current8-debian/install-check.log`. Actual installed executable and production
Ready/Muse current acquisition render in `loaded.png`, with zero runs/commands.
The installed check found a real first-open schema bug: current code wrote marker95
from the literal genesis DDL. This stage is retained but is not a qualified fresh
release. `keyboard-quit.log` proves real keyboard Quit, joined backend/PG and
original-state preservation. Its observed format95 profile remains untouched.

Genesis now derives its marker from the current schema constant, covering future
format changes. Existing real PG `schema-genesis-check9.log` proves the first
open of empty hosted and standalone stores before any reopen/template clone,
correct scope flags, current/known-prior reopen and unknown constraint refusal.
The owned source edit is schema.go plus its existing integration check, the
runtime-prerequisite guide and this record; no historical marker was hand-edited.

Two owned KVM recipients remain: current8-debian (app/PG joined) and
current8-rocky-clean (pristine official Rocky base, runtime prerequisites).
The current8-rocky overlay correctly refused replacing older execution helpers
and preserved all their bytes, then shut down normally
(`service-refusal-check.log`); its original disk stays read-only backing.
Rocky's clean bootstrap lacked EPEL and could not find WebKitGTK4.1. Official
stable EPEL supplies that runtime; actual declared runtime installation is in
`current8-rocky-clean/runtime-prerequisites.log`, with no developer/container
packages. No appliance is used. Original Debian/Rocky disks/profiles remain.

**Current qualification:** clean source
`d167b557a49cf7b772c7337697f377c350ee001c`, including the genesis fix, produced
`stage-current9` with 2,495 inventory entries; inventory SHA256
`4faa35c0b724d040b492a130a3ee0b29486316c1c6cdf8466bcc327b77824d57`.
Both actual disposable Debian13.7/systemd257 and pristine Rocky10.2/systemd257
recipients passed fresh-prefix/repeat installation, exact root-owned helpers,
active broker and absence of Go/Rust/C/Bun/Node/container tools. True first open
is format100 with zero runs/commands on each; actual installed app/backend bytes
match the selected bundle. Production Ready acquired/verified the current Muse
without inference. Evidence under `q25-package/current8-debian` and
`current8-rocky-clean`: `current9-install.log`, `current9-first-open.log`,
`current9-reopen.log`, `current9-loaded.png` and retained GUI receipts.

Debian `current9-lifecycle.log` and Rocky `current9-lifecycle3.log` prove real
keyboard Close, restoration by a second installed launch with the same owners,
keyboard Quit and externally verified app/backend/PG joining. Rocky
`current9-capabilities.log` proves actual private PID/mount/network/IPC
namespaces and resource unit; prior identical-helper Debian proof is reused.
Stopping the actual unused guest broker socket preserves browsing with execution
unavailable (`current9-degraded.png`); restoring it and the real Retry execution
control return Ready (`current9-retried.png`). Original profile/encrypted-keyring
hashes remain equal. Failed fixture assertions stay: the first Rocky window list
included hidden windows; the second tried joining its parent app from the input
child. Corrected external joining passed. No product failure is inferred from
those harness errors.

Current app installer bytes exactly match `q28-upgrade/installer3.sha256` and
its passing interrupted-copy/publication, locks, unknown/human-file and checksum
refusal checks. Current execution installer changes since
`execution-recovery.log` are solely platform preflight before state/effects;
its existing partial-publication recovery body is unchanged. Reuse that recovery,
actual missing-Git/platform refusal and current installed success; no repeated
interruption or paid work is needed. Old Rocky helpers correctly refuse replacement
unchanged (upgrade handling remains Q28). This closes the selected Linux x86_64
single-user systemd package scope; it grants no support to other OS/CPU targets,
no installed provider-journey completion and no release/update-job publication.
Rocky app/PG/GUI are joined and the clean guest is powered off; disks stay.

**Current continuation:** Q26's exact-prior current10 update and joined installed
checks are recorded in its section. Q19's native claim connector is verified;
its actual worker integration remains the next independent product work. The
original unknown Q15 publication stays fenced and every outstanding request
keeps its own evidence/dependencies. Q24 still lacks a replacement appliance.

Current continuation (2026-11-09): `stage-current4` from clean
`3235d3e83a4f07632b6453c0a63c66da84e06eaa` passes actual Debian 13.7 x86_64
installation/repeat, root-owned helpers and active broker socket, actual private
namespaces/resource unit, production Ready, real keyboard Close/Quit,
second-launch restoration and original-profile reboot/reopen. The current
installer scripts match the retained Q28 interruption/recovery and Rocky
platform-check bytes. Evidence is in `q25-package/debian-recipient`:
`install-check1.log` (installation passed; its shell-expansion assertion failed),
`capabilities-final.log` (corrected assertion passed), `keyboard-result.log`,
`restart-session.log`, `reopen-inspect.log`, `retained-counts.log` (0 runs/commands),
`final-check.log`, `shutdown.log` and `gui-evidence.tar.gz`. Root screenshot
repaint was corrected by window capture; no product renderer defect was inferred.
The direct psql probe needed the bundled library path, then passed. Actual acquired
Muse is 1.4.14-R7309.1, 414927192 bytes, SHA256
`0809aac7cb58d18f5022b6d05e02aa1974683c0ec430e5f04d25b60ed17de2da`.
This VM is powered off and joined; its original profile/overlay remain intact.
Official Debian TLS image/SHA512 verified; its current directory offers no signature.

Full dependency discovery then found seven newer eligible Rust resolutions and
Go YAML 3.0.6. Factory `ce47b02c6ab16a5c85c6a46cbaf1c4d883bbfe23` updates them;
Go checks and all-feature Rust compile pass (`dependency-*-check.log`). Official
metadata confirms all 24 directly pinned Rust crates and Bun packages current;
older transitive versions remain exact current upstream GTK/Tauri constraints.
Go analyzer remains official stable 0.52.0. `stage-current5` builds with current
Go 1.27.3/Bun 1.4.4/Rust 1.99.1/PostgreSQL 18.6 (`build-current5.log`). Its only
uncommitted build input was this task record, retained as
`build-current5-source-docs.patch`, SHA256
`d8abfbb053ec74ba8a46923c4d117a41fcacf8a9bd3bf25dffe929096e2dd64e`.
All seven changed helpers were then qualified in the second fresh Debian 13.7
recipient: `q25-package/debian-current5/{install-check,window-check,lifecycle-check}.log`
pass actual install/repeat, root ownership/broker, private namespaces, production
Ready, keyboard Close/Quit, second-launch restoration and original-profile reopen.
The guest has no developer tools or container engine. Its installed stage-current5
bytes and original overlay/profile remain preserved. The subsequent Q26 login
check is recorded below; the guest is now powered off and all app/PG/VM processes
are joined. Broader supported-host/degraded execution and release gates remain.


INCOMPLETE — verified packaging checkpoint `957996876c042214a6adc09fb1652068a4337360`; broader host/degraded-execution qualification remains. Clean-source `stage-current3`
binds `d0d7b6b94b756478abd2e2a806d38af574d0817d` and passes actual installation,
same-bundle recovery, production UI Ready, original-profile reopen after reboot,
and joined app/PostgreSQL Quit in the clean Rocky 10.2 x86_64 KVM guest.
No Go/Rust/C/Bun/Node developer tools or container engine are installed there.
Evidence: `q25-package/recipient-vm/{install-current3.log,host-capabilities.log,restart.log,quit-check2.log,gui-evidence.tar.gz}`.
Root-owned installed helpers, enabled/active broker socket, systemd 257, CPU/memory/PID
limits and actual private namespaces passed. The installer now also refuses
pre-257 systemd, missing controllers and a missing/nonprivate selected-user runtime
directory before writing installation state; `platform-install-check.log` passes
on the actual supported guest. Its packages came from Rocky BaseOS/AppStream and
Fedora EPEL (WebKit), with CRB enabled. Both owned VM boots are powered off; overlays,
original failed cloud-init package attempt and observer capture race remain retained.
The keyboard event did not activate Quit in this guest; mouse Quit and joined
shutdown passed. Do not promote a focus screenshot or input-script message to a
successful keyboard journey. Earlier installed keyboard evidence retains its scope.
New clean-source release `stage-current2` binds engine
`72dadae8fcf4fc218b371b839b63cdf9e8b74ac9`;
`upstream-current2.json` rechecks official current Go/Bun/Rust metadata and the
packager rechecks official PostgreSQL stable before selecting the retained
checksummed inputs. `build-current2.log`, `recipient-install3.log` and the
[Q27 installed UI check](#q27) pass with developer tools/headers/source hidden.
A genuine clean systemd VM is retained in `q25-package/recipient-vm`;
its official Rocky 10.2 image checksum signature is authenticated by published
fingerprint `FC226859C0860BF0DDB95B085B106C736FEDFC85` using Sequoia (the
existing GnuPG could not parse its additional v6 key block). Existing guests,
including the retired stopped soda demo, are untouched. The genuine KVM guest used private localhost SSH port 22159, with
initial PID 966981, original verified backing
image and independent overlay/seed. `recipient-vm/missing-runtime.log` proves
actual root installation refuses absent `/usr/bin/git` before creating any
installation state or helper; the guest has no compiler or container engine.
The execution installer now checks its fixed Git/Bash/timeout runtime paths
before target writes. Full installed worker/provider journeys remain Q26/Q27.
Inspect the original VM process and cloud-init
journal before starting any new guest or repeating installation.

Historical retained packaging evidence:  `/home/vince/Projects/q25-package/stage-release` contains production UI, release native assets, Go 1.27.3, source-built PostgreSQL 18.6 and the complete compiled/runtime dependency notices/source inventory, with 2,499 SHA-256 entries. Engine source is `90bde70cbf78d3dddd34d725e220b6cf874dd33e`; `build-inputs.json` records the original dirty packaging paths and exact compiler/package inputs. Official Go/Bun archives and PostgreSQL source passed their published checksums; Rust 1.99.1 matches stable. Host package installation and PostgreSQL build completed; signed Rocky 10.2 runtime GTK/WebKit dependencies are present. `install-recovery.log` proves actual SIGKILL during copy, recovery after app publication, concurrent lock refusal, unchanged human/unknown files and corrupt-bundle refusal. `execution-recovery.log` proves hard interruption after first helper publication, exact manifest adoption, repeat install, changed service preservation and concurrent refusal. `execution-host.log` proves actual `/etc/systemd/system` installation for vince/UID 1000, enabled/active broker socket and repeated installation; these installed services remain intentionally available. Typecheck and language boundaries passed (`typecheck-final2.log`, `boundaries-final.log`). The actual installed app rendered production UI using its bundled backend/PostgreSQL, reopened its original profile, accepted real XTest keyboard Close/Quit, restored the existing window on second launch and joined its database on Quit (`desktop/{loaded,second-launch,keyboard-quit-focus}.png`, `input.log`, `session2.log`, original PostgreSQL shutdown log). The first root-window capture failed on headless Xwayland; window capture corrected the check after verifying clean original shutdown. No native-check/development executable or seeded phase facts were used. This qualifies the changed packaging/recovery and installed lifecycle boundary on Rocky x86_64, not full Q26/Q27 or the supported-host matrix. Next: finish runtime/capability checks without development tools and supported-host evidence; package the subsequent native Retry fixes before installed delivery. Q15/Q24 do not block independent installation work.

```text
Execute through Q25 — Fresh Linux distribution and installers. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q25 despite the document's historical paused snapshot; it does not authorize work beyond Q25 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q24 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q25. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q25:
Finish the locally installable Linux bundle for the selected single-user systemd execution model: architecture-matching Go/PostgreSQL/native/provider assets, production UI without Storybook, runtime dependency checks, complete notices/licenses and distribution integrity. Use fresh verified inputs and actual supported-host matrix evidence; installation must need no developer tools/container engine. Prove interrupted install/refusal/permissions and safe service/payload activation using the existing installer owners. Preserve profiles/credentials/retained runs and unrelated host state. Installed GitHub/Fountain product journeys follow in Q26/Q27; neither a staged image nor a missing-library refusal completes this prompt.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q25, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q25, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q25; do not start Q26.
```

<a id="q26"></a>

### Q26 — Installed GitHub desktop product journey

**Current ledger (2026-11-13): INCOMPLETE.** Required actual source/role withdrawal
during provider/worker I/O, pending account/repository changes and active-worker
crash/reboot/retirement composition remain open. Real provider revocation/refusal/
re-consent and idle recovery below pass only their recorded scopes. Production
DOM/PG/native simulations do not supply these missing installed journeys. See
the [role/path reconciliation](../untangle-codebase.md#scoped-githubmuse-completion-ledger-2026-11-13).

**Current recovery slice (2026-11-13): INCOMPLETE.** Provider-side revocation,
installed refusal/re-consent under the same account, separate backend/PostgreSQL
crashes, normal retirement and actual guest reboot/reopen pass their scoped
checks. The original44 runs,217 pre-existing commands and192 usage rows stayed
exact. Installed112 proves individual Coding withdrawal/restoration, unchanged
260-minute cap and zero-role refusal. Commits6b7e511/d2f2c18 own those controls,
CAS-only save readback and first-send acceptance-conflict recovery; lost/recovered
unknown requests remain fenced.

Fresh issue63 was created once by command `9f8863ef2cc5479ab8a36daa05735ba9`
and automatically accepted as `de38981d0dea9306777295bf5`. Its manual stale-head
acceptance remains saved; never repeat it or recreate the issue. No new model
run or charge has occurred. Installed114 (backend1f95f74, inventory149db24e)
identifies the first paused scan as repository20856/issue2, host unavailable,
with only5 native RPCs used. This was repository rotation, not quota exhaustion
or a model failure. Its bounded observer used25 GitHub calls/zero suppressions
and Quit with retained budget510/600; database/control retirement is confirmed.

Commit352e2f3 lets a bounded pass continue after a failed incomplete scan,
without crossing repository funding or advancing that scan. The existing real
PostgreSQL check proves same-pass independent selection, preserved foreign
records and zero repeated judgments/effects. Workspace sources are fetched only
when “Workspace setup” is opened; the existing editor remains mounted afterward.
Production DOM checks prove0 eager source reads,1 PUT/0 GETs per allowance save,
wrong-receipt refusal and preserved unknown acceptances. TypeScript/Lit/native
builds pass. Source and precise artifacts:
[installed recovery evidence](../untangle-codebase.md#installed-authority-and-recovery-2026-11-13).

Installed115 reaches issue63's completion fence; c5cc88a admits its missing
background inventory read in installed116. Original judgment302c6fe0…18d0217
succeeds once. Backend b1adc27 in installed117 settles that exact receipt and
releases the fence without replay:193 usage rows/254 global source minutes
(246 on this repository),44 original settled runs and219 commands. The same
finite source is explicitly extended to290 minutes under standing permission,
revision11. No source/role withdrawal or new Architect/Builder has run.

The reboot had restored /run to400 MiB; the broker refused preparation before
launch. Original failures are retained. Restoring the documented runtime
prerequisite yields passing current-source preparations for both roles. A
fixture-only appended fstab entry survives an actual subsequent reboot with3 GiB;
original fstab text, profiles, credentials and receipts are preserved.

Connected checks stop at572/600 retained requests, zero suppression. No quota
waiting, account rotation or journal reset. The issue/work-detail navigation
slice used65 calls; it is not a measurement of work-detail alone. Desktop command
panels independently queried provider identity only to locate retained commands.
The correction uses the admitted local binding for that namespace; actual product
requests and reconnect remain freshly admitted. The production browser check
proves eight consumers make0 identity requests; denied sends and suspended,
retired, aborted and changed-account namespaces refuse correctly. TypeScript,
Lit and release build pass. Commit aa244fa is installed as118, inventory
bd45abe45b8f8f3b2b2d9f7e9a944001eb5ff7e5860dfcaac8a9cf57d0b8c8df;
backend b1adc27 and all other117 payload bytes remain exact. install118.log
proves the normal exact-prior upgrade and matching app digest. It is not launched.

**Recovery:** item5 remains INCOMPLETE. No live app, model or check remains.
Source changes are owned on main; private evidence stays at
`/home/vince/Projects/factory-installed-recovery-20261113/`. Preserve issue63,
acceptance de38981d…295bf5, the stale manual acceptance and every original
operation. Current blocking dependency for live recovery is insufficient retained request
headroom for another full admission/navigation/preparation journey; no quota wait
is authorized. The namespace correction passes controlled zero-call qualification,
but its installed call reduction is still unmeasured. Next establish a bounded
connected request plan for installed118 without resetting history, then observe
actual Muse I/O and withdraw its
source once through Work. Finish individual-role withdrawal, pending account/
repository selection and active worker crash/reboot/retirement. Do not replay
judgment302c6fe0 or re-create the issue to replace missing evidence.

**INCOMPLETE — source-only continuation (2026-11-10), unverified.** GitHub login
refresh now rejects a reply from an older runtime generation before replacing
the displayed sign-in state. Runtime-status failure also retires the Fountain
login presentation alongside GitHub/Muse. The shared retained-publication panel
renders only available offers in the same priority as submission, preserves a
saved command's action, and refuses malformed candidate lengths without altering
the saved record. Owned edits: `frontend/desktop/{accounts,main}.ts` and
`frontend/factory/work/retained-publication.ts`, plus these existing task/decision
records. All earlier edits, installed profiles and receipts remain preserved.
No checks, builds, installations, launches, inference, provider effects or commits
ran; old process-state statements below are historical, not current observations.
The retained installed merge/closure evidence below is unchanged and does not
qualify these edits. Full installed scope remains open, including correction,
external adoption, withdrawal and remaining lifecycle cases. The concrete shared
external-origin/preparation prerequisite is recorded in Q23; it is not supplied
by these UI fixes. Next implement that owner, then, when execution resumes,
recover original operations and qualify the actual installed current bundle
without replaying uncertain sends or completed inference. Q25's latest request
remains pending on its explicitly required Q24 prerequisite.

Owner authorization (2026-11-10): standing Muse use, fresh explicit commands and
allowance increases on the selected source are authorized until10:00 Europe/
Amsterdam today (09:00UTC). No repeated permission request is needed before that
deadline. Preserve uncertain sends/inference, exact charges and old terminal
authority. The fresh Retry approved after2e1fc21 was sent once as
`d37350b409284b5e80febf7191737e33` at2026-11-10T01:15:59Z. Architect
`d4a8eabc125068fc6f8afe81fa77538f` and Builder
`57d303f04386f7eed3411540ff18d853` both succeeded and reconciled. The Builder
completed all four tasks and sealed candidate
`6241464c348deb8bd88b1d54116a47986f8ec085`. All17 original runs,62 finished
judgments and114 charged minutes remain (allowance120). Branch command
`3ddb87ba4098c2d9345586a007776461` returned
`github_publication_reply_unconfirmed`; its original native outcome is
indeterminate and must remain fenced. Do not Retry planning/Builder or replay
that branch send. Inspect this retained candidate's fresh-publication offer.
The guest user timer `factory-q26-authorized-window-20261110.timer` is armed
for08:59UTC: normal GUI Quit first, then bounded retirement of only this
profile's captured Muse services if necessary. Script:
`/home/factory/q25-current9/authorization-window-stop.sh`.
Current31's real installed UI rotated the expired GitHub grant through the
existing native owner: `current31-refresh-result.png` shows Saved, and
`current31-repository-result3.png` reconnects the same sodaos account/repository.
No source/account switch or inference occurred. The new Refresh login action
uses the owned sign-in cancellation/generation lifecycle and native durable
rotation; pending/locked/withdrawn grants cannot retry that exchange. Production
build/type/boundary checks pass. Exact bundle inventory
18b9ff834f20e700bbb3bb7018d95d5fe530b293936b1c1dd83959d9f7a75170,
archive cca83d4a8bd476eda9e6f90b3150e435b5f9e1a56ed6401eb894db3d0a67af4c.
Its Factory input is2e1fc21 plus `q19-authority/product31-owned.patch` and
`product31-source.rs` (SHA25631f45f35094fa443ff4ad5e9a55f3ef9c89d8da4a22718b32bf4dde312bd05d7
and2256891b9266953ae939d8c6a33e4fb16d8f1d7e341043875394e1bc443d54f5).
The independent Fountain source changes are still being qualified; this installed
refresh proves no full Q26 or Fountain delivery closure.

**Active recovery — INCOMPLETE (2026-11-10):** Q16/Q26's installed fresh Retry
f848d0a968e6437eb7a275711a1206d9 now has causal PR#55, independent COMMENT5842988198,
real CI, merge0954a2d9 and confirmed issue#54 closure; current57 releases its
completion through explicit Retry81dd99b5. Exact source/build/receipts and the
unchanged original uncertainty are in Q16 above.24 runs/89 judgments are settled,
153/180 minutes charged on the same source. No new uncertain effect or inference,
owned edit or check is running; installed app/backend/PG remain at
`/home/factory/q28-format102`. Full Q16 withdrawal-during-I/O/wake, Q15 correction/
paid delivery opinion, external adoption and remaining installed/Fountain gates
remain outstanding. Next executable action: recover existing product50 Fountain
controller/source/native journals and complete actual native worker→candidate→
publication; its declared candidate and incomplete worker do not qualify that
journey. Preserve product49e's uncertain review. Q24 alone lacks its appliance;
it does not block this work. All queued scopes remain outstanding until proved.

**Retained delivery evidence:** current45 from clean
`1ab41d95adf13f9543651d6bf522e804694dac3c` (inventory
0544376fde2c6456425714e909c63e5829fc33379f2bc96ccf25649d61746c1b,
archiveafab54844878a4afa5309f5aacf7367862c3fc46e0497ab44b6a49215c160fa5)
qualified actual installed fresh merge commands, preserved expired/unallocated
history, real app-bound CI, typed clear COMMENT review and allowed merge/closure.
Commande1cfe7efffe74367a7faf251fe620b14 archived expired451912fd generation2;
generation3 sent once as native command7cd8a38f11fea499f30287ce06d99b13.
Reviewed candidate6241464c348deb8bd88b1d54116a47986f8ec085 differs from resulting
mergecc3b81e9c18a2e5f596a5bacd1149ddf50be2b54. GitHub and native committed causal
receipt confirm PR#2 merged09:52:40 and original issue#1 closed09:52:41.
The two expired generations retain their exact deadlines and zero attempts.
Ledger `q28-format102/current45-delivery-ledger.json` preserves19 runs,
67 finished judgments,121 minutes and original branch3ddb87ba's unknown outcome.
No inference was repeated. Source dependency jobs42791548557/3eb4004 and
42793772208/1ab41d9 passed every UI/native/Go/PostgreSQL check.

Fixture main now explicitly requires GitHub Actions15368/q15-note-example.
Native writer reads could not prove complete protection; temporary admin on this
repository alone proved eligibility and admitted the merge. **Team permission is
restored to original push**, confirmed in `muse41-contract/q26-team-restored45.log`;
the restoration timer is stopped. No human text or other repository permission
changed. Current46 from clean87e431c453b9a9d8da261ee73c3aeb030d1af65a
(inventory1fca7898d93381072aaaa2268f9110b162abbf0547c70bad8a4d9ad62adcd1dc,
archive97fba4e3ae5ccf199401e87c23e72005e0dae7783904458ba4b89dde2fe28443)
qualifies the installed authenticated GET rate hold/typed failure, real reset and
same-owner reconnect. Work detail confirms delivery and distinct candidate/result
(`q25-package/current46-merged-detail.png`). No merge or model replay. Dependency
run42797841128 passes UI/native/full Go+real PG; actual scheduled main run42789329677
also closes source-job activation only. Normal GUI Quit joins app/backend/PG.
Both original profiles and all source-copy file hashes remain unchanged. Current49
is running at `/home/factory/q28-format102`; two KVM recipients remain, no paid/native
send is running or uncertain beyond the preserved old branch. Exact prior installed102
backend refusal against103 passes with every table/marker unchanged and copied
PG joined (`prior102-installed-result.log`).

Current47/af060d4252df033026e7ed853319f60489d54742 was installed (inventory
41a6d09c33d2b668a0235468979135af2741259a9c3ed6ffa37dc3f6b0759c0b,
archive3d444c4ef3bc680c6fb07141a926e0941390f4757a88a4952ca3e32f4d95921b).
Its actual authenticated merged-source capture seals and open-issue inventory
is complete/empty (`completion-native47.log`), without stored-history changes.
The collection failure was revision0 from folding that empty set;0 is
the store's missing-evidence sentinel. Commit9314cc9e7523fde376fd06eef829de522bc7ac5e
maps only that token to1 and keeps the full digest. After all19 runs were proved settled, controlled
backend SIGQUIT confirmed actual failed status and GUI Quit joined PG
(`current47-failed.png`, `current47-crash-check.log`).
Actual read-only capture exposed a missing run view for non-executing retained
owners and lost singleton Parent task flags. The verified material/projection fixes
now seal resultcc3b81e9, preserve original runs and reject five altered references
(`q28-format102/completion-local47.log`). No historical row or authority changes.
Current48/9314cc9e7523fde376fd06eef829de522bc7ac5e (inventory
6147221b030db64abed495574c5461ece21925ab00a5b874e2f7af7df6a0f75c,
archive8fa0194d6556bcb72a8dccb850466a8e4b49353e233ddb489fcae407392402ec)
seals the actual empty inventory. Under standing permission the actual installed
source form raises120→150/revision4→5, preserving old charges. First paid opinion
continue/0.92 remains held on its old funding snapshot; explicit UI successor
d7825e1f57f64d318e9b254f9d7bd881 retains it and releases after a fresh current-snapshot
continue/0.95. The UI agrees (`current48-completion-released-final.png`). Exact
ledger `current48-completion-ledger.json` SHA256
86b5a115d20cc6e78baa6e280ab956ab3651fa4d86371d48efe70cc5352462fd retains both
native captures/answers, the retry,19 runs/69 judgments/123 minutes and original
unknown command3ddb87ba. Source-copy files still match their original hashes.
Owned duplicate staging copies44–47 match retained host archives with no extra
paths and were removed to recover guest space; installed releases/profiles remain.

Current49/6301fde7baea4b528a63244cf1ea747ee260f845 is installed; exact inventory,
archive and real pagination/no-spend evidence are in Q16 above. Both roles are
explicitly prepared on actual merge resultcc3b81e9: requirementd7f750e732f7e1bead0efe0a4,
approvaldab43b5cef08347f1fd2244ca, coderf04528727cf7aa0ec9f9a9b9a and
reviewerf544531687fd74672f58d8250 are ready. The unchanged source files and saved
scripts were verified through actual keyboard/clipboard/UI
(`current49-prepared-result.png`); no model ran. This is fresh explicit preparation
of the actual result, not proof of automatic SourceMerge approval rebinding.
No preparation was sent during the provider hold before reset1794309800/11:23:20UTC
(`current48-provider-read-status.log`). Next: resume installed dispatch for fresh
issue#54 and finish its automatic journey from retained acceptance; do not create
or accept it again. Source allowance150/revision5 retains123 charged minutes.
Continue independent Fountain/intake work;
full correction/paid-delivery judgment, external adoption, active-worker upgrades,
installed Fountain/appliance parity and Q30 security/release gates remain open.
Q24 still has no replacement appliance. The completion material/store projection,
README and source-job facts are committed asaf060d4252df033026e7ed853319f60489d54742.
Owned paths: shared role-setting availability text, this task record and decision log.
Affected Go builds and existing disposable PG completion/
source/publication checks pass (`retained103/completion47-pg-checks.log`). Current46 native TLS check compiled but
was not executed. No provider/model check or new uncertain effect is running.

Prior recovery (09:06UTC): Q26/Q28 reached real
installed publication, independent typed review and CI; full delivery is pending.
Production current42 is clean`a89a50a28a86667d69589deffabcb748d6377ca1`,
inventory82aae5f81df2db11a22153b887d99e3fea01a0c0f693ef435f4b9e7bdef8312c,
archive2cdf3615ba1792236a3f03eb847cc5891aad318ae8ee0d61cf020991a9b2dca1.
Explicit UI command`a2c9ba3ec2bc404eb80f7ecc85ec656d` carried only unused budget
from9704f6ca's closed owner, preserving the first spent round. It captured current
setupd4424101f46084baebf63af2e / approvalda1473b42a6c5a3fe00268bf8.
Review`436d620a9f683405ac7dd4f91b6c449f` completed through the actual Muse1.4.15
Factory tools and typed clear result, then published COMMENT review5839198795
once on PR#2 with a committed causal receipt. Clean delivery acceptance
007e9e8f482a67781becdb06323f9801 binds the exact candidate/base and original
review coverage. Copy totals:19 settled runs,67 finished judgments,121 charged
minutes; allowance remains120/revision4. A UI top-up was not confirmed and did
not change that revision. Merge`2aac7f0a5f125af7e58308d05db85d47` had zero operation
attempts and no send identity at last read; inspect its original row before action.
The08:59UTC timer completed normal Quit at08:59:05, joined app588704/backend/PG
and left no active run. Both original and copied credentials/profiles remain.
Retained copy evidence: `q28-active40/current42-{funding-original,original-progress,accounting}.log`,
`current42-review-receipts.sha256`, normal shutdown and original-file manifests.
Both implementation fixes d3a324c4129ba8abbd1837ef1aabcc43247e6ab8 and a89a50a
are committed/pushed; typecheck/Lit and actual installed review pass. The new setup
capture also needs the format102 fence now being qualified; current42 is retained
qualification evidence, not the final release. Remote dependency check42786932574
is running for a89a50a, not format102. Next independent action: finish format102
package/retained activation without model adapters. Future paid continuation needs
an authorized time window and finite allowance; no original model/send may replay.
Owned edits: format fence and these evidence records; no local check is running.
Q24 still lacks its appliance; remaining full correction/adoption/security journeys
stay outstanding and are not displaced by this installed review pass.

Prior current40 checkpoint: the original `q25-current9`
profile is stopped and unchanged. Actual installed current40 (clean
`3cd82de1746b444b7992a591308ba9e1d7be7d2e`, inventory
`9bcb993317080de13d49913476c24a831a0592fd19e767f4ce4a0745b9761334`, archive
`ec09590eab7b03c2bb612732821313ce0f73199c2a817f9c50092bb7b16cfecd`)
runs on its offline disposable copy `/home/factory/q28-active40`, app564368,
with its own08:59UTC cutoff timer. Both fresh installed logins succeeded;
the sodaos grant explicitly includes workflow permission. UI command
`ca9eb0374e4a4bc6b73dab688b6aa266` reused the completed candidate once on a
fresh branch. Native branch78028c7487a71e5eaf9e543ab8d7e269 and
PRce657c63cb22fd570b4b10d4bf41108d have committed causal receipts; PR#2 is
`LevitateOS/factory-installed-github-check-20261109/pull/2`. Original uncertain
command3ddb87ba4098c2d9345586a007776461 remains fenced. Real CI42783336397 /
job129718401993 passed both original and added file-mode checks on candidate
6241464c348deb8bd88b1d54116a47986f8ec085 against basefa77bb3d544c7ea6d4ba36d1bd873b69fcdda135.
Fresh bounded review/correction command9704f6ca488e4322ace3c145b1d8474f
captured15 minutes/run, two reviews and one correction on the same source.
New standing preparations passed; reviewf0c081281abc429efca7ca9b583efa87
retired but produced no typed report because Muse1.4.15 withheld MCP tools in
the untrusted empty native facade. Preserve its original output and spent round:
18 settled runs,117 charged minutes,64 finished judgments on the copy. The earlier
Q28 question83d7dea71894e583ae2a34012bc968ab failed catalog authentication and
remains charged; neither attempt was replayed. Credential-free local contract
probe `q25-package/muse41-contract/` proves per-run trust of that empty facade
admits exactly `mcp__factory.factory_context`, with shell/write disabled; the
untrusted baseline exposes no tools. No real provider request or credential in
that probe. Owned fix: `cmd/soda-factory-worker/src/bin/soda-factory-muse.rs`.
Next: package/install that fix, normal Quit/reopen, fresh standing preparations,
then an explicit bounded retained-review continuation using remaining authority;
never restart the failed reviewer or original branch send. Current artifacts:
copy `current40-{publication-original,publication-receipts,review-original}.log`
(publication receipts have `.json` extension), UI screenshots and original receipt
manifests. Review/CI/merge composition, correction and external adoption remain
required; Q24's absent appliance blocks only appliance-dependent journeys.

Prior current36 checkpoint: installed app431452/backend/PG ran
after normal GUI Quit of current33 and exact-prior upgrade. Source is
`7f8f6d3e6c1b483e89c1a2d731dbab04c87aa7f4`, inventory
`9ad259cc5c9323ea74fe7ccfa180b28406d40811dae3df6c9c828250b5ee2fb2`, archive
`14d05502112bccbfa4ce84399086574205355113595bcac3526c6214736b9931`.
Schema100→101 reopen preserves all17 original run rows (aggregate digest
`69b01dab47e8189ef909d99f49557da7`),114 minutes, original write/run receipts,
profile/password/signer and saved keyring. Guest artifacts are
`q25-current9/current36-{upgrade,session2,original-receipts-after}.log`,
`current36-preserved-before.sha256` and `current36-open.png`; the original
08:59UTC cutoff timer remains active. No new inference or publication was
attempted. The saved-grant blocker and original uncertain send remain above.
Current32 clean07e44bd payload was installed
under exact-prior inventory18b9ff834f20e700bbb3bb7018d95d5fe530b293936b1c1dd83959d9f7a75170
while that original app remained open. Its `/proc/295038/exe`, profile identity,
database password, signing key/identity and post-refresh keyring hashes are
unchanged (`current32-upgrade2.log`, retained checksum manifests). The worker
had already settled before installation; this proves running-app preservation,
not an active-worker upgrade. New inventory
487b5f180cc1f3efa2c5dc30fb69e12b6502ee516929b55c0947f21d222676f4,
archive4aa422c0424195a5979579c4e9cddefedca37e47e2544208170cf0607b9e5ed9.
Next: qualify saved workflow permission and fresh retained-candidate publication
without another model attempt. New sign-ins must request GitHub's separate
workflow scope; the current code omitted it. This is a concrete permission
gap, not proof of the original unconfirmed response's cause. Existing grants
and refresh do not gain that scope automatically. Current33's installed account
row confirms the retained sodaos grant lacks workflow scope
(`current33-grant-status.png`). **Q26 publication is blocked on a fresh GitHub
grant with workflow permission**: it cannot publish this candidate's required
CI edit under the saved grant. No approval question or fresh device request was
sent while the owner sleeps. This blocks this installed candidate's publication,
review/CI/merge continuation, not Fountain, packaging or migration work.
The corrected device request includes workflow; existing refresh preserves its
original scope. Current33 production build, typecheck and language boundaries
pass; its installed UI presents the missing permission without changing the
saved credential. Inventoryfd8ab1326a207ae26beaad7d59025edeb547bbe9bb3fcfdac74058218ce95423,
archive3042a3ea3d1d4b111c659a034dfd94c567b530ea707dd8b1566c681827883344.
Input07e44bd plus `q25-package/current33-source.patch`
(78d31c3e2a25d0254bce95b44de2061b6b9302b29aa2c3fe1534305fdf02a9fd).
Normal Quit joined current31 after17 settled runs, then current33 reopened the
same profile. No new model call or branch send was made. Independent Fountain work
remains ready. Executable-bit correction48e7b9d is
installed and its production-native check passes. The owner authorized30 additional
minutes and one fresh Retry: UI saved sponsorship revision4,total120 on the same
Muse connection, then command508de580c41d4a6e8add39a930069ceb once at00:06:47Z,
targeting9b7557f2e39244432abe04c9fc3389b0. Architectc09f6ccd31e6875dc0731062d4571b2c
succeeded; Builder3215837b733202f406bfb7f0a25a1511 committed tasks
aa494a696a777ff438e68f63bba7982d741ad12e and
8911ed0a4065dc0458fbad4c5804aab958a68961, then ended with a progress note
before its documentation task or finish report. Its native process exited0 and
retired normally; this is an incomplete delivery, not a publication. All15 runs,
55 finished judgments and97 charged minutes remain;23 minutes are available.
This individual authorization is consumed; fresh commands use the standing Muse
authorization above. Read original command/run and
`q26-current29-{approved-funding,retry}-original.log` before further effects.
Next: resolve the early model ending before seeking another paid attempt; the
31 completed model calls are close to the captured32-step ceiling, but terminal
reason is null and does not prove that cause. Preserve its original partial work.
Actual window minimize, second installed launch and restore passed on the same
app/window while the original Architect continued (`current29-minimize-restore2.log`).
Keyboard Alt+F9 did not minimize; that failed attempt remains retained.

The fresh production current30 build uses7c042e4 plus `steps30-source.patch`
(SHA256 fc292a0c2d152626f9b9e8f8495fae7e357a198859736eacb404b0aa184d803e).
Inventory fe73f5f20d7859787ccd28d181948ba302b23c7ab0b9f13c31c583c8b7369e77;
archive49996408cd44ea679ab3d435e1074831ad3a639b9eb80d48c8142d01af5c75c8.
New task invocations allow128 model steps; judgment remains1 and original
invocations/deadlines are unchanged. This removes the32-step restriction from
multi-task work without asserting it caused the original normal ending.
`steps30-connector2.log` passes the actual installed helper with128, cancellation,
lost initial/observation replies, retirement and retained original receipts, no
inference. First scratch refused its non-private empty directory before dispatch;
it remains preserved. Exact-prior app/helper upgrade, normal Quit/reopen and
durable profile/password/signer/keyring checks pass in
`current30-{upgrade,execution-upgrade,durable-check}.log` and
`q26-current30-recovered-original.log`:15 settled runs,55 judgments,97 minutes,
same120-minute allowance. No new Retry has been sent.

**Retained current13 recovery:** the actual current13 UI enrolled policy revision2
and created fresh issue #1 once, command2653c89429774dbaa331ecc0444c155a,
external6291314439. The committed causal GitHub receipt is retained in
`q26-current13-issue-original.log`; never recreate it. Automatic polling advanced
cursor734→1 and admitted original unedited inputs as d879d5ca043c26553343c6e9f.
`q26-current13-admission-original.log` records the actual hold `dispatch_closed`;
there are zero runs/charges. The desktop composition still disabled every native
intervention and supplied no issue→Work-detail navigation. b583a91 connects the
existing backend-gated controls and shared contextual navigation, retaining
Project stop=false; 64f14c2 removes an unrelated hard-coded refusal label. Types,
ownership boundaries and clean production current15 pass. Current15 is installed
and reopened with durable profile/keyring/signer unchanged. Work detail also needs
the current run from its authenticated issue response: desktop supplies no initial
run IDs. The shared view now loads and targets that observed run while preserving
explicit host selections and backend gates. Native live terminal has no adapter
and stays explicitly unavailable. An exact-optional-field type failure was fixed;
the dirty current16 stage is unqualified and must not be installed. Clean current17
(7feb599cde83b69e9815f3ec923ebe6f18f9331c; inventory469685653ae263d8a3c22d2e93d0d4eb4eac8a665757f21cc4427a66c6baeeee)
is installed by exact current15 inventory and normally reopened with unchanged
durable profile/keyring/signer. Actual issue→Work-detail navigation and backend-gated
Resume pass; `q26-current17-resume-original.log` records open dispatch revision2
and queued eligible issue control revision2 under the original acceptance. No run
exists yet. Prior-session ready preparations remain unavailable for new work.
Before recipe approval, GNOME Keyring48.0-1 aborted at 18:12:25UTC with
`aes_negotiate`/null-GVariant assertions. No preparation approval or model launch
occurred; `q26-current17-credential-failure-original.log` retains zero runs and
original open dispatch. The original encrypted collection was unlocked on the
same private bus; the installed UI reconnected without a new grant. Native custody
now retains its D-Bus peer/encrypted session per owner, checks the service owner
on every use and reconnects after owner change. It caches no credential data and
never retries a mutation. `credential18b-result.log` and its isolated retained
artifacts prove 256 status/capability/secret sequences use one OpenSession, real
daemon restart recovers the same credential, and existing withdrawal, expiry,
out-of-band replacement, refresh reservation, crash/uncertain-send and concurrent
writer checks pass; all owned check processes joined. No provider login is claimed
by those dummy-grant checks. Do not repeat issue creation, acceptance or funding.
Clean current18/d9f70145123543ed6ff84d9e5ba25221d0ddefc1 at SSH22209
(inventory980f6be798eea7f69d32e94ee0f17b7f79133912393e0e58b55f2852d491b3f9)
then passed exact-prior activation and normal Quit/reopen. Both original recovery
keyring daemons were retired; durable profile/keyring/signer and helper bytes are
unchanged (`current18-upgrade.log`). Current instance181c635e3f1dbc33574a8995b3addd78
has real ready Builder f610b58efc1c80fcf8b2f33dc and Reviewer
fab7cd5c8b2e6497f6849c096, both setup/check exits0, on the same reviewed offline
recipe/base. Original issue/acceptance, thirty-minute source allowance and dispatch
remain; `q26-current18-{after-preparation,selected-retained,queue-retained}.log`
retain the single selected candidate and zero runs. The shared Work summary
discarded the backend's current dispatch diagnosis. It now exposes the bounded
recorded stage/waits/errors in an optional Dispatch status disclosure, without
changing authority or driving work. Types/boundaries pass in `dispatch19-*.log`.
Clean current19/ce29f36 (inventory6fe94b18f0b4a4d05428a07b502594890b2f100234486b4c19cf13f2c74545ce)
is installed/reopened with durable files/helpers unchanged. Actual screenshots
`current19-dispatch-{before-preparation,after-ready}.png` prove the shared
disclosure reports preparation not ready, then authority ineffective after both
fresh roles become ready (f8b0bc3d987f16b15c3f471c1/f455d3d9e8996513ace33def8).
`q26-current19-authority-retained.log` proves current grants/placement/approval
match, zero runs and no judgment commands. The policy API omitted its documented
execution-profile default, storing `{}` for both roles; native admission correctly
rejects that invalid profile. Policy creation now copies/resolves role/judgment
profiles to explicit existing defaults before validation/persistence. It never
normalizes retained commands or edits old policy rows. The shared repository-only
overview also now uses its actual queue counts instead of claiming no recorded
work when outcome details were not read. Go build, types and boundaries pass in
`policy20-*.log`/`queue20-types.log`. Clean current20/94d8203725fe1d6e85b052473a8b85f469b32561
(inventoryab66657ca1d9dd0a2569ad41a423c396adfd0b33aa9ebfc5e23764be4721653d)
is installed/reopened. Actual UI save/readback (`q26-current20-policy-original.log`)
records revision3 with explicit low effort for all three roles, unchanged source,
15-minute run/two-review/one-correction limits, original unused30-minute allowance
and open dispatch revision2. Current instancef4ebe3c3bf9c6f94acccffba47b9619b has
real ready coder fffe7ec8dc9c440a103c2e36f/reviewer ff32c57cc7abf756163bf6a84,
both setup/check exits0. `q26-current20-first-admission.log` records original
assignment5756096caaa2b20b71567f65eee89bb2/runf28e6614fd6ecee4a7a6141933691f96,
phase investigate, and pending context judgment25eeb1ec7c745e0df28c72028404b122.
The original context judgment completed with `current`/0.95 and a retired real
Muse process (receipt `q26-current20-context-result-original.log`). Architect
reported a placeholder plan (`approach=x`, task objective/output=o, coverage=c),
which shape validation accepted. It advanced to Builder
e60f4447ddcafb3b4b4121d088fe5474/runc9b9e8346e51861b2be58b4e8d051ff6,
which finished needs-human/failed. Normal installed Quit retired and sealed both
runs; all exact app/backend/PG/model/helper processes are gone. A private read-only
PG copy, without app/coordinator, recovered `q26-current20-quit-original.log`:
10 charged minutes, no publication, and original completed judgments25eeb…,
647d344a86473a7d7db078d8de13b599,7cc5a43e58d49ada73961096279ef9a3,
104a77ba64d9e971ea2588c244c31e2a. The inspection PG is stopped; original profile,
plan, outcomes and receipts remain. The correction now reviews the exact bound
plan/accepted prompt through the existing scoped worker judgment owner before
recording a terminal proposal. Repeated checks retain one content-bound command;
negative or unavailable opinions leave the Architect able to correct its plan
within its existing run. Terminal recording and Builder admission validate the
recorded opinion, exact scope/prompt/model/process receipt and current source in
the repository transaction. Historical unreviewed plans remain unavailable for
new coding; generic sources without durable worker-scoped receipts stay
unavailable, with no alternate-provider fallback.

The retained check also found active capability projections after physically
sealed/reconciled runs. Current-work checks already refused those rows; settlement
and startup recovery now downgrade them from the existing verified receipts.
`plan21-retired-original-check6.log` qualifies idempotent recovery on the disposable
copy and hashes unchanged runs/assignments/commands/charges/publications; the
completed original cannot fund another review and no provider/model/proposal is
created. Earlier harness failures remain in checks1–5; actual retired native runs
had active capability columns, not retired columns. Build/boundaries pass;
`plan21-types-check.log` only compiled packages with no test files and is not
behavior evidence. c5c8e4c7409a9b636ed1adf98cc8bcdccab7c31f is installed as clean
current21, inventory37b82075dfe886c1cf7d5395fc2d2185764fa77da55c912e444d158966b31cda.
Exact-prior activation/reopen preserves durable files/helpers and original logs;
`q26-current21-recovery-original.log` confirms both capabilities retired with
the same runs, judgments and ten-minute charge. The user authorized a fresh Retry
on the same source/remaining20-minute allowance, 15 minutes per run/two reviews/
one correction, including the plan-completeness opinion. Actual current-session
approval6/instance86564f83cf8f570a9735444ebc58521d prepared coder
f389021f4e9568bbd2d2d0cef and reviewer f6f5932c9059c2fe33ac0f164, both exits0
(`q26-current21-preparation-original.log`). An older interrupted reviewer row was
initially misread as current; its original receipt remains untouched.

The installed UI saved Retry54dfafb7679c429683795e9a851b9430 against displayed
root runf28e6614fd6ecee4a7a6141933691f96, but no command/charge was recorded:
admission required the latest child even though the issue view exposes its root.
Root Retry now accepts only that current publication root and its same-lineage
latest assignment; child targets still require the latest row. Existing all-run
settlement, operations, accounting, acceptance and authority checks remain.
`root22-retained-original-check2.log` proves one command/adoption and idempotent
readback against the actual disposable retained copy, with no coordinator,
provider, dispatch or inference. Its PG joined; check1 used the wrong socket port
and changed no product data. Go builds/boundaries pass. bffcb9e3e906f52de806a1e1551de0589a78a1e6
is installed as clean current22, inventory4f0569519ca44aa631477f9c4ccebf8db494adeeb30f2ad649702cb240049cd7.
Exact-prior activation/reopen preserves durable files/helpers and current21 logs.
Installed recovery recorded that same Retry once at20:46:48Z; original command and
admission receipts are `q26-current22-{retry,admission}-original*.log`. Approval7
prepared both roles exits0 in instance da9fac5af1379a11877a28a545908f35. Fresh
Architect run3d89097cc2a94712c2380944dce7b752 retained context judgment
f5df697060bc592e662d172538e76afb and both plan opinions:04eec5accb2c9137810c6fd3b5c3dfaf
replan/0.9, then1863c68fae51fb308ba28d5e0fb7e8b4 complete/0.9 after revision
within the same run. Accepted plan digest8dd81c5341d44debe240bf8dfba3a9097a67353519b4002d4120360f19906f84
and scoped proof028c6b190b32df364cec498a5170322bea1f63d2cafa067acd982c1e0cd794b8
admitted Builder assignment6a99af53be6f52bd49573ea55c99664b/run999863fd6e690e2a985b2c78115ee893.
This qualifies the connected plan gate; full delivery remains unqualified.

Builder ended needs-human after a stale workspace edit preimage terminated the
agent service at20:50:57Z. Original run is sealed/retired/reconciled, native exit0
and synthesized failed/no-report remain separate. Total23 charged minutes,
seven remaining, no publication. `q26-current22-builder-result-original.log`,
native task requests/receipts and systemd journal retain the failed operation;
never replay its missing receipt or inference. The current correction returns a
durable typed preimage refusal and keeps the workspace usable, with actionable
worker guidance. The existing native workspace check is being extended to prove
unchanged bytes, exact refusal replay, subsequent edits/checkpoints and cleanup
without a model. `workspace23-native-check3.log` now passes those assertions,
both sequential checkpoints/final export, Go receipt import and separate-process
readback after exact root retirement. The original installed agent was restored
byte-for-byte. Checks1/2 failed before task admission because the separate Git
upload-pack process refused the verified read-only source owner; the fixed clone
command supplies that process only its exact `/run/factory-source/.git` exception.
Their roots/processes retired. This is native component evidence, not a successful
installed Builder. Go/Cargo builds and boundaries pass. Verified changes are
committed in 685b43d27376af8cc4e131005fe92a3bb36cad9e and
3e31f23ef293a7d53b1462373c8acf4591cd6ffb. Clean current24 is fully installed,
including matching root execution helpers (inventory09b901f66aef57a3b5f45727685a61de60d5f99636dcedcf77e99b976e481c33,
archive SHA2561418271d3e0b0d01e8aa3fa3339347616a373c2e512e410d8eca7f09165cb0eb).
`current24-upgrade.log` proves exact-prior recovery, preserved durable profile/
keyring/signer and prior helper manifest; `q26-current24-recovery-original.log`
confirms four sealed/retired/reconciled runs,23 charged minutes and no publication.
Current24's later recovery session app178223/backend/PG/private session remain
running at SSH22209.
The user explicitly authorized another30 minutes on the same Muse source (total60)
and one fresh Retry,15 minutes/run,two reviews,one correction. Recover the original
funding/Retry receipts before another effect; no old inference or failed edit may
be replayed. Automatic review rejected copying all webview storage; a targeted
read of only the saved Retry record recovered the identity without copying other
data. The
session harness overwrote the original keyring.log on reopen; its crash text was
read in-session, and original SQL receipts/session.log remain. Preserve subsequent
session logs before restart. The full remaining queue is still outstanding.

The approved top-up saved sponsorship revision2,total60 on the same Muse source;
`q26-current24-approved-funding-original.log` preserves the unchanged23-minute
baseline. Retry c6e791f67c684fe6ab8cd1d5ff61a540 admitted Architect
9cdbd3dbdf56406131fdc24a14599785 at21:27:29Z. The agent prematurely diagnosed
delayed dispatch as a lookup bug and requested normal Quit; native cancellation
and physical retirement were adopted on unchanged installed reopen. The speculative
lookup edits were removed. `q26-current24-original-recovered.log` retains the
cancelled/sealed/retired/reconciled fifth run and total31-minute charge. No original
inference was replayed. The user then authorized one fresh Retry within the same
remaining29 minutes and15-minute/two-review/one-correction limits.

Installed UI saved f7a9e74f65544768bd5d169add63cc7f against that cancelled run,
but admission refused before recording a command: private preparation
fa5e21cf849b6c09c680418e8 remained projected ready on the open root despite its
original native retirement marker (native-preparations/9e9dbb1ae9e4b7104ed97e171f54bc39).
Recovery now includes transferred native preparations with settled consumers and
only inspects their original receipts; an open root grants no new retirement
effect. Confirmed native retirement updates the existing stop projection.
`preparation25-retained-original-check.log` passes through the actual current
native owner against a disposable online database copy: original old-instance
receipt, idempotent adoption and root closure, with all five run/assignment/
command/usage/publication table hashes unchanged. Copied PG joined. Go build and
`preparation25-boundaries.log` pass. Clean current25 from
7fbab644301b9b38c7343f4cfbbf91db60b4a236 is installed (inventoryc2138e66af23ae596137649dfc65932e60ace7170df185a2c13914c4885ff5f1,
archive SHA25624df46cee401aebabd1c458959fffdb5591bbb39ed5ef22d86bd7635cbf85ddd).
`current25-upgrade.log` proves exact-prior activation, unchanged durable files and
matching root helpers. `q26-current25-retirement-recovered-original.log` proves
actual installed adoption of fa5e21's original retirement with five runs,total31,
zero publications and no f7a9 command. Original profiles/receipts and all
stashes are preserved; Q24's missing appliance blocks only its installed host work.

Current25 approvald6f755f55d50b6dd8590ae660/instance8f9bc244f414897a40b0d80c7f9d4712
prepared coderf401f31abcdf508abac268f63/reviewerfce738aba66faa84b0e5f1486, both exits0.
The same saved f7a9e74 command recorded once at22:04:57Z. Architect
c8babb373307bdd884968507b80589ee settled successfully with accepted plan
a1b2c3d4e5f60718293a4b5c6d7e8f90/digest633d1cba51d583d37f63c88a5f53d71b92d44a7f604671132170d017bb8988d7.
Builder1312ffe34d1ee107fc84106a0fb7db58/run0774bcd9cd0acea1c8e82ed5ab441aef
made partial progress then returned a final note promising a later turn instead
of finishing. Native exit0/24 completed model calls and the failed product result
remain separate; no model limit or workspace failure is inferred. All seven runs
are now sealed/retired/reconciled,total41 minutes,zero publications. Original
receipts: `q26-current25-{f7a9-settled,builder-result}-original.log` and native
run/task journals. The common finish reminder now explicitly states the invocation
ends on final text and requires an accepted finish or incomplete report; prompt
templatev10 affects only new captures. Go build passes. Install this guidance
before requesting a new paid Retry exception; the last authorization is consumed.
Current25 app191390/backend/PG remain running with no active run. The installed
full journey, independent review/correction, CI/merge and external adoption remain
unqualified; no new command or inference is authorized by this note.

Current26 from clean 62b12ca6d76ea4ec30bb6e7030a401ae08a0c023 is installed:
inventory b18d2b8e118ff4cdeeecb5b461c0b7e59ea077b5f28d6d54a95519fbec79cba3,
archive SHA256 29185898d4135b8fa5cfe2855416059fa25f9a587d7c699602c3a73fee1079a5.
Exact-prior activation/reopen preserved durable profile/keyring/signer and matching
root helpers (`current26-{upgrade,durable-check}.log`). The user-approved fresh
Retry e4a966657ebc4186ac4c5828e1dfdb85 recorded once at22:26:32Z through real UI.
Architect f3f51b4cb9631d064a6d2555f92f2096 succeeded; Builder
7f876a0a1029710baf1e18c15bbfb6dd committed note.sh at
71ab940c163330d9d2356f7abfab4f1854f82ec6 and passed literal-check, then ended
with no finish report after two CI preimage refusals. Both edits used offset0
with expected text from the middle of the file. All nine runs are reconciled/
retired,55 minutes charged,31 judgments finished,zero publications. Receipts are
`q26-current26-{command,builder-progress}-original.log` and original native
run/task journals. Clarify the actual workspace tool description and refusal:
offset is an absolute UTF-8 byte position, not a text search; whole-file replacement
or append has explicit semantics. Preserve the refused edits and partial writes.
No further paid Retry is authorized; five minutes remain on the60-minute source.
Current26 joined before exact-prior current27 activation from
bfb9fe05aad829b524ec7cb910420c51f2a5d6ea (inventory68f8231065f8f1a92b19a67ed5783c5e96b250a1d096148ff4d8ef4e3a335909,
archive0f8a86576493cd5c2f1dc7bba01d7b32b58ad917ce516a5952c8671f5f14822f).
`current27-{upgrade,durable-check}.log` and `q26-current27-recovered-original.log`
prove unchanged profile/password/signer/keyring and original nine-run accounting.
The next owner authorization saved90 minutes total on the same source, revision3,
then UI Retry e49b93213a574e04b48bdfe6f12f84ee recorded once at22:49:38Z.
Architect844c68da3bc1d4789492141719e1d9cc succeeded; Builder
cbff71940983098a42f2142f9c2bc978 made partial writes, then starting docs-ci before
the prior checkpoint committed killed its workspace service with `workspace task
already active or complete`. `q26-current27-final-original.log` proves11 reconciled/
retired runs,38 finished judgments,68 charged minutes,zero publications. Original
native receipts and systemd journal preserve the refusal and partial edits.
Current27 app214803/backend/PG joined normally after all inference settled. The
dependency-ready fix adds read-only head observation and head-bound task-start
receipts with recoverable busy/dependency/stale refusal; changed heads require a
new command, while old uncertain starts remain fenced. Native compilation passes
`task28-build.log`. Actual production helpers now pass `task28-workspace-ready1.log`:
premature start returns an immutable busy receipt and leaves the workspace alive;
after the first trusted commit, a distinct head-bound command starts the second
task. Both checkpoints, final integration, exact receipt replay/import and a new
process's post-retirement readback pass without model/provider requests. Helpers
and app were installed through exact-prior upgrades, preserving durable profile,
signer/keyring, previous helper manifest and broker.lock. New helper manifest
2d74ea6c4e0a8fa4703e429697844d17ae3e1ba39efd9b7d9e452ae10fab90a8;
app inventoryd6f579be74ab0367fd157539b941fceda82056f62c04cdcfa16441b6cf3ba082,
archive0414e99387d233702bfa6b7de313ce2ceac28453f8bbd7bbc46a7a96ee11e476.
Current28 build inputs are 65f4c0ced5a9deb83aa748929ec04cf26f481dae plus the
five owned paths in `task28-source.patch` (SHA256
38b4c9ac0bb5add9d6a2dd4009687b7f2c0c69134c6e3dffcc455cd83b82f613),
not a relabeled clean build. `build-current28.log`/`task28-boundaries.log` pass;
`current28-{upgrade,execution-upgrade,durable-check}.log` retain actual activation.
Current28 reopen is running. This qualifies the changed native component, not
the unfinished installed delivery/MCP/model journey. The user subsequently
authorized one fresh Retry within the same22 remaining minutes, without a top-up.
After clipboard comparison of the original recipe and actual two-role preparation,
UI command1b10993649674817b6aaf9dc7449415a recorded once at23:32:05Z, targeting
844c68da3bc1d4789492141719e1d9cc. Architect9b7557f2e39244432abe04c9fc3389b0
started at23:32:44Z; original11 runs/38 judgments and68-minute baseline remain.
Current28 app240498 stays running through inference. Recover this command/run
before any further attempt; this authorization is consumed. Retained readback:
`q26-current28-retry-original.log`. Full delivery/review/CI/merge remains open.

The Architect succeeded. Builder9bdc78d895f070207a365ca324f5f116 committed
update-note atfea00379d2a553a3d8a898fea67d2e8cb2d9a9b4, then its captured
filemode_check (`test -x check-note-file.sh && bash check-note-file.sh`) failed.
Workspace edits create nonexecutable files and offered no executable-bit command;
the subsequent IPC EOF/signal9 is cancellation aftermath, not a new framing
failure. All13 runs are reconciled,82 minutes charged,zero publications. Preserve
the failed checkpoint1eb6dd77047601a6ca9ee13cb1b3090c625273517b177a6eb22bee81af18b804
and partial writes. The dependency-ready correction adds an owned regular-file
executable-bit operation with exact content digest and retained command identity.
No further paid Retry is authorized;8 minutes remain on the90-minute source.

Installed current29 adds `factory.workspace` operation `executable` with an
explicit boolean, exact current content digest and existing mutation identity.
Go validates the operation/role; native custody allows only the active task's
unfrozen owned regular file, refuses symlinks/hardlinks and changes only executable
bits. Readback reports the flag. Existing `task29-workspace-ready2.log` passes
wrong-digest refusal/replay, enable/clear/enable, unchanged content, both trusted
checkpoints, executable mode in exported candidate and retired new-process
readback, using actual production root helpers. The first ready fixture refused
an empty source before staging and remains retained. Build and boundaries pass
`executable29-{go-build,native-build,boundaries}.log`/`build-current29.log`.
Current29 is989621e plus `executable29-source.patch` SHA256
181a5460642cf958552f2d130852ee3cef0b8b4bf11a345aa9362ff58d7934a1;
the later supplemental Go check is separately compiled, not relabeled as a build
input. Inventory58dab05e04e94f6815bffe85499d58a983f12eb1c0868aa569ba11428897d8c6,
archive78adc9b41063f07a4fe8bcf2ec5888fc436c735030e9ee232fd887308ccc3cb9,
helper manifest1bc07999b7451132af30bdb9839f8432458d3c4170629f67da2cfb7081788c4c.
Exact-prior app/helper activation and durable credential/profile hashes pass
`current29-{upgrade,execution-upgrade,durable-check}.log`; current28 joined normally.
The supplemental authenticated-MCP finite check stops at the funded plan-review
gate (no configured judgment source); it does not qualify executable MCP dispatch.
`task29-mcp-recover1.log` adopts its original failed run/stop charge without replay;
all of its separate native/backend/PG/keyring/bus owners joined. The actual paid
installed journey remains required. The original Q26 profile/accounting is distinct
and preserved; a new explicit Retry authorization is still required.
`q26-current29-recovered-original.log` proves actual installed reopen:13 reconciled
runs,46 finished judgments,82 charged minutes,zero publications and unchanged
90-minute selected-source allowance. Current29 app260392/backend/PG is running.

**Current operative continuation:** user approved an isolated public fixture to
prevent fresh-profile intake from replaying old Q14 work. Repository
`LevitateOS/factory-installed-github-check-20261109` (1451647791) was created once
with retained HTTP201 receipt, seeded with verified main fa77bb3d544c7ea6d4ba36d1bd873b69fcdda135,
and granted the existing fixture team write access only there (HTTP204). Original
team permission is unchanged; actual sodaos write and real green Actions run
42661269477 are retained under `q26-installed-fixture`. No old issue was edited.

Installed current13, clean source e2c5ca2f84e1fd88136d3c231bd16140a0fe6ced,
inventory 4818c14206f9ef868c62a6e1268e285811b5bcc6c074e9febbb16000e69ae5e8,
preserves encrypted GitHub/Muse login and durable profile/signer across exact-prior
updates and normal Quit/reopen. `current13-upgrade.log` and
`current13-retained-preparation-phases.png` retain actual executable/reconnect
and corrected interrupted-phase presentation proof.
3fdb2f1f52ff043bd2ac0fcaafa5a6d92349a92c exposes explicit per-run/review/correction
limits in the shared policy form; d92c6d8 states the existing soft source-admission
cap accurately. No default policy limit was silently changed. Type checks and
clean production builds pass. `q26-current12-policy-original.log` proves the
single actual installed disabled-policy save: canonical repository734, revision1,
15 minutes/run, two reviews, one correction, three independently selected roles
on source 3d34808251c58eb6555cad0ea58065b9, actual GitHub actor/connection, merge
method/real CI context and no automation-reviewer designation. Current13 reopens
that exact policy without another PUT. The fresh repository's own 30-minute
allowance is separate from repository1's earlier unused allowance.
The earlier current10 source allowance is 30 minutes on connection
3d34808251c58eb6555cad0ea58065b9 for old repository1, with zero runs and no policy;
it cannot fund the new repository. No paid inference has occurred in this profile.

Fresh repository setup binds project p3dff8a724c521670256091b1 and four exact
README/workflow/note/example inputs. Its original current12 Builder preparation
f2bb4152351d8363930b1c973 passed; Reviewer f7c749a362653f4ed8668a4e9 was refused
before starting because both 1 GiB role reservations overlapped on 2 GiB `/run`.
`q26-current12-preparation-original.log` and `q26-current12-preparation-journal.log`
preserve that partial outcome. The installer now preflights both simultaneous
roles plus the unchanged broker reserve; actual guest `q26-preflight13/result.log`
proves 2 GiB refusal with unchanged targets and 3 GiB exact installation success.
The corrected installed UI retains the actual interrupted phase. A fresh current13
approval on the exact retained recipe passes both isolated roles on the qualified
3 GiB runtime: Builder f49383045abd2627dee683ae2, Reviewer fb7cc42b7743e361a5ece8f10,
approval de3459457db120ab6e58fd8b1, requirement de379cd5786dc2cf526bfe491,
instance119e4508b3fe8493dbb3190d9cf34f56. Both real setup/check exits are zero;
original partial outcomes stay unchanged. `q26-current13-preparation-original.log`
and `current13-preparation-original-result.png` retain the proof. Next: enroll
the saved policy through the actual UI, create the reviewed fresh own issue once,
and recover its intake/model/publication receipts before any further effect.
Automation remains disabled with zero runs. App/backend/PG/private bus/keyring
remain running at SSH22209; no paid inference or uncertain write was replayed.

**Installed continuation (2026-11-09), still INCOMPLETE:** current10 saved the
approved GitHub account as `sodaos` (353332758), not the account named in the
challenge instructions; its actual identity is preserved. Muse device approval
completed in the installed app. Real keyboard UI selected repository 1448277000,
local controller generation1, capacity1 and explicit operator/environment grants.
No inference or allowance was started. Source fa77bb3d544c7ea6d4ba36d1bd873b69fcdda135
and the exact README/workflow/note.sh inputs were loaded and reviewed. Keyboard
clipboard readback proved the offline setup/check scripts exactly before consent.
The original preparations ff78e9972e992ad383592edf3/f13d3a25ab37135babe6b3b12
stopped before setup: the actual broker journal refused the guest's 392 MiB
`/run` tmpfs. Original state/receipts remain in
`q25-package/current8-debian/q26-preparation-original.log`; no model or task launched.

The execution installer now rejects this host condition before writing state.
Actual guest `q26-preflight11/refused.log` and `before.sha256` prove refusal and
unchanged helpers/units/manifest. Explicitly enlarging only this owned guest's
tmpfs to 2 GiB admits exact installation with all those bytes unchanged. This
corrects Q25's missing dependency preflight; it does not lower the broker reserve.
A distinct fresh UI approval keeps both original interrupted identities and uses
the same verified scripts, 10-second limits and git/bash tools. Actual isolated
preparer services e2b626d53e76eb3ec815017d8b45f438/8cf96a811ad0c70ac55d40173a74d6d0
exit successfully; `current10-preparation-after-resize.png` shows both roles ready.
Fresh preparations f090c9affc501c87ca21226c6/f2b2560713ef06bf2a051ab97 bind approval
db21befdfae8a04b4958d80ea and exact source/recipe. Next: configure sequential
role/source choices and finite funding through this actual installed UI, then
eligible issue intake/delivery. The same app/backend/PG/private bus/keyring remain
running at SSH22209; no paid inference, repository write or uncertain resend has
occurred. Full delivery/adoption/custody qualification remains outstanding.

**Current installed continuation (2026-11-09), INCOMPLETE:** production current9
from d167b557a49c installed in the Debian overlay passed fresh/reopen and actual
keyboard lifecycle (Q25). Its real GitHub challenge expired unapproved;
`current8-debian/current9-challenge-expired.png` preserves that outcome. No
challenge or inference was replayed. Fresh consent is needed for authenticated
journey work; the next code must come from the actual installed app after the
user is available. The existing expired question is not account authorization.

Actual installed use exposed stale "account status unavailable" text after a
successful empty-account read. Source
`6cc3106edb21594e7a8d9ad85c4d7b583dd8ae4d` clears it to the current sign-in/
account choice. TypeScript passes `account-status-types10.log`; clean
`stage-current10` builds with inventory SHA256
`cae48b95b9ef6b71f67637a01232c070dd671be6bd847c1d706b1f4e689f1b23`.
Actual installed `current10-account-status.png` proves the correction, without
renderer injection. `current10-upgrade.log` verifies exact-prior activation while
old executable/profile/keyring/root helpers stay unchanged; old normal keyboard
Quit, updated actual executable, retained format100/zero runs/commands and normal
new keyboard Quit/externally joined app/backend/PG pass in
`current10-reopen-final.log`. All are under
`q25-package/current8-debian`. An overbroad fixture hash assertion included
`backend.key`, which intentionally rotates per native bootstrap; its failure
stays in `current10-reopen-inspect.log`. Corrected validation preserves every
durable profile/credential/signing key and checks the fresh bootstrap boundary.
The earlier uncompleted Quit attempt focused a required blank form while scrolled;
no Fountain host request was sent. Verified toolbar focus then normal Quit passed.
These are installed UI/update/lifecycle facts, not funding or delivery completion.
On the user’s explicit retry, the same installed current10 was reopened at
SSH22209 with its original profile/keyring and a fresh unlocked-collection check.
A new GitHub challenge is pending; no account/funding/write authority is inferred
from the request. Actual app/backend/PG/GUI/keyring/bus remain running for that
consent. Do not start another app or replace the challenge without recovering
its UI result. Next independent work is Q19 native captured-controller
launch/withdrawal/retirement integration.

INCOMPLETE — actual Q25-installed `stage-current5` (engine `ce47b02c6ab16a5c85c6a46cbaf1c4d883bbfe23`
plus its recorded docs-only patch) now proves real GitHub OAuth, encrypted desktop
credential save, keyboard fixture-repository navigation, normal Quit and retained
credential reopen/authenticated read without another login. GitHub identified the
approved account as `sodaos`; no identity was substituted. Evidence under
`q25-package/debian-current5`: `keyring-login-state.png`, `repository-opened.png`,
`credential-reopened.png`, `credential-read-result.png`,
`credential-{quit,final-quit}.log`, `gui-credential-reopen.log`.
The first expired code and approved-but-unsaved attempt remain retained. The guest
check initially started an empty-passphrase keyring without a default collection;
a fixture passphrase created its actual login collection, verified through Secret
Service before the successful approval. No plaintext credential was read or
logged. Normal final Quit joined app/PG; the existing guest is off, original profile
and saved account intact. No inference, funding or provider repository write
occurred. Full setup/accepted inputs/funding, automatic delivery/adoption and
installed custody/revocation/worker recovery remain outstanding. Q24 is unrelated.

```text
Execute through Q26 — Installed GitHub desktop product journey. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q26 despite the document's historical paused snapshot; it does not authorize work beyond Q26 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q25 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q26. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q26:
Install the Q25 app and prove real GitHub sign-in/connect, repository selection, reviewed setup/accepted inputs, explicit funding, own-issue automatic work, independent review/correction, real CI/merge and external PR adoption. Include actual keyboard/shared UI, minimize/restore/reconnect, failed-status behavior, Quit/second-launch/restart/sleep-wake, provider revocation, role/source withdrawal, physical execution-unavailable/retry and real installed custody/retirement/reconciliation. Reuse earlier component/connected proof and test only the changed installed boundary plus its complete defining product journey. No seeded approval/phase facts or development executable may stand in for the installed path.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q26, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q26, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q26; do not start Q27.
```

<a id="q27"></a>

### Q27 — Installed Fountain desktop product journey

**Active implementation (2026-11-10), unverified:** the desktop now has explicit
issue-only OAuth consent/refresh and a distinct retained profile-proof enrollment.
Canonical Fountain adds `Grant.Kind` (legacy default unchanged), migration
`v17g_add-desktop-issue-grant-kind.go`, separate public issue-grant routes and
`desktop_issue_collaboration.go`. These routes expose only plain-issue snapshots,
prepared human create/comment/edit/state/lock operations and original journal
lookup/cancel; existing native transaction services recheck current OAuth,
enrollment and issue-unit permission. They expose no controller/source/PR routes.
Factory's `fountain_provider/{enrollment,product,issues}.rs`, `fountain_provider.rs`,
`fountain_oauth.rs`, desktop `fountain_signin.rs`, login UI and Go
`native_fountain_issues.go`/the five existing human writers bind captured request,
original deadline, host digest and causal receipt. Existing captures permit
lookup only; missing remote rows never authorize another send. Issue-only
capabilities deny PR/check/code authority. All edits are source-only, uncommitted;
no process inspection, execution, network, inference, build, test or install ran.
Dependency snapshots now carry an explicit issue-only decision through the native
loader, hiding PR dependency targets even when the account has broader access.
Withdrawal permits original journal lookup but refuses new preparation facts.
The Q17 shared external-adoption source path is now present with its recorded
limitations; installed issue-only qualification and the complete Q27 journey
remain open. Older notes below that
say the public issue-only binding is absent describe the preceding checkpoint.

**INCOMPLETE — source-only continuation (2026-11-10), unverified.**
`frontend/desktop/fountain-login.ts` now rejects stale sign-in, refresh,
enrollment and account-read replies after runtime/interaction/visibility changes.
Unknown account status disables enrollment/controller actions; expired, locked
and withdrawn accounts cannot enroll. Read logins disable controller selection
and operation authorization. Account removal cannot silently select another
account; refresh choices reflect current state, and repository edits clear the
old enrollment message. Native host authority and retained commands are unchanged.
Owned edits are that UI file and these existing task/decision records, alongside
all prior unverified Factory/Fountain edits. No checks, builds, installations,
launches, inference, provider effects, process inspection or commits ran. The
installed current59 inventory, stopped profile archive, original PR3/candidate,
eight Fountain minutes and uncertain operations below retain their existing
scope; no current process state is inferred.

Remaining implementation includes native desktop issue-only authorization and
transport (Q20's private host capability is not desktop authority), plus Q23's
shared external-origin/preparation workflow. Full review/correction/check/merge
and installed lifecycle qualification remain open. Next implement the public
issue-only native binding through the canonical capability/journal owners with
code/execution/publication still unavailable to that grant; preserve old
enrollment identities. When execution resumes, recover the existing profile,
grants/preparations and original operations before the installed journey. Do not
repeat planning, candidate transfer or uncertain writes to replace evidence.

**Active installed execution recovery (2026-11-10), INCOMPLETE.** Current57
(`6dd064f6a05590a83b194cb94c80f5efbb21aedb`, inventory
`de9cc15829fb08dcc7230d03359cf2a3d7da0f0adeb92d37ea8c5cf327279dd9`)
and canonical Fountain `53b44129f29ed99c8a92bf63f52cb9deb2a1897d` now prove
actual installed OAuth/control enrollment with lost-reply lookup, native setup,
explicit 60-minute Muse funding, automatic original issue #2 acceptance,
real Architect/Builder and candidate export/conditional transfer to PR #3.
Retained evidence is `q25-package/fountain-installed58/` (host/TLS fixture),
guest `q28-format102/profile`; original acceptance
`dcde07279c4c9ff3bf529bf60`, root `560438c680ceeb9926b2091abcd4bfd5`,
Architect `1e5cfc8d07b78ad1e631543728f241d3`, Builder
`2fbb50344c73b4994cf484d7c12824c8`, candidate
`97c80b72387cccb31110d211111cf285fb5faf40`, base
`a2bdc068fc2244b57e48dc7c87aaf9807faed9b3`, publication
`35a3a6d8c04c15dad7e3e8c90b0776e6`, native branch/PR commands
`28bb12fed515c04e637f45656fa7f389`/`c34f20ebde6fee9d0dba643c70d623e1`.
Actions task58 reports success on this candidate; retain step/log proof before
calling CI qualified. Eight minutes charged; no repeated planning/Builder/send.
Independent review preparation `f11a147402085e4de97eb3814` has no native
constructor: the original profile has 64 journals, 62 confirmed physically
retired, and the storage guard counts history against new capacity. The Rust
fix counts unsettled history using the existing validated retirement reader,
preserving every journal and the 64 limit. Cargo check passes; installed
qualification remains next. Expired host grants and original preparation
deadlines cannot renew. Preserve the completed candidate/PR and resume only
fresh authorized review after installation. No appliance is involved or claimed.

The existing real native integration check now passes 64 exact stop-before-start
fences, delayed-constructor refusal, different-workspace refusal, actual ready
setup despite retained terminal history, and original-fence lookup after restart
(`q25-package/fountain-installed58/preparation-fences3.log`). All check owners
joined; no model or provider write ran. The receiver records a terminal journal
only when its original request directory never existed; ambiguous existing
journals remain refused. Current58 was built from clean `21c581a` but is not
installed: package the additional no-start fix as current59, then settle the
original waiting preparation without renewing it. Current57 and the host/runner
fixture remain running idle; preserve original publication and eight charged
Fountain minutes. Review-only continuation for ordinary published candidates
still needs the existing explicit funding owner extended before fresh review.

**Recovery checkpoint after owner cost concern (2026-11-10):** no further paid
inference or long qualification runs started. Verified native fixes committed
as `21c581a` and `5147a4e`; current59 from clean `5147a4e` is actually installed
(inventory `646f35bd1dc352b71aa28387bbf5b7bf766e99086b3eee3109ae264319ad72da`).
Reopen retains 26 reconciled runs and zero pending judgment commands. The
confirmed stopped profile archive is
`q25-package/fountain-installed58/current59-stopped-profile.tar.gz`, SHA256
`cf8e3ef2b91266aed294840c721854c5015b61e318672e3fdabd7b5f7a538d81`;
the earlier current57 archive overlapped reopen and is explicitly unqualified.
Actual Actions task58 log is retained in that directory's `ci/task58.log`:
it fetches/detaches exact candidate `97c80b7` and the greeting check succeeds.
Ordinary-publication review continuation remains an **unverified owned edit**
in `pkg/factory/{retained_publication.go,control/publication_retained.go,
control/publication_children.go,service/work_controls.go}` and
`pkg/store/{factory_retained_publication.go,factory_publications_test.go}`.
Compilation passes; existing disposable PostgreSQL integration check fails
(`review-continuation-pg4.log`): ordinary fixture allowance/publication remains
active. Its PG is stopped. Next executable action: settle the ordinary fixture
through the existing lifecycle, rerun this affected check, then qualify the
explicit review-only continuation against the retained installed PR without
replanning, rebuilding its candidate or republishing. Do not treat these edits
as verified or extend old grant/preparation deadlines. Installed current59 is
idle; Fountain host check session44503 and runner33777/tunnel remain owned by
`fountain-installed58/{host-check.sh,runner.sh,ci/process.pid}`; recover before
effects. Q24 still lacks its authorized appliance; other outstanding scopes
and Q30 completion criteria remain unchanged.

Actual installed control/preparation/restart/withdrawal now passes current37 in
`q25-package/fountain-ui37c-journey.log`; exact inputs, original native and host
receipts, joined shutdown and limits are in Q19 above. The shared UI captures
separate host control, local workspace consent and role scripts without funding
inference. Full paid work→candidate→publication→review/check/merge and adoption
remain unfinished; this preparation evidence does not close Q27.

The installed PR reader also passes `q25-package/fountain-ui36e-journey.log`:
canonical Fountain132fbe0d8bbe7ecd8d1279f022f2cd2bb8d8a9de creates a separate
repository, file/branch commit and PR through authenticated APIs and its real
hook server. No Factory phase facts are seeded. The app selects that enrolled
repository, lists PR1 and preserves its body/conversation; privileged actions stay
held (`pulls-current.png`, `pull-detail.png`). Repository1060, actor2, PR id13,
base6da7bbc5eb951b3bc416e52a24b5032da28320c8 and
heada943d3782556be9b2758c06b82422f9aa0c3b465 are retained in `reader-fixture.json`.
Refresh, exact enrollment replay, withdrawal/inactive replay, credential removal
and final Quit pass; every owner joined. Actual assets are current35, input
cbd065b plus `current35-source.patch`
(53072a0b75a618ba2dc35074d6f53864ec9cd3213eac49b8e7205cc6ec690ff0), inventory
159ec61f08cbac83b9e853630255e1c967aab3b63547b33b4d04fc02d3974f83.
Current35's original repo1 list correctly refused contradictory merged/open
fixture facts. Attempts36–36d retain authentication/permission/status/hook
refusals; no old effect was adopted or replayed. The fresh fixture leaves that
history intact. This qualifies installed basic PR browsing, not a full delivery,
installed appliance, issue-only scope or security closure.

Installed shared-reader increment (2026-11-10): production current34 and
canonical Fountain `a08934cf0e2ba3421532c37eaee9754cd4f06e15` pass
`q25-package/fountain-ui34-journey.log`. The installed executable, bundled Go/
PostgreSQL and real XTest input show the selected enrolled repository in shared
Feed/issues; original issue text/comments remain verbatim. Local controller/
environment actions stay disabled. Native OAuth uses explicit protocol2 issue
scope; a lost enrollment reply is recovered by lookup, explicit refresh retains
its scope, and normal Quit/reopen preserves profile/keyring/signer hashes.
Original enrollment00edfc8f0851dad912710b760ccbe611 and profile
0dce24a07185654a94b2b41b832f882c remain retained. Exact replay after refresh,
withdrawal/inactive replay, credential removal and final Quit pass the host's
three-enrollment/one-refresh assertions. All app/host PG/Mutter/keyring/bus
owners joined. Current34 exact inputs/inventory are in Q19. This uses the same
compiler-hidden recipient view as current2, not an appliance or clean VM; native
execution is explicitly unavailable in this browsing fixture. Earlier32 failed
on fixture consent-scope mismatch;32b read successfully then its input harness
exited on missing xdotool. Both original roots/logs and joined shutdown remain.
No paid inference or original grant was replayed to replace that missing evidence.
Full Fountain execution/publication/intake/adoption remains unfinished.

INCOMPLETE — the installed login/enrollment/lifecycle slice passes; the full
Fountain delivery journey remains outstanding. Actual installed app source
`72dadae8fcf4fc218b371b839b63cdf9e8b74ac9`, immutable
`/home/vince/Projects/q25-package/stage-current2`, and canonical host
`e5bca684cdad387b2debcb0d23c38ce88236e0ee` pass
`q25-package/fountain-ui2/journey.log` using the normal installed executable,
production embedded UI and bundled Go/PostgreSQL. Real XTest keyboard and mouse
input proves configured TLS-host OAuth/account capture, one committed enrollment
with a lost reply, original-command UI readback, provider refresh, Quit/reopen
with the original profile/keyring/enrollment, exact replay, withdrawal, inactive
replay, local account removal and final Quit. Command
`565d402ec14da213d9ae832e4a5a0fb2` and profile
`fd603439a25a8c024594153ff80b5dbb` remain retained;
`before-restart.sha256` verifies unchanged profile/enrollment capture. The host
asserts three enrollment sends and one refresh; readback never sends a second
enrollment. Screenshots and `input.log` retain the actual views/inputs. All
own app, PostgreSQL, Mutter, keyring and bus processes are joined; the local
account is removed and host enrollment remains withdrawn.

The recipient filesystem view hides all PATH copies of compilers/interpreters,
headers/toolchain roots and the developer checkout. It is a scoped bubblewrap
check on the real host, not a clean VM or installed Fountain appliance. The first
UI attempt typed an incomplete public address and made no OAuth/enrollment
request; its failed log/profile and clean shutdown are preserved in
`fountain-ui1/`. Corrected keyboard pacing and clipboard comparison verify the
exact public origin before sign-in in `fountain-ui2/`. No development/native-check
executable, renderer injection or seeded product phase substituted for the app.
Actual source/setup/funding, placement, upload/publication/review/check/merge,
external adoption, issue-only collaboration and the remaining installed recovery
gates still need their implemented host/runtime authority.

```text
Execute through Q27 — Installed Fountain desktop product journey. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q27 despite the document's historical paused snapshot; it does not authorize work beyond Q27 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q26 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q27. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q27:
Install the actual Linux app and prove configured-host Fountain login/enrollment, source/setup/funding, local work, candidate upload/publication, review/correction/check/merge and external adoption. Include placement/competing-controller refusal, revoked/expired grants, issue-only collaborator scope, account/repository navigation, Quit/restart/wake and installed credential/capability retirement/recovery. Use installed app/host assets at recorded exact revisions. Reuse prior host/connector proof without promoting it to installed qualification or requiring a second defining implementation.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q27, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q27, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q27; do not start Q28.
```

<a id="q28"></a>

### Q28 — Retained upgrade, interrupted recovery and updates

**GitHub/Muse installed update slice COMPLETE (2026-11-13):** item6 now joins the
retained real active-worker upgrade with current107 migration/refusal, installed118
Muse1.4.18 acquisition/activation/cached reopen and hard-interrupted safe
uninstall/reinstall. Existing app/backend captures retain their original paths;
global execution-service upgrades require quiescence and refuse live ownership.
Original and disposable retained profile/keyring bytes remain unchanged. No paid
inference or GitHub call was repeated. [Exact ledger and limits](../untangle-codebase.md#githubmuse-installed-updates-completion-2026-11-13).
This supersedes the historical unverified notes below only for these checks.
Current candidate120 release inputs, installed activation and dependency
run43363163689 now pass their scoped checks in item7; its ordinary security work
remains open. Whole Q28 stays open for other consumers and required broader
composition; no Fountain or broad security gate closes here. The current
[completion ledger](../untangle-codebase.md#scoped-githubmuse-completion-ledger-2026-11-13)
distinguishes real active-worker evidence from controlled migration/tool races.

**Current scoped GitHub evidence (2026-11-11):** actual active Architect upgrade
preserved captured executable/intent/deadline and then completed, followed by the
next Builder (goal26-active-installed-update.json). Actual installed provider
acquisition/selection advanced a fresh credential-free cache from retained1.4.14
to verified1.4.15; cached reopen/manual recheck passed, both hashes preserved,
zero roles/assignments/product commands and normal joined Quit. The existing
active recovery ledger records source/build/profile/receipt scope. This does not
qualify reference-complete older-bundle retirement or whole Q28.
The actual retained Muse inputs are only previous1.4.14 and current1.4.15, as
required by freshness.md. No excess older unreferenced CLI bundle is established.
Q28 requires preserving captured app payloads; deleting old app releases is not
a prerequisite. General unknown-profile cleanup remains unavailable and must
not become a speculative registry or an invented installed qualification gate.

**INCOMPLETE — source-only continuation (2026-11-10), unverified.** Format104
adds the missing database payload contract for Q15's captured review submission
retry (2 MiB for that command only). Fresh schema and transactional103→104
migration share one constraint; historical bounds are checked first. The marker
also refuses older writers that would ignore new continuation/retry meanings.
No historical command, reservation, outcome, deadline or authority is rewritten.
Native PostgreSQL startup now reuses a valid retained password when interruption
preceded cluster creation; password reads are bounded/private, absent retained
credentials are not recreated for an existing cluster, and existing partial or
symlink data paths are refused without reinitialization.

Owned edits: `pkg/store/{schema.go,schema_command_dispatch.go,README.md}`,
`lib/desktop-runtime/src/database.rs` and existing task/decision records, alongside
all earlier unverified changes. No checks, migrations, profile opens/copies,
builds, installs, processes, inference, provider effects or commits ran. Existing
schema93/standalone/installed evidence below retains its original scope and does
not qualify format104. Active-run/update activation and whole Q28 remain open.
Next, when execution resumes, recover existing owners/receipts and use disposable
copies for the existing concurrent migration/current reopen/exact prior103 and
unknown105 refusal journey, unchanged row/profile hashes, and interrupted
password-before-initdb recovery. Then qualify actual installed active-run,
provider freshness/download/status activation and uninstall preservation; do not
replay uncertain effects or inference to supply missing evidence.

Current45's actual101→102→103 retained activation preserves all19 runs,
67 judgments,121 minutes and original uncertain outcomes. Exact prior installed
current43/format102 backend refuses103 before application/adapters; every public
table and marker matches before/after. `q28-format102/prior102-installed-result.log`
and original source-copy file hashes pass; copied PG joins. Actual installed
merge/closure uses the new explicit command and original candidate, without new
inference. Rate-limited UI readback and active-worker/update-delivery gates remain
open. Current45 app/backend/PG joined normally at09:58:18.

Actual installed current43 on the offline `/home/factory/q28-format102` copy
qualifies101→102, exact prior installed current42 backend refusal and current
reopen. `prior-installed-result.log` and before/after table fingerprints prove
refusal unchanged; source-copy file hashes are unchanged after both opens.
All19 runs/67 judgments/121 minutes and the original unknown branch remain.
The copied PG used for prior-writer refusal joined; current app/backend/PG remain
open for Q26's non-inference merge recovery. Format103's disposable concurrent
102→103/prior102/unknown104 check also passes with all75 table hashes unchanged;
installed activation is pending. These are retained-store checks, not active-run
upgrade or full update-delivery qualification.

Format102 now fences writers that would ignore the setup decisions captured by
fresh retained-review funding. `q28-migrate/retained102/check.log` passes actual
concurrent101→102/current reopen, all75 public-table hashes unchanged, exact101
writer refusal, unknown103 refusal unchanged, unchanged original-copy files and
joined copied PostgreSQL. No model/effect adapters. Current42's actual installed
upgrade, sign-in/reopen, old candidate/unknown receipt retention and successful
new provider execution remain scoped evidence in Q26; all original profile files
are preserved. Earlier attempted active-inference upgrade did not run: its new
judgment failed catalog authentication and was retained/charged once. The later
current40 activation preserved a live app/backend after that judgment had ended,
not an active worker. Active-worker upgrade and installed dependency/release
delivery remain unfinished. Do not replay that failed judgment for missing proof.

Format101 fences older constructors that would ignore captured host preparation
grants; it grants no historical command authority. Disposable
`q28-migrate/retained101/check.log` passes concurrent100→101 migration/current
reopen with all75 public-table hashes unchanged, exact prior100 writer refusal,
unknown102 refusal unchanged and unchanged source-copy files. Copied PG joined;
no provider/model adapter. Original retained100 evidence remains valid at its
stated revisions. Whole installed/active-worker/provider/update scope remains.
Actual current36 retained-profile upgrade/reopen is also qualified in Q26:
all17 settled run rows, original receipts,114-minute charge, profile identity,
password, signer and keyring survive100→101. This does not qualify upgrade while
an inference worker is active; those original workers had already settled.

Scoped uninstall qualification on the actual Debian recipient now passes in
`/home/factory/q28-uninstall29/{result,install,unknown-refusal,uninstall,uninstall-replay,reinstall}.log`.
It installs current29 in a separate prefix and uses offline copies of the original
profile/keyring, never opening those copies. Exact-bundle uninstall removes only
launch entries; unknown digest refusal, original uninstall receipt replay and
same-bundle reinstall preserve every copied profile/keyring file hash, payload
inventory and unrelated sentinel. The first verification assumed a versioned
payload directory; the actual fresh install uses `lib/factory`. Original successful
uninstall and receipt were inspected before continuing only verification/replay.
No original profile, active-run capture or execution service was removed, and no
model started. This qualifies safe uninstall/reinstall, not pending active-run
upgrade/provider delivery or whole Q28.

The Q26 workspace correction requires changed root-owned helper bytes. Execution
installation now admits an explicit exact-prior manifest digest, preserves that
manifest and the exact target before replacements, preflights every file and
adopts only captured prior/current bytes after interruption. User, permissions,
paths and unknown edits cannot change implicitly. Actual-root upgrades require
the app to Quit, quiesce broker activation and refuse active services or retained
roots; the prior socket is restored on refusal. Under `q25-package`,
`workspace23-upgrade-{unknown,human,interrupted,current,current-unknown}.log`
qualify unchanged unknown/human refusal, SIGKILL after helper replacement,
exact-prior recovery, preserved prior receipt and current replay. Actual guest
`workspace23-active-upgrade-refusal.log` proves the running installed app, socket,
helper and manifest remain unchanged on refusal. The no-model workspace check
temporarily exercised the changed helper and restored its exact original bytes.
Actual quiescent current24 activation passes in `current24-upgrade.log`, preserving
prior manifest6a0c623fd928822a3e3d0eb327ed37357b7ca521d2e169291fa599955cde4454
and selecting helper manifest51c479e3be06fb1047db62f270df4646aaf2268219fd7c5788ea8ed419b3c97f.
Current25 exact-prior app activation/reopen preserves those helper bytes and all
durable credentials/profile/signer. Active-run, dependency delivery and broader
Q28 gates remain outstanding.
The first production current23 activation upgraded only the app and then safely
refused unchanged helper manifest6a0c623fd928822a3e3d0eb327ed37357b7ca521d2e169291fa599955cde4454:
the empty runs directory retains the broker's root-owned0600 `.lock`. Preserve
that metadata and acquire its existing lock while checking for actual roots;
never treat it as a run or delete it. Original logs and refusal are preserved;
current24 recovered that exact partial activation as recorded above. No uncertain
original operation was retried.

Additional scoped format check: `q28-migrate/retained100/check.log` and
`unknown-check.log` prove actual retained99→100/current reopen, exact prior99
writer refusal, unknown101 refusal unchanged and current recovery. All75 public
table hashes and original Q15 files are preserved; the copied PostgreSQL owner
is joined and no provider/model adapter exists in this check. Format100 preserves
finite merge-only grants separately from closed inference. Whole installed
upgrade/active-worker/update-delivery scope remains outstanding.

Installed current/prior/current upgrade slice passes in
`q28-migrate/installed-current7/`: a disposable qcow2 overlay of the stopped
Q25 Debian13.7/systemd257 guest preserves the original disk/profile/keyring.
Production bundle source `63b9b1dea6f7466d38aaca05a81c4d1d763ba954` is clean;
Go1.27.3, Rust1.99.1, Bun1.4.4 and official PostgreSQL18.6 inputs are captured in
`q25-package/stage-current7/build-inputs.json`. Inventory digest
`cbd7f44bc3c075afa3371874dc90ace13a34a86790f22b4a4dead0e5f50ede20`
upgrades exact prior `8860ca9427688f29385a9f3abbcb73944c04a3f26378daf7768ef2ab602f9f5b`.
`upgrade-check.log` proves unknown-prior refusal, exact-prior upgrade/replay,
launcher activation and unchanged live prior executable. Normal Quit joined
old app/PG; current installed reopen migrated the copied profile to99 with
76 public tables, zero runs/commands and original saved account visible.
`schema-read.log`, `prior-refusal.log`, `final-reopen.log` and screenshots prove
exact prior installed backend refusal, usable current reopen and normal Quit.
All original encrypted keyring files remain byte-identical through that lifecycle
(`shutdown.log`); guest shut down after joined app/PG. This qualifies installed
app/backend/profile activation and credential preservation, not active-worker,
provider-upgrade, release-publication or full installed delivery gates. The bundle
predates the subsequent preparation-recovery change; it is not evidence for that
change. Existing marker-only98→99/table-preservation/prior-writer refusal remains
in `q28-migrate/retained99/check.log`; originals were preserved.

Factory `c4e3282` advances the domain format to 98 for immutable controller
references. `q28-migrate/retained98/check.log` proves marker-only 97→98/reopen with
all 75 retained public-table hashes unchanged; `prior-writer.log` refuses the exact
97 owner, with unchanged before/after table+marker snapshots. `current4.log` proves
original stopped-profile hashes unchanged and copied PG joined after affected
checks. These disposable copies grant no historical command new authority.
Installed format-98 and active-worker/provider update journeys remain outstanding.

Factory `3f5eb86dae65f30979c759ede67cbba6a3c260d9` advances the store format
to 97 for the new non-executing publication owner. This prevents older writers
from silently ignoring that binding. The 96-to-97 step changes only the marker;
it renews no command, operation, deadline or allowance. Existing real native PG
migration/concurrency/rollback/unknown-bound checks pass in
`q15-retained-publication/store97-check.log`. On a disposable copy of the actual
Q15 store, `q28-migrate/retained97/resume.log` proves 96-to-97/reopen with all 75
public-table SHA256 values unchanged and the original stopped database files
byte-for-byte unchanged. `refusal.log` proves the exact prior `c5561bf` writer
refuses 97 without changing rows/marker; the actual prior installed app also
failed to become ready and Quit/joined on another copied database. Its initial
window capture is not proof of a rendered final error message. The first probe
used the wrong database name; `check.log` is retained and the existing copy was
resumed using the native owner's actual `postgres` database. All owned checks
joined. The real Q15 original remains untouched at its retained marker; a normal
current writer can migrate it after this copied-profile qualification. This
does not qualify an installed format-97 app upgrade, active-worker/global-service
upgrade or update publication; those broader Q28 requirements remain outstanding.

INCOMPLETE. App installer implementation `d4d4de54753570710ef71dded61dd5d7a4a4aabe`
adds exact-prior upgrades to separate versioned payload paths, launcher-last
activation, captured uninstall of verified launch entries and exact reinstall.
`/home/vince/Projects/q28-upgrade/{upgrade-check.log,uninstall-check.log,restore-check.log,install-regression2.log}`
passes real SIGKILL during upgrade copy and after launcher unlink, exact
unknown-prior/current handling, capture replay, changed human-entry preservation
and restoration of the original versioned selection. A normal prior installed
app stayed alive on its unchanged original executable during activation; the
reopened app/backend/PostgreSQL used the new installed release with the same
disposable profile identity (`active-exe-{before,current}`, `gui/current-active.png`).
Final app, PostgreSQL, GUI/keyring/bus and both clean Q25 VM boots are joined.
The first X11 observation failed; a later check-owner edit caused a shell read
failure. Those failed checks and joined cleanup are retained, not product passes.
No inference or provider write was repeated. Original profiles and stashes remain
untouched. This qualifies app payload/launch-entry recovery, not active worker
upgrade, execution-service replacement/retirement, old/schema-93 migration,
credential/draft/pending-effect reconciliation or dependency publication. Those remain required.
Installed Muse update status/cancellation implementation
`3cb3e3ade2910725eb09d5e1ab6d237cb8f677a3` passes the actual normal installed
app in `q28-upgrade/provider-ui/result.log`: offline refusal, manual check,
real metadata-I/O cancellation by window Close, second-launch restore,
online verified acquisition/manual recheck and exact cached reopen. Screenshots
`{checking-before-close,interrupted-status,online-verified,manual-verified,cached-reopen}.png`
show current failure/progress and latest/selected/last-verification facts.
Muse `1.4.14-R7309.1`, 414927192 bytes, SHA256
`0809aac7cb58d18f5022b6d05e02aa1974683c0ec430e5f04d25b60ed17de2da`
was acquired into a private profile cache with no launcher/login in its private
home. Every phase retained zero runs and zero product write commands. Actual
installed assets use the final production native executable with the existing
Go/PostgreSQL payload; `provider-checked-source2.patch` and the bundle input's
diff digest bind the checked modifications to source parent `9652306`.
This is an installed qualification bundle, not release promotion or an active
worker/new-upstream-release upgrade. All owned GUI/PG/keyring/bus/proxy processes
are joined. Production build, typecheck and boundary checks pass. Full provider journeys are not
blanket prerequisites; the approved Q15 publication action can proceed independently.

Installed retained-store checkpoint `2c0cffbe7510e34ac985255d2f0472d6bc21357f`
fixes actual acceptance of an unknown command-payload CHECK. Writer/migration
opens compare PostgreSQL-normalized frozen prior/current bounds before DDL and
after upgrade/race recovery, preserving command identities/outcomes/fences.
`q28-migrate/store-check2.log` passes retained text/receipt, 68-upgrade,
concurrent-open/rollback and unknown-bound checks. Exact historical source
`8a6d7159d0cfcbb8017f7fc705c2dcbeb720e78d` created genuine schema-93 fixtures;
the normal installed app then passed `known93-fixed`, `unknown{93,96}-fixed`
and `interrupted93` in `q28-migrate`: known upgrade/current reopen, unknown
refusal with identical full catalog/rows/marker, verified-child kill after an
uncommitted ALTER, exact rollback, one backend during second launch and real UI
Retry to 96. Inactive opaque fixture credentials and held legacy command bytes
remain exact; no runs/assignments were created. Pre-fix bad-schema acceptance
remains retained in `s93bad`. All owned app/PG/GUI/keyring processes are joined.
A disposable Q01 copy also preserved its actual browser drafts, native identity
and withdrawal tombstone (`old-result.log`); its store was already 96 and is not
counted as schema-93 migration. This does not close active-worker/service
replacement, real pending provider-effect upgrade composition, retired-payload
cleanup or dependency/update publication. Q18/Q27 credential evidence retains
its scope; an opaque migration credential is not a live provider grant.

```text
Execute through Q28 — Retained upgrade, interrupted recovery and updates. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q28 despite the document's historical paused snapshot; it does not authorize work beyond Q28 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q27 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q28. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q28:
Finish actual installed app/backend/store/provider-tool upgrade and safe uninstall behavior with retained accounts/keyrings, old/standalone/schema-93 profiles, pending commands/drafts/approvals/effects and captured active-run executables. Prove concurrent/interrupted migration, old-profile reopen, startup reconciliation, source/candidate/receipt preservation and update activation without corrupting running sessions. Preserve exact known-prior/current/unknown constraint handling and never authorize historical unscoped writing from schema version or current target state. Qualify installed freshness/download/status races and owning dependency activation paths from Q02. Use disposable retained-profile copies for checks; do not delete original profiles, ignored evidence or worktrees.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q28, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q28, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q28; do not start Q29.
```

<a id="q29"></a>

### Q29 — Installed shared-component and host parity

**INCOMPLETE — source-only continuation (2026-11-10), unverified.** A concrete
shared policy confirmation gap is corrected in
`frontend/factory/work/role-settings.ts`: actor equality now includes the captured
Fountain operation grant, and save readback checks every submitted execution,
publication, creation, review, merge and resolution actor binding. A concurrent
grant/binding change therefore cannot be presented as confirmation of the
requested policy. Both consumers retain this one defining Lit owner; no cosmetic
fork or consumer patch was added. Owned edits are that file and the existing
task/decision records, alongside preserved prior unverified edits.
No builds, installs, checks, launches, inference, remote effects or commits ran;
no current process state is inferred. The current51 desktop and Fountain source
build evidence below remains historical and does not qualify this correction.
Next, when execution resumes, recover retained builds/installations, rebuild and
install the same shared source in both actual consumers, then demonstrate exact
grant confirmation/refusal, selected-repository navigation and current policy
options. Full installed parity remains open; no appliance stop/start requirement
is inferred for this shared UI correction.

Current correction (2026-11-10): the actual installed role settings still say
queue comparisons are unavailable despite Q13's verified same-repository owner.
The single shared Lit presentation now names same-repository comparisons and
keeps mixed-repository funding unavailable. Typecheck and Lit checks pass
(`q25-package/intake49-fixture/shared-role-{typecheck,lit}.log`). Rebuild/install
both consumers and verify actual navigation/policy behavior before Q29 closure.
Current51 now visibly shows the correction with the selected repository and
unchanged personal COMMENT policy (`q25-package/current51-shared-policy.png`).
Fountain consumer sourceaf73c91d283deeadcf67f0b4a44a3de2610671a2 also builds
the same shared code in `q25-package/fountain-shared51` with unchanged owning
repositories. Actual installed Fountain parity is still required; this build
does not substitute for it.

Outstanding. Visible parity requires both actual installed consumers and current repository permissions. Shared code/build work can proceed independently; do not invent a cosmetic correction or treat the missing appliance’s stop/start check as a UI dependency.

```text
Execute through Q29 — Installed shared-component and host parity. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q29 despite the document's historical paused snapshot; it does not authorize work beyond Q29 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q28 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q29. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q29:
Complete the selected shared-component parity requirement: make one smallest meaningful shared presentation correction if a real issue remains, rebuild/install both consumers and demonstrate the same visible behavior in Fountain and the desktop, with correct selected-repository navigation and current policy options. Preserve one defining UI owner and current provider permissions/capabilities. Reuse qualifying earlier evidence if it already proves the exact requirement at current revisions; do not invent an unrelated visual change solely to generate work. Include retained-data/installed behavior affected by the change and exact source/build/install references.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Keep working until this task’s entire ordinary scope is verified, not just a plan, partial fix, build or isolated component. Commit verified changes and update its existing Q section with exact commits, check/artifact references, evidence scope, remaining gates and next task; put detailed evidence in the existing decision log/handoff. Mark COMPLETE only when the full required journey and joined cleanup are proved. If already complete at current relevant revisions, cite that evidence and stop without replay or an empty commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q29, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q29, actual task reached, COMPLETE/INCOMPLETE/BLOCKED, commits/check evidence and any remaining blocker/next step. Stop after verified Q29; do not start Q30.
```

<a id="q30"></a>

### Q30 — Full finalization of non-Daybreak Factory work

**Current finalization status (2026-11-13): INCOMPLETE, not READY FOR DAYBREAK.**
The [scoped completion ledger](../untangle-codebase.md#scoped-githubmuse-completion-ledger-2026-11-13)
joins the actual Muse roles, delivery/automatic/external paths, installed update
and release evidence. Items1–4/6/8 close only their specified scopes. Items5/7,
live Strategist/Test Pilot qualification, Fountain/installed appliance/parity and
the13 broad security gates remain open. Explicit MCP root rotation is implemented
and native-verified at cc1e452, with its installed composition still pending;
installed authority/worker isolation/recovery gaps are ordinary
work, not Daybreak deferrals. No new model or provider effect ran to reconcile
this ledger. All mandatory Q30 outcomes still require evidence.

The following source-only fifteen-milestone ledger is historical; newer scoped
Q16/Q17/update/release completions supersede its dated absence statements, without
closing all-consumer milestones. GitHub execution does not reopen Fountain
qualification or weaken final gates. Retain the historical facts below verbatim.

**INCOMPLETE — source-only finalization/recovery ledger (2026-11-10).** Requested
ceiling Q30; actual work reached the source audit and Q15/shared-UI recovery
correction. This is a coverage audit of the current code and retained records,
not reverification of D1–D8/Q01–Q29 or a fresh release. The owner's implementation-
only restriction still defers execution and qualification. No formatter, test,
build, application, installation, process/Git inspection, inference, provider
request or commit ran. No new process or uncertain effect was created.

**Source correction in this pass:** `frontend/factory/work/retained-publication.ts`
now compares validated funding, merge-preparation and unsent-review receipts by
their fields, including nested source/limits, rather than JSON key order. The
same comparison keeps an equivalent saved request recoverable without changing
its command. `frontend/factory/api/work-response.ts` admits only exact 40- or
64-character hex commit encodings and the Go funding contract's 128-byte connection
bound. Neither change renews authority, retries a send or runs a model. Both
edits remain unverified and uncommitted with the earlier source-only work.

**Retained evidence boundary:** Q09–Q14, Q18 and Q20 retain their recorded
ordinary-scope results; Q01–Q08/D1–D8 retain their prerequisite scopes. Those
results are not broad product/security closure and were not rerun or checked
against Git objects here. The installed GitHub issue54/PR55 journey in Q26
retains candidate `54b82ef2a3f36bf767a463facaaa55e2cbbf007f`, independent COMMENT,
real CI, merge result `0954a2d9ef2f6a9343b20e178c3c224d49b5f28d` and its exact
153-minute ledger; it does not prove the outstanding correction/external/lifecycle
cases. Q27 retains Fountain worker→candidate→PR3/real check evidence at canonical
Fountain `53b44129f29ed99c8a92bf63f52cb9deb2a1897d` and installed current59
inventory `646f35bd1dc352b71aa28387bbf5b7bf766e99086b3eee3109ae264319ad72da`.
That build predates the unverified source edits; no reviewer run or full Fountain
merge is inferred. Canonical gateway `2e57559c0e4844baba861a86632d083192537ff3`,
ownership `e88b50dadb91b5ea4bb39dcf80307939d3270fed` and both original gateway
ancestors retain their existing Q18 references. SodaOS consumer
`af73c91d283deeadcf67f0b4a44a3de2610671a2` was not changed or contacted.

All **15 milestone outcomes remain pending**, with these concrete remaining
requirements; their original rows/history below remain intact:

| Milestone outcomes | Remaining ordinary work |
| --- | --- |
| T12-PLACEMENT | Q19's complete current-grant/competing-controller journey; Q04's local scope stays separate. |
| T09-NATIVE-EXECUTOR, T09-EXECUTION | Complete production/installed isolation, scoped custody, interruption/retirement and reconciliation evidence; source-only fixes cannot close them. |
| T10-GATEWAY, T10-PUBLISH, T10-INTAKE | Qualify Q19/Q21/Q22 changes through complete admitted Fountain work/review/correction/check/merge and recovery. |
| T11-INTAKE | Qualify Q16's post-I/O/policy races and the complete automatic GitHub delivery/correction journey. |
| T12-GITHUB-PRS, T12-FOUNTAIN-PRS | Q17/Q23 now contain unverified explicit same-repository admission, real fresh planning without an initial Builder, external origin and exact-head preparation source. Broader source/fork adapters and automatic new-PR discovery remain open; qualify actual review/correction/CI/merge and retained recovery. No fabricated creation/Builder receipts. |
| T14-PACKAGE | Reconcile and qualify a fresh bundle with exact inputs/notices/integrity; latest Q25 request retains Q24's prerequisite. Older Debian13.7/Rocky10.2 x86_64 systemd evidence is historical. |
| T13-FORGE | Q24 is genuinely BLOCKED: owner confirms no replacement appliance. This prevents its installed appliance journey and shared Project stop/start. Never contact retired soda. |
| T13-GITHUB, T13-FOUNTAIN | Finish Q26/Q27 installed correction/external/lifecycle/refusal journeys. Public separately scoped issue-only login/enrollment/snapshots/writes/journal transport is now source-implemented and unverified; Q20 host evidence alone is not desktop parity. |
| T14-UPGRADE | Q28 format105 (external origins/typed source semantics, preserving the format104 command bound) and native PostgreSQL startup edits need disposable-copy migration/refusal/reopen proof. Existing desktop uninstall/upgrade code retains payload paths, and execution-service upgrade refuses active services; qualify active-run preservation and installed freshness/download/status activation using those owners. |
| T14-PARITY | Rebuild/install both actual consumers of the same Q29 shared policy source and prove selected-repository navigation, exact-grant confirmation/refusal and policy options. Appliance stop/start is not a prerequisite for the shared source fix. |

All **13 security gates remain Open**. Gates1/4 still need full Q15–Q17/Q26
workflow/automation evidence; gates2/3 need installed auth/IPC/custody/revocation;
gate5 needs complete Fountain placement/operation/installed lifecycle; gates6–12
need the production and installed recovery, isolation, tools, proxy, MCP/signing
and other-boundary evidence individually listed in the existing gate register;
gate13 needs the installed issue-only consumers. Ordinary gaps are not Daybreak
deferrals. No exact hacking-like check has been newly qualified or waived; this
is **not READY FOR DAYBREAK**.

**Release/decisions:** the dependency workflow source still schedules hourly
validation. Retained published run42742502789 at
`3afe351d99b0dd58bbe5065f958459e6ba4e2f2e` qualifies that source job only;
later scheduled run42789329677/574182f remains recorded below. These do not prove
current dependency freshness or installed release delivery. Existing production
packaging still owns architecture, PostgreSQL selection, notices/covered sources,
build inputs and bundle inventories; installers retain exact-prior activation
and user state. No new bundle, license inventory or update was generated or
promoted. Mixed-repository judgment funding remains unresolved/unavailable;
unsupported rules/providers and absent fork authority stay unavailable. Human
CONNECT history, accepted unknown historical causes and Q14's append-only
refinement decision remain unchanged.

**Recovery/next action:** owned edits are the Q15/Q16/Q19/Q21–Q23/Q26–Q29 paths
already itemized in their active records, the two shared UI files above and these
existing documentation records. Canonical Fountain's Q23 SDK/host edits remain
unverified; stashes (including `56669001735070eec7e9b381e6ac9e08ad3e3d4c` and its
unrelated README edit) are untouched. Original unknown GitHub publication
`0bc012940c247259280c0c90166c388c` and Fountain review
`f017525f77fd27f3aec3fa1a6811ec7a` remain fenced. No current process state was
observed: use Q27's retained owner/session/receipt record and stopped-profile
archive before any effects. When execution is permitted, first recover those
owners and run the existing no-model PostgreSQL retained-review continuation
check, correcting its fixture through the normal publication/root retirement
path instead of direct SQL fencing; then qualify saved-request/receipt adoption
in the existing shared DOM journey, followed by only the affected native and
connected checks. Do not repeat a model or uncertain send for missing evidence.
The active source implementation adds Q17/Q23 domain/control/store/admission,
typed native PR/merged preparation and shared selection UI, plus Q27's public
host/native issue-only binding. No processes or effects were started in this
continuation. Fresh external planning now uses the ordinary Architect packet and
original root allowance, with no initial Builder; recovery/withdrawal also
handles the absence of an initial Builder run. New owned paths include
`external_publication.go`, `control/publication_external*.go`,
`store/factory_external*.go`, `native_external_source.go`, typed candidate/merged
source and their existing consumers, `frontend/factory/{api,work}/external-pull.ts`,
plus Q27's host/native issue-only paths. Canonical SodaOS additionally owns the
new `internal/web/api/factory_pull_intake.go` and its existing intake dispatch
hook; Factory owns the matching event locator and durable readiness enqueue.
No owned checks/processes were launched, and earlier retained process state
remains uninspected. Next source action: address fork-scoped source/publication
admission at its native/host grant owners; a local consent flag cannot substitute
for exact head-repository read/write/execution grants. Keep those unsupported
actions unavailable. Q28's existing installer/tool retention owners
already supply source behavior; installed qualification requires execution,
which remains prohibited by the current instruction.
These are independent of the absent appliance. Preserve this queue; no
resubmission is needed to retain it.

Dependency publication increment (2026-11-10): verified commits through
`0c6f4d1c4526d8ea33c8a73ef62bf1b28c16348c` were published without force to
the current Factory default branch. Dependency validation is now deployed;
explicit run [42738186149](https://github.com/LevitateOS/factory/actions/runs/42738186149)
passed UI/analyzer and native configurations, then found two stale Go fixtures.
The completion-table test incorrectly pinned bootstrap95; schema/migration checks
own that version contract. The phase/retry test omitted the newly mandatory
selected-source plan opinion. Its declared store fixture now retains a finite
judgment source, capability-bound question, command outcome, consultation and
exact charge before advancement; the production admission gate is unchanged.
`q30-dependency/store-targeted2.log` passes both affected tests. All ordinary
checks in local `go-all.log` pass; its aggregate fails only because the supplied
native DSN also selects the separate three-lifetime PostgreSQL driver without a
phase. That invocation error is retained, not a native recovery qualification.
Correction3afe351d99b0dd58bbe5065f958459e6ba4e2f2e was committed and published;
actual [run42742502789](https://github.com/LevitateOS/factory/actions/runs/42742502789)
passes UI/analyzer, all native configurations and the Go/PostgreSQL suite.
The owning dependency job is now published and qualified at that exact source.
This does not close product or broad security gates.

```text
Execute through Q30 — Full finalization of non-Daybreak Factory work. Work in /home/vince/Projects/factory and only canonical owning repositories required by the task. Read AGENTS.md and /home/vince/Projects/factory/docs/development/factory-products/implementation-tasks.md, including owner decisions, mapped requirements and current evidence. This submitted prompt authorizes missing prerequisites and Q30 despite the document's historical paused snapshot; it does not authorize work beyond Q30 or resuming the old product queue.

First verify redesign D1–D8 and Q01–Q29 within their recorded scopes using actual code, exact canonical commits and retained checks. Read the latest completion/resume notes, not just the previous chat reply. If an earlier piece is incomplete, interrupted, has its own uncommitted implementation or lacks required evidence, resume the earliest such piece and finish prerequisites in order before Q30. Never infer completion from a status label, clean tree, commit alone or a later queued request. Inspect retained in-flight work and exact receipts before another attempt; a turn ending does not prove its processes stopped. If no handoff survived, recover actual state before new effects. Reuse successful checks unless a concrete change or unresolved risk requires rerunning them.

Task scope for Q30:
Perform the full finalization pass. Verify D1–D8 and Q01–Q29 from actual canonical code, exact cross-repository commits, current inputs and retained connected/installed evidence. Finish the earliest incomplete ordinary piece before proceeding; fix concrete integration/regression failures and prove the affected full journey. Audit coverage of every unfinished integration row, all 15 milestone outcomes, all 13 security gates and unresolved decisions against the current source/requirements; no ordinary task may disappear behind a Daybreak label. Reuse completed evidence; run broader end-to-end/build/install checks only where a final requirement or remaining risk needs them. Reconcile task/README/handoff/release facts, source references, notices, installers, updates and original uncertain outcomes. Preserve human text/status history and all unrelated edits/profiles/keyrings/worktrees/evidence. Commit verified fixes and record one concise completion ledger. Report COMPLETE only if no required product or security work remains and the full evidence supports that claim. Report READY FOR DAYBREAK only if every ordinary requirement is complete and the only remaining work is an exact justified list of hacking-like checks requiring a user-started Daybreak session. Otherwise report INCOMPLETE or BLOCKED with exact ordinary blockers. Claim full Factory/security completion only when every required gate, including any actual Daybreak work, has its own evidence.

Preserve human text, unrelated uncommitted/stashed edits, profiles, keyrings, worktrees and evidence. Follow the selected Go/Rust/Lit ownership and existing journals/checks. Missing authority or execution adapters keep affected actions explicitly unavailable. Fixture/source evidence cannot qualify connected or installed behavior. Ordinary security work stays here; only hacking-like checks require a user-started Daybreak session. Do not replay uncertain sends or paid inference to compensate for a lost reply.

Apply the final disposition in the scope above: COMPLETE only with all required product/security evidence; READY FOR DAYBREAK only when the sole remaining work is an exact justified list of hacking-like checks. Otherwise use INCOMPLETE or BLOCKED. Reconcile and commit verified finalization changes and the concise existing completion ledger; do not create work merely to obtain a new commit.

If an unavoidable interruption prevents completion, leave INCOMPLETE in the actual active Q section before ending: requested ceiling Q30, actual task reached, last verified commits/check artifacts, owned uncommitted paths, any running check/session or uncertain effect, and the exact next step. Preserve resumable state and join/cancel owned work safely where required; do not invent terminal outcomes. If genuinely blocked, record BLOCKED with the earliest blocked task and exact missing input/authority/fixture and stop dependent work. A later queued prompt must resume there; if the same blocker persists, report it without repeating effects, duplicating unchanged evidence or skipping ahead. Do not deliberately stop early expecting the next prompt to finish.

Final reply: requested Q30, actual task reached, COMPLETE/INCOMPLETE/BLOCKED or READY FOR DAYBREAK under the finalization rule, commits/check evidence and any remaining blocker/next step. Stop after verified Q30; do not start Daybreak work or another implementation queue.
```

## Unfinished integration and qualification

The rows below map existing A/T requirements to the current Q queue. Completed
source/native scopes are identified explicitly; only the named remaining
journeys are pending. These are not new architecture or a second queue. Reuse
recorded checks unless a changed boundary or specific unresolved risk requires
another run.

| Existing work | Remaining outcome and completion evidence | Dependency / existing evidence |
| --- | --- | --- |
| T06-CONNECT; A12–A15 — current desktop session | Q01 source/native session scope is complete with current diagnostics; historical crash cause remains unknown under the owner's clarification. Qualify real installed sign-in/startup/Quit, restart and sleep/wake in Q26/Q27. | Historical status conflict remains verbatim; current Q01 completion is separate. [Q01 evidence](../untangle-codebase.md#q01-completion-current-native-session-2026-11-08), [desktop/IPC gate](daybreak-security-handoff.md#current-gates-owners-and-closure-evidence), [human note](#preserved-human-status-conflict). |
| A01/A19; T09-EXECUTION — Muse typed planning and task results | Q08's live typed plan/two-task Builder, candidate/accounting/reopen passed. Q09's local native correction, cancellation, active-service/incomplete-receipt and interrupted-launch recovery cases passed. Finish actual connected model/review/publication composition in Q15 and installed recovery in Q26–Q28. Retain original failed runs and the historical encoding cause as unknown under the owner's clarification. | [Q08 evidence](../untangle-codebase.md#q08-current-native-journey-and-remaining-historical-attribution-2026-11-08), [Q09 completion](../untangle-codebase.md#q09-completion-standalone-launch-recovery-2026-11-08). The older `518ab9643f2a381dd81b4814df003979` failure is retained history, not the current typed-plan blocker. No source switch or weaker schema. |
| A21/A05 — real onboarding and accepted inputs | Q07's ordinary native setup, source bounds, comment/dependency acceptance, hidden/stale refusal and pending-consent recovery passed. Remaining: compose these inputs with actual authoring/delivery in Q14/Q15, merged-result preparation in Q11/Q15 and installed/browser recovery boundaries in Q26–Q28. Approval alone never substitutes for real preparation receipts. | [Q07 completion](#q07), [setup evidence](../untangle-codebase.md#q07-completion-connected-accepted-inputs-2026-11-08). Retain explicit refusal for legacy recovery lacking provenance. |
| A11/A01 — role funding and source lifecycle | Q03 configuration/admission and Q09 local source/role withdrawal/accounting now have evidence. Finish connected independently selected coder/reviewer sources, real model/tool confinement and paid consumer races in Q12/Q13/Q15; qualify installed lifecycle in Q26–Q28. Keep unsupported token-task execution unavailable; its missing task owner/early-stop receipt is not CLI-lane parity. | [Q03](#q03), [Q09](#q09) and security gates 7–11 below. Only Muse is currently offered; additional providers need explicit scope, not an inferred requirement. |
| A25 — judgment consumers and funding | Qualify real Feed admission, complete planning/advice/context-bundle selection, authenticated worker probability/choice/score consultation, contribution claim -> inference -> invitation/reply, same-repository queue tournaments and complete delivery judgment -> funded receipt/acceptance -> resolution/merge. Prove current source/policy/eligibility/withdrawal races, abrupt-crash recovery, long-input production Begin and installed accounting/replay. | Configuration, one real tool-free judgment and declared consumer cases already passed: [A25 correction/evidence](standalone-assumptions-audit.md#verified-corrections). **Mixed-repository tournament funding is unresolved**; remain unavailable until the owner decides. No mandatory TypeSafe/provider fallback. |
| A05/A21 — Feed authoring, refinement and graph | Finish connected/installed request -> judgment -> original issue creation and conditional refinement, with captured account/source, additional created slots, concurrent human edits, source edits/expiry and unknown-send recovery. Qualify native graph generation/delivery and funded prepared planning; retain exact creation/edit commands and human content. | A25 and current account/setup before dependent paid work; [Feed/planning corrections](standalone-assumptions-audit.md#verified-corrections). Declared native create/edit/restart checks do not prove real inference or provider authoring. |
| T06-GITHUB; A14 — permissions, revocation and rules | Q10 connected supported action/token/role cases, real read-only reviewer refusal, reader COMMENT, remote revocation and retained observer migration are verified. Qualify current branch/check policy races, nonempty/app-bound checks, test-merge evaluation and required-check changes in Q11, with installed admission later. | [Q10 completion](#q10), [exact evidence](../untangle-codebase.md#q10-completion-connected-permissions-and-retained-provider-evidence-2026-11-08); security gates 1/3 below remain open. The original stash and its unrelated README work are preserved. |
| A05/A15; T09-EXECUTION — live work controls | Q09's ordinary admitted pause/resume/stop/retry/takeover, withdrawal, current authority, stop accounting and retained recovery now pass their scoped checks. Interrupted-launch/lost-initial-reply recovery also passed; qualify shared Project stop/start in deferred Q24 and installed lifecycle in Q26–Q28. Keep actions explicitly unavailable when their adapters are missing. | [Q09 controls](../untangle-codebase.md#q09-active-admitted-controls-and-retained-muse-recovery), [withdrawal/lost reply](../untangle-codebase.md#q09-active-withdrawal-lost-write-reply-and-historical-fencing). No retired appliance access or rebuild is required to finish standalone Q09. |
| A04/A05/A07; T09-EXECUTION — complete delivery/review/CI/merge | Compose actual plan/Builder/reviewer/CI/publication/correction/merge phases without fixture-supplied advancement, model verdicts or synthetic CI. Qualify enabled merge/squash/rebase, exact candidate versus resulting commit and next-Builder preparation; actual provider approval/human-veto rules, pending reviews/inline findings, changed head/base/PR target/repository identity, permission withdrawal and interrupted/expired sends/first adoption. Finish definitive no-send retry generations and fresh authorization after expiry without renewing old authority or rerunning a model. | A01/A19, A21, A11/A25, admitted T09 execution and placement. Connected publication/COMMENT/merge components already exist; [A04/A07/A21 evidence](standalone-assumptions-audit.md#verified-corrections). Unsupported complex rules stay unavailable. Security D1/D3 remain open. |
| A17 — representative setup, network and resource recovery | Q06's ordinary larger builds, public/offline/DNS/download limits, capacity/waiter races, overlapping transfer/reopen and snapshot cancellation passed. Qualify these boundaries in the supported installed environment, including resource ceilings, low-space/network interruption and exact cleanup after lost outcomes, in Q25–Q28. Preserve historical refused/unknown captures; do not infer their outcome. Keep private registries unavailable unless separately admitted. | [Q06](#q06), Q09 recovery and [A17 evidence](standalone-assumptions-audit.md#verified-corrections). Do not re-list ordinary Go/Rust provisioning as absent. Broad security D3 still open. |
| A16/A18; T14-UPGRADE — freshness and update delivery | Q02's source/native sign-in/reopen, interrupted acquisition, release/active-run selection and real five-minute refresh passed. Remaining: publish/activate configured dependency jobs, qualify installed download/status/update activation and deliver updates through the actual owners of dependencies, SDKs, PostgreSQL and app payloads. Recheck official current inputs before new qualification/promotion while running work retains captured bytes. | Q25/Q28/Q30; [mandatory freshness requirements](../freshness.md), [Q02](#q02). Local job configuration is not deployed automation; cached/source proof is not installed updater qualification. Preserve launcher/login and still-referenced artifacts. |
| A20; T14-UPGRADE — retained schemas and recovery | Qualify older upgrades, retained schema-93 composition, concurrent/interrupted migration and installed reopen with all existing profile data, credentials and pending effects intact. Preserve known-prior/current/unknown refusal and exact journal/receipt identities; historical unscoped writing gains no inferred authority. | Standalone schema separation and redesign D3 constraint upgrade/reopen checks already passed; [A20 evidence](standalone-assumptions-audit.md#verified-corrections), [redesign record](../untangle-codebase.md). Wider migration qualification is pending. |
| T10-GATEWAY; security D2/D5 — Fountain host work | Finish configured-host desktop OAuth/refresh and old-install grant migration, withdrawal/expiry races and reservation first-read concurrency; central placement, operation grants/journals, candidate transfer/publication and automatic intake follow the milestone dependencies. Separately implement/qualify authorized issue-only collaborator capability and denial outside scope. Qualify selected-workspace navigation/policy options and shared host behavior. | Work in canonical Fountain/Forge owners. [Retained exact source/commits](fountain-gateway-review/README.md), [D2 and D5 closure](daybreak-security-handoff.md#current-gates-owners-and-closure-evidence). Existing read-only gateway/TLS/keyring proof grants no execution or publication authority. |
| A18/A22/A24; T14/T13 — release, installation and parity | Finish fresh architecture-matching payload/runtime/notices/distribution integrity and supported single-user systemd host matrix; actual installed desktop/provider journeys; interrupted install and retained-run-safe update/uninstall. Qualify shared navigation/components in Fountain and desktop, production keyboard/UI and physical execution-retry behavior, install/restart/wake, crash/reboot and upgrade/recovery. | Detailed dependent milestones below. Existing image/per-user installers and one installed execution-boundary fixture are implemented, not an installed product release. [A18/A22/A24 evidence](standalone-assumptions-audit.md#verified-corrections). |
| macOS host — desktop, storage, credentials and execution (selected: native macOS sandbox, not a Linux VM) | Done on macOS arm64: Go listener/peer admission (`LOCAL_PEERCRED`), desktop runtime with kqueue parent-death watchdog, PostgreSQL 19.0 source payload, login-Keychain credential custody, on-demand Muse download/verification of the official macOS release, `soda-native-process` macOS backend (owner-tracked session tree, kqueue exit, pinned executable) and Muse connector launch without `systemd-run`. In progress: the broker and worker units. Design: the per-connection broker runs from a launchd `inetdCompatibility` daemon on `/private/var/run/soda-factory/broker.sock`; in place of systemd templated units it starts a detached root unit host per unit that allocates a dedicated hidden pool user (in place of `DynamicUser`), tracks the tree by that UID, enforces memory/CPU/process ceilings, applies a per-unit Seatbelt profile (deny default, run paths only, loopback relay only), hands over pre-bound sockets and readiness, and records its identity for `stop`/`is-active`. Units read their real run paths in place of Linux bind mounts. Remaining after that: macOS installer, relocatable signed PostgreSQL payload, `.app`/DMG signing and notarization, and an installed desktop journey. | `soda-native-pg-check --supervisor`, `factory-credential-operation-check --credential-transport`, and `factory-native-mcp-signing-check ROOT HELPER muse-connector` / `muse-login` (one live Muse call) pass on macOS (commits `7e81f6b6`, `ebb89ce5`, `4466031d`, `99bb1bf3`, `cfeb8ff9`). |

## Security closure coverage

All 13 gates remain **Open**. These are verification obligations of the tasks
above and milestones below, not another implementation queue. Historical security
D1/D2/D3/D5 labels are distinct from completed redesign D1–D8. Exact existing
scope, source owners and evidence remain in the
[handoff gate register](daybreak-security-handoff.md#current-gates-owners-and-closure-evidence).

| Handoff gate | Owning remaining work | Evidence required before closure |
| --- | --- | --- |
| 1 — workflow/protection | Q11/Q15/Q26; T06-GITHUB | Reuse Q10's connected permissions, remote revocation and observer migration. Qualify remaining rules, full delivery and installed admission. |
| 2 — desktop auth/IPC | Q26–Q28; T06-CONNECT/T13 | Actual installed peer/instance admission, sign-in/Quit/restart/wake and withdrawal. Reuse Q01; retain the accepted unknown historical crash cause and human status conflict. |
| 3 — GitHub custody/revocation | Q26/Q28; T06-GITHUB | Reuse Q10's actual provider revocation/refusal and supported connected permission cases. Installed custody/admission remains required; local removal alone is insufficient. |
| 4 — security D1 automation | Q15–Q17/Q26; T11-INTAKE/T12-GITHUB-PRS | Eligible own-issue intake/polling/cursors/wake, no recursion or unauthorized spending, real full pipeline and admitted placement. |
| 5 — security D2 Fountain | Q18/Q19/Q21–Q24/Q27/Q28; T10 | Real configured-host login, migrations/revocation/expiry/custody, central placement and separately admitted operations. |
| 6 — native recovery intent | Q09/Q15/Q24/Q26–Q28; T09/A20 | Q09 ordinary standalone launch/reply/correction recovery is verified. Qualify connected delivery, installed worker/owner crash/reboot/Quit and remaining atomic candidate/outcome cases in the later pieces. Reuse Q09's exact retained evidence. |
| 7 — security D3 worker | Q09/Q15/Q24–Q28; T09 | Complete production/installed evidence for distinct UID/mount/worktree/role, file/process/keyring/session/network/quota/cross-run denial, scoped custody, bounded retirement, real finite task and durable reconciliation. Reuse Q05/Q06/Q08/Q09 within their recorded scope. |
| 8 — reviewer/coder tools | Q15/Q26/Q27; A11/A19/T09 | Actual admitted model/tool allowed and denied events through trusted role policy and production execution/retirement. A finite local reviewer fixture is not live provider review proof. |
| 9 — provider proxy | Q15/Q26–Q28; A01/A11/T09 | Successful owner-held credentials with exact-run endpoint/network confinement, response admission, expiry/withdrawal/death/restart denial and settlement. Unsupported token-task execution stays unavailable. |
| 10 — worker MCP | Q09/Q15/Q26–Q28; A19/T09 | Complete provider-tool/current-work/role/backend/instance admission, expiry/revocation, no root/IPC/provider secrets in worker and recovered outcome, including installed recovery. Reuse Q08's live task evidence without promoting it to whole-gate closure. |
| 11 — MCP signer custody | Q09/Q15/Q26–Q28; T09 | Actual isolated worker delivery/current-state refusal, key rotation/restart and root-key absence from Go/UI/logs; no same-UID IPC authority leakage. |
| 12 — other native boundaries | Q10/Q18–Q21/Q24–Q28; every activated path | Actual authenticated instance/profile/run/resource binding, foreign/stale refusal, cancellation/retirement and secret-free observations at broker/worker/desktop/HTTP/IPC/grant boundaries. |
| 13 — security D5 issue-only parity | Q20/Q24/Q27; Fountain capability/T13 | Separately authorized host capability with actual issue-only reads/writes and out-of-scope denial. |

Ordinary implementation and qualification for these gates stays in the Q queue.
Any exact hacking-like check must be named, justified and left for a user-started
Daybreak session; the gate stays open until that evidence exists. There is no
blanket transfer of these 13 gates to Daybreak. Q30 must enumerate any remaining
such checks and distinguish them from unfinished ordinary work before reporting
READY FOR DAYBREAK.

## Retained uncertainty and decisions

Do not infer settlement from current PR/content/target state, replay original
unknown sends or remove their profiles. Exact original command identities,
journal/evidence locations and recovery facts are in the
[handoff](daybreak-security-handoff.md#current-product-blockers-and-scoped-evidence)
and its frozen history. Recover causal evidence tied to the original command;
otherwise keep the explicit needs-intervention/indeterminate outcome. This
includes the protected-branch command and two Free-plan team requests, earlier
publication/launch attempts and blocked Muse runs.

The retained command cases include protected-branch command
`3023a7d539af47ac9a7253d51165c186` and Free-plan team commands
`3563790745944bdba7991a168752a014` and `a7ed6e3aa27448539b46b515477e8546`.
They retain indeterminate/needs-intervention state and no causal receipt; the
handoff records their exact profiles. Q09 also preserves the original Q05/Q06
unknown runs fenced. Current successful checks do not retroactively settle them.

| Open record or dependency | Required handling |
| --- | --- |
| Mixed-repository judgment tournament funding | Owner decision remains unresolved. Keep it explicitly unavailable; Q13 qualifies same-repository funding without selecting a payer for mixed work. |
| Human CONNECT status conflict | Preserve the original Active row/note verbatim. Current Q01 source/native completion is a separate fact; Q30 reconciles current reporting without rewriting that history. |
| Historical pre-consent crash and Muse encoding causes | Both remain unknown under the owner's accepted current-evidence closures. Do not turn missing original logs into new prerequisites or claim the old cause was diagnosed. |
| Shared Project lifecycle / current appliance | Deferred to Q24. No replacement appliance is available now; do not contact retired `soda`, start/rebuild SodaOS or require it for Q09's standalone closure. If still unavailable when Q24 is reached, report that exact blocker. |
| Actual provider/host permissions and installed environments | Obtain the authorized real fixtures/capabilities when their owning Q piece is reached. Missing authority blocks the affected journey; simulated facts cannot qualify it. |
| Dependency-job publication and release delivery | Default-branch scheduled source run42789329677/574182f passed; source-job activation is verified. Owning release/update publication and installed delivery remain Q25/Q28/Q30. Source checks do not qualify those outcomes. |

Existing owner decisions already settle local control, the full pipeline, Muse
session reuse and single-account agent inspection; do not reopen them. Retain
saved unrelated edits, profiles, keyrings, worktrees, ignored artifacts and all
evidence. No broad refactor, provider framework or replacement test system is
needed to use this list.

## Frozen requirements and evidence

Consolidation sources are retained at Factory
`8a337fdf3a94e958a47595f0404543ba5e0e8565`: this plan, the assumptions audit and
security handoff in `docs/development/factory-products/`, plus
`docs/development/freshness.md` and `docs/development/untangle-codebase.md`.
Those documents retain their evidence/decision roles; update this task list for
future status/order changes. This consolidation closes no product task or gate.

The complete queue immediately before this refresh, including the latest native
correction evidence, remains in exact Git object
`feaa292:docs/development/factory-products/implementation-tasks.md`.
The detailed decision log at the same commit retains all Q01–Q09 increments.
Earlier Active/Blocked/Incomplete statements there are dated history; the
remaining checklist above is the current execution position.

The complete prior plan is retained exactly in Factory Git object
`fe40c5ef51d1f6be0b541efa1a9d8f723d7092da:docs/development/factory-products/implementation-tasks.md`.
Retrieve it with `git show` followed by that exact object name. Its original
slice IDs and headings are the locators for all prior requirements, completed
slices, acceptance boundaries and evidence; they remain binding where a current
row depends on them. This is a local Git reference, not a claim of publication.

Historical locators in that object: owner corrections and latest pipeline facts
at lines 1–440; complete ordered table and execution rule at lines 441–1215;
T00/T01 at 1216–1405; T02 at 1406–3734; T03 at 3735 onward; remaining T04–T14
requirements under their original headings. Completed rows are historical,
not an invitation to replay their journeys. All 15 Pending rows below retain
their original IDs, dependencies, outcomes and statuses verbatim.

The committed snapshot records T06-CONNECT Complete. The pre-existing human
Active edit and appended note are preserved below; neither is overwritten by
this history cut. These historical statuses remain conflicting. The owner's
2026-11-08 goal selects the ordered Q queue as operative; its Q01 acceptance
clarification and eventual result are recorded separately from that human history.

<a id="sequential-implementation-order"></a>
<a id="remaining-product-milestones-2026-11-06"></a>

## Pending product queue

Existing milestone/order links land here. The full completed-row history and
earlier milestone narrative are in the exact frozen plan referenced above.

| Order | Slice | Depends on | Required outcome | Status |
| --- | --- | --- | --- | --- |
| 331 | T12-PLACEMENT | T01-RUNTIME, T03-APP, T06-CONNECT | Persist/enforce runtime placement, generation and explicit policy enrollment before dispatch. Prove local GitHub single-controller behavior; preserve appliance admission. Remote Fountain placement is qualified in T10-GATEWAY. Automation stays inactive. | Pending |
| 333 | T09-NATIVE-EXECUTOR | T09-NATIVE-PROCESS, T05-CONTROL, T01-RUNTIME, T02-ENGINE, T05-CREDENTIALS | N3: Implement a worker with a host identity isolated from the desktop user's files and keyring, plus headless Rust process/tree/PTY/deadline/workspace/Git/artifact/custody operations behind admitted execution contracts. Broker only scoped credentials; qualify actual isolation, finite execution, cancellation and retirement before the execution consumer. | Pending |
| 334 | T09-EXECUTION | T09-NATIVE-EXECUTOR, T02-ENGINE, T05-LIFECYCLE, T05-CREDENTIALS, T06-CONNECT, T12-PLACEMENT | N4: Supply the admitted Rust execution ports to the single Go coordinator; start it only when dependencies are admitted. Preserve native worktrees, provider custody, provenance, cancellation, candidate capture and ledger recovery. Integrate executor retirement into Quit/crash/recovery before unattended intake; qualify D3 and a real finite provider run. | Pending |
| 335 | T10-GATEWAY | T05-CREDENTIALS, T06-FOUNTAIN, T10-WRITES, T12-PLACEMENT | Supported Fountain desktop login/enrollment, revocable grants, authenticated HTTPS reads/operations and centrally coordinated runtime placement; prove D2 and connect the existing desktop views. Candidate transfer is the next slice. | Pending |
| 336 | T10-PUBLISH | T09-EXECUTION, T10-GATEWAY | Digest-bound candidate transfer/staging and conditional Fountain publication with retained operation lookup; prove native execution to PR and lost-upload/write recovery. | Pending |
| 337 | T10-INTAKE | T10-PUBLISH | Admit eligible Fountain issue changes on the selected runtime; preserve current native authority and prevent duplicate appliance/desktop dispatch. Verify an automatic issue-to-PR journey. | Pending |
| 338 | T11-INTAKE | T09-EXECUTION, T11-WRITES, T12-PLACEMENT | Explicit D1 policy, authenticated polling/cursors, wake reconciliation and eligible GitHub issue-to-PR automation; verify no recursive/self-triggered or unauthorized spending. No Fountain gateway dependency. | Pending |
| 339 | T12-GITHUB-PRS | T08-WRITE, T11-INTAKE | Adopt eligible external GitHub PR updates/reviews/checks with exact head/base and fork-execution authority; replace ignored-PR behavior for this provider. | Pending |
| 340 | T12-FOUNTAIN-PRS | T08-WRITE, T10-INTAKE | Adopt eligible external Fountain PR updates/reviews/checks with exact head/base and fork-execution authority; replace ignored-PR behavior for this provider. | Pending |
| 341 | T14-PACKAGE | T05-LIFECYCLE, T08-WRITE, T09-EXECUTION | Build a locally installable Linux app containing architecture-matching Go/PG/native assets, production UI and notices. Exclude Storybook; installation needs no developer tools or container engine. | Pending |
| 342 | T13-FORGE | T08-WRITE, T12-FOUNTAIN-PRS, T04-REPO-UI, T04-REPO-NATIVE | Build/install with the existing appliance tooling and verify the actual Fountain extension/appliance issue-to-PR/review/correction journey with shared UI and retained execution behavior. No Linux desktop package prerequisite. | Pending |
| 343 | T13-GITHUB | T14-PACKAGE, T12-GITHUB-PRS | Install the Linux app and verify GitHub connect/issue/automatic work/PR/review/correction, external PR adoption, real keyboard input, Quit/restart/wake and permissions. | Pending |
| 344 | T13-FOUNTAIN | T14-PACKAGE, T12-FOUNTAIN-PRS | Install the Linux app and verify Fountain enrollment/issue/local work/upload/PR/review/correction, external PR adoption, placement and revoked-grant behavior. | Pending |
| 345 | T14-UPGRADE | T13-FORGE, T13-GITHUB, T13-FOUNTAIN | Upgrade the installed app/backend/store with retained data, credentials, pending effects, browser draft/command recovery and captured active-run executables. Explicitly qualify recovery of historical unscoped writing without granting unproven commands authority. | Pending |
| 346 | T14-PARITY | T13-FORGE, T13-GITHUB, T13-FOUNTAIN | Change one shared component, rebuild/install both consumers and demonstrate the same visible result in Fountain and desktop. | Pending |

Named dependencies absent from this table are retained completed slices in the
frozen plan; their recorded scope and exceptions still apply. Pending outcomes
may already have partial source implementations (including native execution
ports and the Fountain read gateway); their remaining qualification and product
blockers are stated in the handoff. Historical Complete statuses do not close
those broader gates. Security gates
D1/D2/D3/D5 are the historical gate IDs in the handoff, distinct from the
completed redesign decisions D1–D8. The Linux completion boundary still includes
all remaining rows; issue-only collaborator parity additionally requires security
D5. An unavailable credential, host capability or authorized real fixture is a
blocker, never permission to substitute a simulation. Keep unperformed live and
installed checks pending; Q10 now qualifies the read-only reviewer check. Q08's accepted current
typed-result evidence supersedes its earlier blocker; the original failure and
unknown cause remain preserved, not reclassified as successful.

## Preserved human status conflict

The following pre-existing row and note are verbatim, including their status.
They preserve the historical conflict; the newly authorized Q queue above owns
current execution status without rewriting that history.

| Order | Slice | Depends on | Required outcome | Status |
| --- | --- | --- | --- | --- |
| 182 | T06-CONNECT | T06-CONNECT-BRIDGE | N2: Bind production desktop selection/shared UI and Go product services to the current account/repository and real GitHub reads; expose execution as unavailable until its ports are admitted; verify switches/reconnect/drafts and preserve empty filtered issue pages with continuations. Fountain desktop connects later in T10-GATEWAY; its absence must not block the GitHub path. | Active |


T06-CONNECT resumed after the coherent native process producer 2e4bfd5. The
previous turn was progress: actual kernel/process checks passed and the checkpoint
is pushed. Current main is clean; CONNECT is again the sole Active row. Diagnose
the retained pre-consent heap/segmentation failure using the actual native runtime
before another browser challenge. No connector ownership, product policy or
credential boundary is being reopened. Preserve the failed runs and credentials.
