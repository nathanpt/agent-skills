---
name: project-foundation
description: Create or repair a repo's AGENTS.md; not feature plans.
disable-model-invocation: true
---

# Project Foundation

## Stop gate — check this before reading further

This skill does exactly one job: creating or reconciling a repository's operating foundation. Everything below is that job. Confirm the trigger before using any of it.

Proceed only when **both** hold:

- the repository is new or empty, **or** its `AGENTS.md` and the documents it routes to are missing, non-compliant, stale, or predate the two-part standard;
- the request is to build or repair that foundation.

Close this skill immediately when **any** of these hold:

- the repository already has a current two-part `AGENTS.md`, and the task is to plan, design, implement, debug, refactor, review, or document a feature in it;
- the task is a feature plan, execution plan, ADR, progress note, or architecture edit inside an already-founded repository — write it at the path that repository's own `AGENTS.md` routes to, using normal tools;
- the user asked for code, tests, fixes, analysis, or a plan, and never asked for repository context.

If the gate fails, say in one line that the repository's foundation is already in place and continue with the actual task. Do not read the procedure below "for context" — it is 500 lines about scaffolding, and an already-founded repository does not need it.

This skill never auto-invokes: it is hidden from agent skill selection and runs only when the operator invokes it by name. An explicit invocation **overrides the gate** — the operator asked for foundation work, so run it. If their request is ambiguous about scope, ask which repository and which mode, then proceed.

## Choose the mode first

**Creation mode** — the repository is new, empty, or early-stage with no trustworthy context system. Follow this file from top to bottom.

**Retrofit mode** — the repository already has history, code, and probably some agent-facing documents. Read `references/retrofit-existing-repo.md` and follow it instead of this file's procedure. It triages existing context, verifies claims against code and Git, respects generator ownership, and reconciles an existing `AGENTS.md` into the standard two-part shape without discarding verified content.

Both modes produce the same artifact: a two-part `AGENTS.md` per `references/agents-md-general-rules.md`. Neither mode hands off to another skill; this skill covers the whole job.

If you are unsure which mode applies, look for history. Commits beyond an initial scaffold, an existing `AGENTS.md`, or real source code mean retrofit.

## Core principles

- Inspect before creating: confirm the required outcome, search for what already exists, and add only the smallest complete change.
- Prefer deletion, reuse, configuration, native platform facilities, standard-library functions, and already-installed dependencies before new code or dependencies.
- Keep `AGENTS.md` a short router, not an encyclopedia.
- Store deeper knowledge in versioned repository-local documents.
- Create only documents that answer a real project question.
- Prefer machine-readable state for requirements and pass/fail status.
- Make one meaningful feature change at a time on long-running projects.
- Match verification depth to the changed boundary.
- Record decisions without rewriting history.
- Leave a clean, understandable handoff state after each session.
- Never trade away validation, error handling, security, accessibility, tests, observability, or readability merely to reduce code.
- Do not add code comments unless the project explicitly requires them; prefer clear names, tests, and documentation where appropriate.

## When to use

Use for:

- a new or empty Git repository that needs its foundation created (creation mode);
- an existing repository whose `AGENTS.md` is missing, non-compliant, stale, or predates
  the two-part standard, or that has no trustworthy agent context yet (retrofit mode);
- a request to audit or repair the repository's operating foundation itself, independent
  of any feature work.

Every one of those triggers is a statement about the **repository's context artifacts**.
Project properties are not triggers. A long-lived project, a multi-session project, and a
project with many requirements are all reasons the foundation is *valuable* — they are not
reasons to open this skill in a repository that already has one.

Do not use for:

- planning, designing, implementing, debugging, refactoring, or reviewing a feature — in
  any repository, whether or not this skill created its foundation;
- writing a feature plan, execution plan, ADR, progress note, or architecture update in a
  repository whose foundation is already current — those go to the paths its `AGENTS.md`
  routes to, using normal tools;
- a mature repository whose two-part `AGENTS.md` is already current and trustworthy;
- a single-file experiment or disposable script unless the user asks for the structure;
- a documentation-only request that does not establish a project foundation;
- blindly replacing existing `AGENTS.md`, architecture, progress, or generator-owned files —
  retrofit mode reconciles them, and preserves verified content.

## Foundation tiers

Choose the smallest tier that fits the intended project scope and lifecycle, not merely the amount of code currently present. State the selected tier and why. A pre-implementation foundation request accompanied by a design, requirements, product, or architecture document is governed by the completeness guard below and is at least Standard unless the user explicitly chooses Minimal.

### Minimal

For a small utility, library, or experiment:

```text
README.md
AGENTS.md        only if an agent will maintain the project
```

Add `ARCHITECTURE.md`, `PROGRESS.md`, or `CHANGELOG.md` only when each has a distinct useful question to answer.

### Standard

For a multi-session project:

```text
README.md
AGENTS.md
ARCHITECTURE.md
PROGRESS.md
CHANGELOG.md
docs/
├── exec-plans/
│   ├── active/
│   └── completed/
└── references/
```

Add `docs/feature-list.json` when the project has multiple independently testable requirements.

### Full

For a substantial product or long-running agent project:

```text
README.md
AGENTS.md
ARCHITECTURE.md
PROGRESS.md
CHANGELOG.md
docs/
├── design-docs/
│   └── index.md
├── decisions/
│   └── README.md
├── exec-plans/
│   ├── active/
│   ├── completed/
│   └── tech-debt-tracker.md
├── feature-list.json
├── generated/
├── product-specs/
│   └── index.md
└── references/
```

Create additional root documents only when the project has the relevant surface:

```text
DESIGN.md
FRONTEND.md
PRODUCT_SENSE.md
QUALITY_SCORE.md
RELIABILITY.md
SECURITY.md
```

Do not create empty placeholder files merely to match the full layout. A justified foundation document is not an empty placeholder: populate it with confirmed facts, explicit unknowns, applicable commands, and the next question or check.

**We deliberately omit the root `PLANS.md` from this layout.** The reference layout includes one, but never defines what belongs in it. Plan state — active, completed, and tracked debt — lives in `docs/exec-plans/`. A second root plan file becomes a competing home for the same content and drifts from the directory that owns it. Do not create one; fold any existing root plan into `docs/exec-plans/` rather than maintaining both.

## Initializer completeness guard

Before creating files, build an applicability matrix for every candidate in the selected tier and every conditional root document or directory. Give each candidate exactly one disposition:

- `create` — create it now and populate it with the facts and unknowns currently available;
- `preserve` — an existing authoritative or generator-owned artifact already serves the purpose;
- `not applicable` — the repository has concrete evidence that the corresponding project surface does not exist, or the user explicitly declined the artifact.

The selected tier’s baseline artifacts cannot be marked `not applicable`. They must be created or explicitly preserved. Conditional artifacts must be created when their surface is evidenced. Report the matrix, including the evidence for every `not applicable` decision, before declaring the foundation complete. Any candidate omitted without a disposition is a failure of the initializer.

A repository with no implementation can still need a complete foundation. “Not started,” “no code yet,” “the details are unknown,” and “this would be sparse” are forbidden reasons to skip an appropriate artifact. Capture the current state as unknown or undecided and record the next check instead. If the repository contains a design, requirements, product, or architecture document and the user asked for foundation before implementation, treat that as evidence of an intended multi-session project and select at least the Standard tier unless the user explicitly chooses Minimal. Preserve the existing design file, including a case variant such as `design.md`, link it from `AGENTS.md`, and create the remaining selected-tier baseline artifacts.

## Procedure

### 1. Establish repository reality

Before writing anything, inspect:

```bash
pwd
git status --short
git branch --show-current
git log --oneline -10
```

Check the root and relevant subdirectories for case-insensitive variants of:

```text
AGENTS.md
README.md
ARCHITECTURE.md
PROGRESS.md
CHANGELOG.md
DESIGN.md
FRONTEND.md
PLANS.md
PRODUCT_SENSE.md
QUALITY_SCORE.md
RELIABILITY.md
SECURITY.md
docs/
```

Read existing instructions, manifests, README material, generators, test configuration, and deployment files before deciding what to create.

If the repository is not actually new or early-stage, switch to **retrofit mode** and follow `references/retrofit-existing-repo.md`. Do not replace established context under the pretext of initialization.

### 2. Define the project foundation

Extract or confirm:

- project purpose;
- intended users or consumers;
- primary language/runtime/framework;
- entry points and how to run the project;
- required setup and verification commands;
- major boundaries and external dependencies;
- initial requirements or feature scope;
- known architectural, security, data, or deployment decisions.

Do not invent missing details. Mark unknowns in `PROGRESS.md` or ask the user when they block the foundation.

### 3. Create the repository map

Before creating any file in this step, apply the initializer completeness guard. The matrix is part of the foundation run, not an optional after-the-fact explanation; do not continue with document creation while any candidate lacks a disposition.

Create `AGENTS.md` only when an agent will work in the repository. Keep it roughly 50–200 lines, with the shortest useful version preferred.

It should contain only:

1. Project overview.
2. Quick-start/setup/test/check commands.
3. A small prioritized set of global hard constraints — **including the mandatory rules in Part 2**.
4. Links to topic documents with applicability conditions.
5. Completion and reporting requirements.

Structure the file in exactly two parts:

- **Part 1 — Project.** Items 1–5 above: what this repository is, its commands, its own
  hard constraints, its routing. Written per repository; never shared between projects.
- **Part 2 — Standard rules (all projects).** The house rule set — abstract planning,
  regression-focused testing, end-to-end verification, invariants and boundaries, session
  discipline, fix-oriented errors, completion honesty, instruction hygiene. Identical in
  every repository.

Do not write Part 2 from scratch or paraphrase it. Copy it verbatim from
[`references/agents-md-general-rules.md`](references/agents-md-general-rules.md), which
holds the canonical block plus the template and its verification steps. Line 1 of every
generated file is the operator's reply-protocol canary, above all headings; substitute the
operator's own form of address and never leave a placeholder.

#### Mandatory `AGENTS.md` rules

The block is **not reproduced here**. It lives in exactly one place —
[`references/agents-md-general-rules.md`](references/agents-md-general-rules.md) — and every
generated file copies it from there, byte for byte, markers included.

Do not paste a hand-copied copy of the block into this skill, into a project's Part 1, into a
retrofit report, or into a summary. A second copy is how the two diverge: this file previously
carried its own copy, that copy fell a version behind the canonical block, and an agent
following this file top to bottom would have written retired rules into a new `AGENTS.md`. The
canonical file is the only source of truth for Part 2.

The block carries nine sections and exactly two per-project substitutions: the reply-protocol
canary on line 1, and the status footer under Completion. Fill both in when writing the file;
never leave a placeholder.

**Choosing the form of address.** Pick a single distinctive token that is personal to the operator and not one of their legal or common names — something no generic assistant would emit by accident. It functions as a canary: if the first line stops appearing, the file's rules are being dropped. When the agent stops using it, ask for a handoff note and start a fresh session:

```text
Write a handoff note for a fresh session: the goal, what's done, the decisions we
made and why, open problems, and the exact next step. Keep file paths and
commands as they are.
```

Adjust any rule only by making it **stronger or more specific** — never weaker, and never silently omitted.

Example routing entries:

```text
- Read ARCHITECTURE.md before changing system boundaries or major modules.
- Read docs/feature-list.json before selecting the next feature.
- Read docs/decisions/ before changing a decision they constrain.
- Read docs/exec-plans/active/ when continuing planned work.
- Run the applicable verification level before marking work complete.
```

Change discipline is **not** a per-project block. It lives in Part 2 (see `references/agents-md-general-rules.md`) so that it is identical in every repository and cannot drift or contradict the rest of the standard. Do not also hand-copy it into Part 1 — the two copies diverge and the shared one wins.

Treat “smallest” as a constraint on unnecessary work, not as permission to ship an incomplete or unsafe result.

Do not put the full architecture, historical incident log, every preference, or every topic rule into `AGENTS.md`.

Create `ARCHITECTURE.md` when the project has meaningful structure. It should answer:

- What is this system?
- Where does work start?
- How do the major components relate?
- What are the important boundaries and invariants?
- Where should an agent look next?

**Do not invent a data/ or storage layer speculatively.** If a project consumes an existing external data system, the architecture records how it is reached and which module owns that boundary — it does not add a local data tier for symmetry. Ask before creating any directory whose purpose is storage, caching, or data access, and record where the storage actually lives (hostname or service, not just a folder name) so a later move does not silently break the project.

Create `PROGRESS.md` when work spans sessions or agents. It is a
**present-state index, not a log**: every line answers "what is true now" or
"what do I do next", and detail that is finished leaves the file. It records, in
this order:

- **Current state** — the dated gates baseline (command and observed result) and
  current system status.
- **Active work** — only work genuinely in flight. Empty is a valid, useful state.
- **Blockers and unknowns** — live items only; a resolved blocker collapses to one
  line with a pointer to the ADR or plan that carries the reasoning.
- **Verification status** — one line per verified feature or surface, linked to the
  exec plan in `docs/exec-plans/completed/` holding its evidence.
- **Next useful move** — exactly one concrete step.

Give `PROGRESS.md` no section of its own for decisions, roadmap, or finished
evidence: those belong in `docs/decisions/`, `docs/feature-list.json`, and
`docs/exec-plans/completed/`. Target roughly 150 lines. Growth past that means
completed work is not being moved out, not that the document needs another
section — and a file that only grows stops being read.

Create `CHANGELOG.md` when the project has meaningful user-visible or release-significant changes. Do not fill it with every internal edit.

### 4. Scaffold the `docs/` knowledge store

For a Standard or Full foundation, create only the directories justified by the project:

```text
docs/
├── design-docs/       # durable designs and technical direction
├── decisions/         # MADR records for significant choices
├── exec-plans/
│   ├── active/        # work in progress
│   ├── completed/     # finished plans
│   └── tech-debt-tracker.md
├── generated/         # machine-generated maps, schemas, and reports
├── product-specs/     # user/product requirements when applicable
└── references/        # source notes and external technical references
```

Create `index.md` files where they make discovery easier. A directory with no current content does not always need an index.

For each generated document, record its generator or command and do not hand-edit generated regions. For each topic document, state when it applies. Keep historical notes out of the entry file unless they remain active constraints.

#### A routing document carries a read contract

A document that routes to further records has the same obligation as `AGENTS.md`:
say what is read by default and what is not. The reader must be able to trust the
document without checking the filesystem.

- State the contract in the document itself: what question it answers, that linked
  records are opened only when working the item they own, and which file is the
  canonical source for its question.
- A list of related or reference documents is an audit artifact, not part of the
  working document. Keep it out of the default read path — in its own inventory
  file when the document needs a pointer to it — and give every row three facts:
  its status (canonical, active, historical, missing), the condition for loading
  it, and whether it is on the default read path.
- Verify every row against the filesystem when writing it: a path that no longer
  exists, a closed plan still sitting in `active/`, or a historical document
  listed beside the canonical one is exactly the drift the inventory exists to
  prevent. Record missing and retired paths separately with the reason.
- An inventory answers "what exists, and when do I open it", never "what should I
  work on next". Open work stays in the working document only.
- When the project has a test suite and an inventory, make the harness-invariant
  test check that each listed path exists.

`docs/exec-plans/completed/` is the permanent home of a finished unit's narrative
and verification evidence. `PROGRESS.md` links to it and keeps one line per
verified unit; the plan carries the commands, the observed results, and the
reasoning. A project whose completed-plans directory is empty while its progress
file holds the evidence has no destination for finished work, so the progress file
absorbs it and becomes unreadable.

### 5. Create the feature contract when justified

When the project has multiple independently testable requirements, create:

```text
docs/feature-list.json
```

Use a machine-readable structure such as:

```json
{
  "features": [
    {
      "id": "feature-001",
      "category": "functional",
      "description": "A user can create a new project",
      "steps": [
        "Start the application",
        "Open the project form",
        "Submit valid project details",
        "Verify the project appears in the project list"
      ],
      "passes": false,
      "priority": 1,
      "dependencies": []
    }
  ]
}
```

Requirements:

- Every feature has a stable identifier and independently checkable steps.
- New features start as failing or unverified.
- Agents select one highest-priority incomplete feature at a time.
- Agents change only status/evidence fields when the project convention requires it; they do not delete or weaken requirements to make the project appear complete.
- A feature becomes passing only after its listed checks succeed, with its narrative and verification evidence recorded in `docs/exec-plans/completed/<id>-*.md`.
- Implicit requirements from prompts, plans, or issue discussions are added to the feature contract or deliberately rejected.
- When the project has a test suite and uses `PROGRESS.md` + `docs/exec-plans/completed/` or `docs/feature-list.json`, wire a lightweight mechanical harness-invariant test (for example, `tests/unit/test_harness_invariants.py`) into the standard unit-test gate so the test runner fails closed when a passing feature in `docs/feature-list.json` lacks a matching `docs/exec-plans/completed/<id>-*.md` plan or when `PROGRESS.md` exceeds its ~150-line budget (e.g., a 200-line ceiling).

For a tiny project, do not create a feature list just to imitate a larger harness.

### 6. Add a repeatable startup path

For a runnable application or service, create `init.sh` or the project-appropriate equivalent when it materially reduces startup and verification ambiguity.

It should make the real development/check path obvious and should not hide failures. Document:

- prerequisites;
- setup/install behavior;
- how to start the application;
- how to run the baseline checks;
- how to stop or clean up safely.

Do not create an initialization script that silently deletes data, resets the repository, or rewrites user configuration.

### 7. Add the optional MADR decision layer

For a project with meaningful architectural, data, security, deployment, dependency, interface, or user-visible tradeoffs, strongly recommend:

```text
docs/decisions/
├── README.md
└── 0001-title-with-dashes.md
```

Create `docs/decisions/README.md` with the project’s naming/status rules and the MADR template or a concise local variant.

Create an ADR when a decision will constrain future work. Include:

- context and problem;
- decision drivers;
- considered options;
- decision outcome;
- consequences, including rejected alternatives;
- confirmation evidence;
- status: proposed, accepted, deprecated, or superseded.

Add a short `AGENTS.md` trigger:

```text
For decisions that affect architecture, interfaces, data storage, security,
deployment, dependencies, or major user-visible behavior, create or update an
ADR in docs/decisions/. Read relevant existing ADRs before changing a decision
they constrain.
```

When a decision changes, preserve the old ADR and create a new one that supersedes it. Do not silently rewrite decision history.

### 8. Define proportional verification

Choose verification from the changed boundary:

| Change surface | Minimum evidence |
|---|---|
| Documentation only | Link, format, and repository checks |
| Pure utility or isolated logic | Focused unit tests |
| Module/service interaction | Integration tests |
| API/database/configuration boundary | Integration and runtime checks |
| UI or user workflow | Browser or real-client end-to-end verification |
| Deployment/environment change | Start the real service and exercise the affected path |

For cross-component features:

- define boundaries before writing E2E checks;
- test the real user/system path and important failure behavior;
- treat unit tests as necessary but insufficient evidence;
- make failures state what failed, why it matters, and how to fix it;
- promote recurring defects into tests, lints, or other executable checks;
- record the exact command and observed result.

E2E provides integrated evidence; it does not prove the absence of all defects. Skipped or unavailable verification is `unverified`, not passing.

### Agent-generated test guardrails

Before coding, state the behavior, failure modes, and test layer:
- E2E: critical user workflows.
- Integration: system boundaries.
- Unit: deterministic logic.

Agents reliably produce a large volume of low-value unit tests. Push back on that by default: a smaller number of tests that would actually fail if the feature regressed beats a broad shallow suite.

Write and run a test that fails before implementation. Reject tests that only inflate coverage, duplicate assertions, test internals or trivial constants, or mock away real behavior. Every test must name a plausible regression it catches. If you cannot name the regression, do not write the test.

One test that would fail loudly on a real regression is worth twenty that assert getters, private helpers, or library behavior the project does not own.

Use E2E for cross-boundary features, not as the sole testing layer. Retain the exact command and failure artifacts when available. Tests after code are acceptable for regressions, legacy characterization, or external contracts; state what they protect.

### 9. Establish the first state

Run the project’s real setup and verification commands when safe. Record the exact
result once, in the place that owns it: the dated gates baseline in `PROGRESS.md`
for the current state of the repository, and the unit's exec plan for per-feature
evidence. Do not paste the same command history into both.

If the user authorized an initial commit, commit the foundation with a descriptive message. Otherwise leave the foundation uncommitted and report that boundary. Never commit or push solely because the skill was invoked.

### 10. Report the foundation

Report:

```text
Foundation tier: <minimal | standard | full>
Applicability matrix: <every candidate with create, preserve, or not applicable plus evidence>
Created: <exact files and directories>
Skipped: <only conditional files marked not applicable, with concrete evidence or explicit user decision>
Canonical map: <AGENTS.md and deeper sources>
Feature contract: <path or not applicable>
Decision layer: <path or not applicable>
Verification: <exact commands and results>
Repository state: <branch and clean/dirty status>
Next useful move: <one concrete step>
```

## Completion criteria

A foundation is complete only when:

- the selected tier is justified from intended project scope, not merely current implementation state;
- the applicability matrix covers every candidate and every omission has a valid disposition;
- every selected-tier baseline artifact is created or explicitly preserved;
- every conditional artifact with an evidenced project surface is created;
- existing context and generators were checked before writing;
- `AGENTS.md` is a short router when present, and contains the mandatory rules verbatim (reply protocol, planning, testing, end-to-end verification, invariants and boundaries, session discipline, verification errors, completion, status footer, instruction hygiene);
- the reply-protocol placeholder was replaced with a real form of address, not left as `[your name]`;
- no data, storage, or cache layer was created without an explicit reason and without recording where the storage actually lives;
- architecture, progress, decisions, plans, and feature state have distinct homes;
- `PROGRESS.md` is a present-state index: it holds the dated gates baseline, the work
  in flight, live blockers, and one next move — every completed unit's narrative and
  evidence is in `docs/exec-plans/completed/` with one line left behind, and no
  decision, roadmap, or per-feature evidence history has a section of its own there;
- entry documents that link further records state their read contract, and any
  reference inventory is separate, audit-only, and verified against the filesystem;
- every created document has a purpose and is not an empty placeholder;
- startup and verification commands are known or marked unknown;
- initial feature status is explicit when a feature list exists;
- actual verification results are recorded;
- unrelated existing files and work are preserved;
- the repository state and any commit boundary are reported honestly.

## References

Read `references/source-index.md` for the OpenAI, Anthropic, Walking Labs, and MADR sources behind this workflow. Use the references selectively; do not load all source copies into normal task context.
