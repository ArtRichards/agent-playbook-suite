# Agentic Quality Model

## Purpose

This project uses risk-aware agentic TDD. Visible tests drive implementation,
but visible tests are not always sufficient evidence of intent. Each milestone
should define a contract, visible red tests or explicit checks, and the smallest
useful set of technical gates and acceptance evidence appropriate to its risk
level.

## Reachability

Work is owed to situations a person actually meets. Before spending work on a
case — a contract clause, an error case, a test, a fixture, a review finding,
or an operator question — name its situation: who meets it, doing what, and
what it costs them if the product does nothing special for it. "Who" is the
Actor of an in-scope use case, another named consumer such as an operator
task or a later milestone, or a protected danger from the list below.

Then treat the case by where it falls:

- **Reached in an in-scope use case** — it is part of that use case. Handle
  it in full: a contract clause, a test, and the behavior the Actor would
  expect.
- **Reachable, but rare or outside the use cases** — give it the cheapest
  safe behavior: fail clearly in the user's vocabulary, leave no partial or
  corrupted state, and stop. Add no dedicated mode, option, or recovery path,
  and no test beyond the one that shows the safe failure. Where one catch-all
  behavior covers several such cases, write one clause for all of them.
- **No situation can be named** — leave it out. Write no clause, test,
  fixture, or code for it, and do not raise it as a finding or a question.

Protected dangers count even when they are rare, and naming the danger stands
in for naming the user: loss or corruption of the user's data; security,
privacy, and permissions; money; and actions that cannot be undone.

Risk level still selects the gates. Reachability decides which cases those
gates are spent on.

### Resolving an open choice

When a contract, a plan, or a review leaves a behavior choice open, resolve
it from the product before treating it as a question. Work down this order
and stop at the first source that settles it:

1. the use cases in scope — Actor, Goal, Flow, UX notes, and Anti-use-cases
   from `<project-path>use-cases.md`, or clearly labeled inferred use cases
   when the project has none;
2. the charter and scope — the problem, the target user, and what is out of
   scope;
3. the architecture and the established patterns in the code — how the
   product already handles the same kind of situation;
4. ordinary good UX for this kind of product — what the Actor would expect,
   the least surprising behavior, the safe default.

Record the choice and the source that settled it wherever the workflow
records decisions, and report it at the workflow's next report so the
operator can overturn it. It is an operator question only when these sources
leave options that give the user materially different outcomes, or when the
choice changes milestone scope, is expensive to reverse, or touches a
protected danger. A choice that turns on an implementation detail the user
never sees is not an operator question: take the simplest option that fits
the architecture.

### What reachability does not change

Reachability never lowers the bar on what is in scope: behavior a use case
reaches must be correct, tested, and reviewed in full.

It does not reopen what is already agreed. A clause in a contract written
before this rule, or already approved by the operator, stays binding until
the contract owner changes it. A clause that fails this test is raised as a
technical-overfit finding or a contract-change proposal, never dropped
silently.

## Test layers

| Layer | Purpose | Examples | Typical timing |
|---|---|---|---|
| Contract layer | Make intended behavior explicit before coding | acceptance criteria, invariants, error cases, schemas, non-functional constraints | before tests |
| Visible red tests | Drive implementation behavior | unit, component, integration, API, scenario tests visible to implementer | every milestone / PR |
| Hidden/generalization tests | Detect overfitting to visible tests | held-out edge cases, adversarial examples, alternate fixtures, randomized seeds | hidden CI / nightly / release |
| Adequacy tests | Test whether tests are strong enough | mutation, property/stateful, fuzz, metamorphic, prompt-variation checks | nightly / release / high-risk PR |
| Technical gates | Catch structural and non-functional defects | lint, typecheck, build, security, schemas, migrations, benchmark deltas | every PR or risk-gated |
| Product acceptance | Validate user-visible behavior in context | E2E, visual/manual review, CLI dogfooding, benchmark acceptance | PR end / release |

## Product tests vs non-product checks

Product tests validate shipped behavior: runtime code, public APIs, CLI
behavior, integrations, regressions, and externally binding product
contracts. Non-product checks validate project artifacts: preparatory docs,
planning docs, handoff contracts, milestone docs, implementation logs,
metadata, links, and workflow gates. They may use pytest-style assertions, but
they are not product tests by default.

Product tests normally live in the default product suite. Non-product checks
are run only when the milestone or project context names them as explicit
workflow gates.

## Umbrella categories

- Product tests: acceptance criteria, end-to-end journeys, user-visible
  scenarios, business rules expressed in domain language.
- Functional tests: unit, component, integration, API/schema, contract,
  property-based, and stateful tests.
- Technical tests: type checks, linting, build/package validation, security
  scans, migration checks, benchmark/performance, reliability checks.
- Cross-cutting adequacy tests: hidden tests, mutation testing, fuzzing,
  adversarial/metamorphic tests, prompt-variation checks, mock audits.

## Check calibration

Prefer the least constraining check that gives real confidence in the
intended behavior. Check semantic behavior first; do not freeze incidental
representation — byte-exact goldens, exhaustive snapshots, and
change-detector assertions that mirror the implementation overconstrain
later change unless the exact representation is itself the contract.
Overconstrained tests are a defect for review to flag, just like
under-constrained ones: they push complexity into the system instead of
checking correctness.

**Before counting a check as evidence, establish what wrong answer it can
reject.** Take expected results from the contract or a trustworthy reference,
not solely from the implementation's output. Choose inputs that expose a
plausible mistake: distinct values reveal ordering errors; a palindrome
cannot reveal missing reversal. Ordinary inspection or RED feedback usually
suffices; this adds no per-test record, mutation requirement, or review pass.

When a check fails, determine whether the behavior, expectation, or setup is
wrong before changing it. Correct erroneous tests against the unchanged
contract while preserving meaningful coverage; explain non-obvious corrections
in the existing implementation log. Genuine behavior changes still need the
existing contract decision process. Never weaken a valid expectation merely
to obtain GREEN.

Reuse adequate existing tests. Add deeper checks only for a concrete remaining
gap or a project requirement. Once selected checks pass and identified concerns
are resolved, stop expanding testing. A selected check that did not run is not
a pass; existing deferral and approval rules still apply.

Name test suites and cases for the scenario and observable behavior in plain
domain language. Make test-runner output understandable without opening a
milestone or decision record. Keep milestone IDs, decision numbers, review
labels, and similar provenance out of test display names. When provenance is
useful, record it in the milestone Decisions section, test matrix, or a nearby
comment or doc, and make every reference resolvable without guessing. Use
whichever readable path, link, or qualified identifier fits the repository.
Apply this rule to new tests and tests actively modified during the work; do
not require a repository-wide rename.

In Kent Beck's test-desiderata terms: good tests are behavioral —
sensitive to changes in the behavior of the code under test — and
structure-insensitive — their result does not change when only the
code's structure changes.

## Risk levels

### Choosing a level

Default to Standard for ordinary product or workflow changes. Reserve Lite
for docs, internal/admin work, and low-blast-radius changes. Propose High
only with an explicit trigger from the High list below: state the reason
and confirm with the operator before recording it — never assign High
unilaterally. Record the agreed level and its reasoning wherever the
milestone or strategy doc asks for it.

### Lite

Use for internal tools, low-impact refactors, documentation-adjacent
automation, and non-critical admin paths.

Default gate set:
- contract;
- visible tests or explicit checks for the changed behavior;
- lint/type/build where configured;
- docs check if the project uses docs-cli;
- ordinary review.

### Standard

Use for customer-facing product paths, ordinary APIs, medium-risk refactors,
and behavior used by more than one person/team.

Default gate set:
- Lite gates;
- coverage report if the project already produces one;
- hidden/generalization smoke where configured;
- property/stateful smoke where the contract is stateful or invariant-heavy;
- mock audit when mocks are added or expanded;
- reviewer signoff on contract/test adequacy when review is available.

### High

Use for auth, billing, security, permissions, privacy, data integrity,
migrations, concurrency, incident response, public APIs, and
performance-sensitive core paths.

Default gate set:
- Standard gates;
- operator approval after the Phase 4 baseline before implementation continues
  (RED for changed behavior; adequate GREEN for a pure refactor), unless
  project policy allows automatic continuation;
- benchmark/security/schema/migration/rollback checks where they match the
  risk;
- mutation smoke or mutation baseline where configured;
- fresh-eyes review signoff when available;
- explicit approval for skipped deep gates selected for the milestone, as
  required by `sync-and-commit`; record deferred work in the owning project's
  follow-up log (`<project-path>followup-log.md` in a shared docs root).

## Gate run time and concurrency

Verification that makes an agent wait is paid for at every step. These rules
change when a check runs and what waits for it. They never change what must be
green: every gate the risk level selects still needs a passing result that
applies to the work being committed.

### Concurrent by default

Run independent work at the same time: the test files of a suite, the separate
commands of a gate (lint, typecheck, tests, build, docs check), isolated
reviewers, and independent sub-agents. Running something serially needs a
stated reason: a true dependency (one result decides or feeds the next), a
shared resource that cannot be isolated, or a host limit. A command that
rewrites files, such as a formatter, is not independent of the commands that
read them; run it first.

Concurrency applies inside a phase, never across the phase order. The Phase 4
baseline still precedes implementation, and Phase 8 GREEN still precedes
Phase 9.

Keep the evidence readable. Give each concurrent command or lane its own
captured output, and record each result on its own with its command, exit
status, and duration. Interleaved output is not evidence.

A test that fails only when run beside others has a real defect: a shared
port, file, database, clock, or ordering assumption. Fix the isolation. Do not
retry it to green, and do not move it to a serial lane without recording the
shared resource that requires it.

### Parallel-safe tests

Write every new or actively modified test so it can run beside any other test:

- a free port, never a fixed one;
- its own temporary directory, database, schema, or namespace;
- no dependence on test order, wall-clock time, or state another test left;
- everything it starts is stopped, and everything it creates is removed.

Build expensive shared fixtures once per run and share them read-only.

The test strategy classifies tests by the resource they share: independent
(any number at once), resource-bound (a stated worker limit, such as tests
that call a native tool), and exclusive (alone, isolated from the rest). A
test nobody has classified runs in the most isolated class until someone
classifies it.

### Gate tiers

| Tier | Contents | Runs | What waits for it |
|---|---|---|---|
| Step check | The tests affected by the change, the project's fast subset, and lint and typecheck, run concurrently | After each patch or coherent implementation step | The next implementation step |
| Full gate | The complete gate set the risk level selects | In the background during implementation where a snapshot run exists; once at Phase 8; once on a step's review-ready `HEAD` | Phase 8 exit and step completion. Never the next implementation step, and never the launch of a review |
| Deep gate | The deep, nightly, or release gates selected for the milestone | Once the implementation is believed complete, and again only when its inputs change | Milestone completion |

**Step check.** Use the project's step-check command when the test strategy
names one. Otherwise derive the smallest equivalent: the tests for the changed
files and their direct dependents, plus lint and typecheck on the touched
surface. When the affected tests cannot be determined with confidence, widen
the selection; never narrow it by guessing. Stop on a failed step check; do
not accumulate changes on top of it. If the project has nothing faster than
its full gate, the step check is the full gate: record that as a run-time
finding in the follow-up log.

**Full gate in the background.** A background run needs a snapshot of a
commit — a separate worktree, an export, or the project's own snapshot
command — so it does not read files the agent is editing. Start it on the
commit of the step just finished and continue with the next step. Keep one
run in flight per milestone: when one is still running at the next step
boundary, do not queue another; when it finishes, start the next on the latest
commit. A red result stops new changes until the cause is fixed; the failure
belongs to the commits since the last green result. Without a snapshot
facility, skip background runs and rely on the step check between steps.

**One applicable result per required point.** Apply every accepted correction
first, then run the full or deep gate once. Do not rerun a gate after each
individual fix, and do not rerun it when a result already applies under the
reuse rule below.

### Result reuse

A gate result is evidence for the inputs it ran on. Record with every full or
deep result the commit it ran on. The gate's inputs are everything a product
test, build, or check reads: source, tests, fixtures, build and test
configuration, dependency lockfiles, and the tool environment. A project may
name its gate inputs in the test strategy, for example "everything outside the
docs tree".

A result applies to a later commit when no gate input changed between the
two: compare the paths changed since the gate commit against the inputs.
Commits that change only workflow documents — implementation logs, review
ledgers, the tracker, status — reuse the product result and run only the docs
check. A document is a gate input when a product test or build reads it, such
as generated docs, doc tests, or embedded help. When unsure whether a path is
an input, treat it as one.

Cite a reused result by its gate commit and say it is reused. Never present it
as a fresh run. Project policy or an explicit step requirement may still call
for fresh execution.

### Reviews overlap the full gate

At a step's review-ready `HEAD`, a green step check is enough to launch the
isolated reviews. Start the full gate on that `HEAD` at the same moment,
unless a result already applies to it. Reconciliation waits for every reviewer
and for the gate. A red gate is handled like a blocker; the step does not
complete without a green result that applies to its final commit.

### Run-time budget

Record the measured duration of the step check, the full gate, the deep
gate, and each acceptance browser check in the project's runbook, and set a
budget for each in the test strategy.
Unless the strategy says otherwise, the step-check budget is about one minute.
When any of them exceeds its budget, or grows materially from one milestone to
the next, record a follow-up; a repeated overrun becomes a milestone of its
own.

Once a run is parallel, its longest single unit sets the floor. This holds
for the full gate, the deep gate, and the browser check alike. Report the
slowest test files with each full and deep run, and the slowest flows with
each browser check; split the long ones, and pay builds and shared fixtures
once per run. Running a gate less often does not make it shorter: a deep gate
or a browser check that is over budget needs its long units split or its
flows run at the same time.

### Shared hosts

When more than one checkout, worktree, or session can run gates on the same
host, coordinate them with a shared worker budget, not an exclusive lock on
the whole run. A step check must not wait behind a full run, its own
milestone's included. Give a resource that is truly exclusive its own narrow
lock.

## Browser checks

A milestone that owns a page or screen a person uses has one acceptance
browser check per screen. It is a product check, run by name, with these
properties:

- it drives a headless browser against the built artifact as shipped, started
  on a free loopback port with fixture data;
- its expected values come from the contract or the use cases, never from the
  page's own code or wording;
- it fails on a failed expectation, a console error, an uncaught page
  exception, or a request the contract does not allow, such as one that leaves
  the application's origin;
- it saves a screenshot of each flow outside the checkout, and stops
  everything it started, whatever happened;
- flows that share no state run in separate browser contexts at the same
  time.

The browser is also a working tool. An implementation agent may open the page
it is building and look at a screenshot; a product-use reviewer drives the
real pages. That looking is not a gate and does not replace the acceptance
check.

Browser tooling is recorded in the project's runbook. Use what the project or
host already provides; do not install a browser or a driver during a
milestone run. When the tooling is absent, mark the check `not configured`
and record the blocker. An absent check is never green.

## Solution uncertainty

Product risk controls verification depth. Solution uncertainty controls whether
the workflow needs technical route exploration. Treat them independently: a
high-risk change can follow a well-established route, while a low-impact novel
problem can have high solution uncertainty.

Do not invoke `explore` because an agent is merely unfamiliar with the code or
lacks confidence. Automatic exploration requires a named technical decision and
downstream consumer, an unresolved result after repository inspection or a cheap
probe, and at least one hard signal:

- an acceptance-critical technical assumption remains unverified;
- no established repository or authoritative upstream pattern fits the core
  mechanism of a genuinely novel problem;
- materially different mechanisms remain plausible and current evidence cannot
  justify a selection; or
- concrete evidence blocked or invalidated the selected route.

When a signal is present, use the `explore` skill before implementation or in
recovery. Its route selection is fail-closed on **pattern-preservation** and a
**simplicity gate**: cite reference modules and reusable project facilities,
state the expected footprint and new concepts, compare the simplest viable
route, and reject unnecessary dependencies, public surface, indirection, or
abstraction. A route may deviate from an existing pattern only when evidence
shows that pattern cannot satisfy the contract; select the smallest deviation
and record the reason. This adds no approval beyond existing project and risk
policy.

Exploration may use isolated, reversible probes with a stated oracle, but it
does not implement production code. Valid outcomes are a selected route, an
**operator-owned product decision** with evidence and tradeoffs, **no viable
route**, or an exact remaining gap. A blocked or rejected route reopens only for
new evidence, a materially different mechanism, a changed constraint, or
removal of its named external blocker.

## Taste model

Correctness gates decide whether the work solves the problem; taste decides
whether a senior reviewer would merge it. The reference point is not a
universal style guide — it is the surrounding codebase and the milestone
contract. Reward alignment with observed project practice, not imposed
conventions.

### Taste anchors (contract-time)

At contract time (Phase 1), record taste anchors in the milestone doc's
Contract:

- the module(s) or area the change should read like;
- in-project libraries expected to be reused;
- established patterns to follow (error handling, config, logging, naming);
- the expected rough diff footprint;
- the dependency policy (default: no new dependencies without a logged
  decision).

Anchors make most of taste objective up front: violating an anchor is a
contract violation and gates like any other contract clause. Mark anchors
`not applicable` for milestones with no meaningful code surface.

### Taste dimensions

Solution quality, judged against the contract and the codebase:

- Minimality — changes are focused on the milestone's Deliverables; no scope
  creep.
- Approach quality — root-cause fix for bugs, sound design for features; not
  a symptom patch.
- Hygiene — no shortcuts, workarounds, hardcoded values, or code smells.
- Fluency — comfortable with the domain, frameworks, tools, and conventions
  in use.
- Craftsmanship — engineering effort a senior reviewer would approve.

Codebase practice alignment, judged against the surrounding code:

- Style consistency — formatting, naming, and structure match the neighbors.
- Pattern adherence — uses the project's established patterns and idioms.
- Library reuse — reuses libraries already in the project rather than
  introducing alternatives or hand-rolled equivalents.
- Abstraction level — the right abstraction level for this part of the
  codebase.
- Documentation fit — comments and docstrings match the project's style and
  density.

### Gating split

Gate only what is objective; force triage of everything else.

- **Gating (blocker-eligible):** taste-anchor violations; scope creep beyond
  the milestone's Deliverables; hygiene violations (shortcuts, workarounds,
  hardcoded values, code smells); library duplication without a logged
  decision.
- **Must-triage (never dropped, never blocking on its own):** findings on the
  subjective dimensions — approach quality, fluency, craftsmanship, style
  consistency, abstraction level, documentation fit. Every such finding ends
  in exactly one of two states: **fixed**, or **waived with a logged reason**
  (in the implementation log or followup log). Work is not finalized while a
  taste finding is untriaged.

Waiver authority: for Lite and Standard milestones the conductor (or, in
interactive runs, the operator at the phase boundary) may waive with a
recorded reason. High-risk waivers require explicit operator approval.

### Compounding

Recurring taste findings and repeated waivers signal a missing project
convention. Promote them into the project's agent context (CLAUDE.md /
AGENTS.md) or into future milestones' taste anchors, so the gating surface
grows one proven rule at a time — never faster than confidence in each rule.

## Demand-driven chains

Chained steps — phases within a milestone, milestones within a plan —
overproduce by default: each step guesses generously at what downstream will
need, tests entrench the guesses, and fresh agents inherit them as apparent
contract. The counter-principle is information liveness: every output a step
produces must trace forward to a consumer.

### The liveness rule

- Every produced output — return value, field, parameter, threaded context,
  doc section — names its consumer: a downstream step, a contract clause, an
  observable behavior, or an explicit audit need.
- A contract clause is itself an output. A new or actively modified clause
  names its situation under [Reachability](#reachability): a use case, a
  named consumer, or a protected danger. "The contract says so" is demand
  only for a clause that names one.
- A public output that is neither named in the contract nor asserted by a
  visible test is speculative.
- Speculative outputs are permitted only as logged decisions naming the
  intended future consumer, each with a matching entry in the owning project's
  follow-up log (`<project-path>followup-log.md` in a shared docs root; the
  speculative ledger). An unlogged speculative output is a minimality
  finding and routes through taste triage.

### Record the demand, not the implementation

When work reveals a future need outside the current scope, record it — a
line in the milestone plan or the followup log — instead of building surface
for it. A recorded need is cheap, revisable, and re-evaluated when its
milestone is planned; built-ahead surface is test-entrenched and, at every
milestone boundary, laundered into apparent contract that fresh agents
preserve without question.

### Within a milestone

- Phase 5 designs interfaces pull-style: derived backward from the
  milestone's Deliverables and the phase-2 tests, with each intermediate
  output naming its downstream consumer.
- Phase 9 acceptance walks the chain backward from the
  observable outputs and flags anything produced but never consumed.
- Review checks the inverse of completeness: everything demanded is present,
  and everything present is demanded (traceable to a contract clause, a
  visible test, or a ledger entry), with each new clause traceable to a
  situation someone meets.
- Simplify removes dead information flow. When a dead output is contractual,
  simplify surfaces a contract-change proposal instead of removing it
  unilaterally.

### Between milestones

- Milestone deliverables name their consumer: the end user, or a specific
  later milestone. Prefer vertical slices whose outputs are consumed
  immediately; a milestone whose deliverables are only surface for later
  milestones is an exception that needs explicit justification.
- At each milestone's planning, check ledger entries naming that milestone
  as consumer: entries the work consumes are closed; entries it does not
  consume are challenged.
- When the milestone plan changes (insertion, re-scope, drop), sweep the
  ledger: entries whose named consumer vanished are dead, and removing that
  surface becomes an explicit task rather than invisible rot.
- At milestone completion, run the boundary sweep: every speculative output
  left behind gets a ledger entry or is removed now, while it is still known
  to be speculation — after archive it is indistinguishable from contract.

## Useful metrics where available

- visible_pass_rate
- hidden_pass_rate
- hidden_generalization_gap = visible_pass_rate - hidden_pass_rate
- changed-lines coverage
- changed-files branch coverage
- mutation score on touched modules
- property/stateful result
- fuzz result
- benchmark delta
- security/schema/migration result
- new mocks introduced
- real-path tests covering mocked boundaries
- patch bloat — diff SLOC vs. the plan's expected footprint; an outsized
  ratio triggers a minimality look, nothing more

## Hidden-test policy

- Actual hidden/private cases must not be pasted into milestone docs, visible
  tests, implementation prompts, or implementation-agent context.
- It is acceptable to record hidden-test categories, owners, command names,
  and summaries.
- If the repo is fully visible to the implementation agent, assume hidden
  cases are not truly hidden and consider mutation, property/stateful, fuzz,
  metamorphic, or review-agent checks based on risk.

## Mock policy

- Do not add or expand mocks without justification.
- Prefer real-path tests for domain behavior.
- Mocks are acceptable for explicit external boundaries, slow/paid services,
  nondeterministic dependencies, and failure injection.
- Every new mock should record what real behavior it substitutes and whether a
  real-path test covers the same contract clause.

## Forbidden shortcuts

- Do not special-case visible examples, fixture names, literals, or test-only
  branches.
- Do not weaken, skip, or delete valid tests or configured explicit checks
  merely to obtain GREEN. Correct test defects under Check calibration;
  contract changes and actual adequacy reductions retain their existing
  decision and approval requirements.
- Do not treat green visible tests as sufficient when the risk level requires
  or project policy selects deeper gates.
- Do not allow simplification to reduce test adequacy silently.
- Do not use Reachability to skip a protected danger, to leave a reachable
  case without its safe failure, or to drop an agreed contract clause
  without the contract owner.
- Do not retry a test that fails under concurrency until it passes, and do not
  present a reused gate result as a fresh run.
