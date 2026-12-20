# Phase: tasks

Break the plan into an ordered, executable `tasks.md`, then check spec, plan, and tasks for consistency before any code is written.

## 1. Load

`spec.md`, the active change's ledger, `plan.md`, `data-model.md` when present, and `rules.md`.

## 2. Generate

Write `<change>/tasks.md` from `formats/tasks.md`.

**Phases**

- **Foundation**, only when a real prerequisite blocks every story (a new dependency, a schema migration, a refactor the plan or `rules.md` require before the feature, such as extracting code from an oversized file). Omit it otherwise.
- **One phase per user story**, in the spec's priority order. Each phase is a vertical slice: when it is done, its story works and its tests are green on their own.

**Commit checkpoints**

When `rules.md` or the plan require a unit of work to land in its own commit (a pure refactor before the feature, a migration), end that unit with a `Commit:` line carrying the proposed message.
`implement` stops at each one for the user to commit.
Add none where nothing requires a separate commit.

**Order inside a story phase**

1. Test tasks, written first: each test is expected to go red. One task per test file, covering every `[auto]` scenario of the story that lands in that file and naming each scenario and its examples.
2. One task per existing test the plan lists as invalidated by a requirement of this story: the test is changed to its new expectation, and is expected to go red.
3. Implementation tasks, one per architecture layer the plan names, in the layer order of `rules.md` or the plan.
4. Verification of the story's `[manual]` scenarios:
   - one verification task for the scenarios whose result the agent can check itself (a bar shows, a count appears), saying how to check them;
   - one `[user]` task for the scenarios that ask for a judgment or a perception (fair, visible, audible, feels right), saying what to try and what to answer. `implement` ends the turn at it.
5. A `Regression:` line naming the slow tests of the plan's regression scope for the files this story modifies. Add none when the story modifies no file in that scope.

**Test level**

Give each test task the lowest **test level** of `rules.md` that can observe the "then" of its scenarios, and name the level in the task line.
A lower level is cheaper to run on every story, so a test placed above the lowest level says why in the task line (for example "because only the real database enforces the constraint").

**Every task**

- follows the line format of `formats/tasks.md`, with its exact file path;
- cites the requirements it serves (`→ FR-002, FR-004`);
- carries `[P]` only when it touches different files from every unfinished task it could run beside, and depends on none of them;
- carries `(needs A-NN)` when it depends on an unconfirmed assumption;
- is specific enough that an agent with no other context can complete it.

Generate only the task kinds the change needs; skip every kind `rules.md` lists under tasks never generated.

## 3. Check consistency

Run these passes over spec, ledger, plan, and tasks without editing any of them.
Cap the findings at 50 and summarize any overflow.

| Pass | Finds |
|------|-------|
| Coverage | an `FR` with no task; an `[auto]` scenario or an example with no test task; a `[manual]` scenario with no verification or `[user]` task; a test the plan lists as invalidated with no task; a task with no `FR`; a ledger entry reflected nowhere in spec or plan |
| Tags | a scenario with neither `[auto]` nor `[manual: <reason>]`; a test task above the lowest test level with no reason |
| Assumptions | tasks marked `(needs A-NN)` |
| Rules | a requirement, plan item, or task that conflicts with `rules.md` or an ADR |
| Ambiguity | vague adjectives without a measure; leftover placeholders (TODO, ???, `<...>`) |
| Duplication | near-duplicate requirements or tasks |
| Terminology | one concept named differently across artifacts or against the glossary |
| Ordering | a task scheduled before a task it depends on |

Severity:

- **CRITICAL**: a rules or ADR conflict, an uncovered requirement that blocks a story, a missing core artifact.
- **HIGH**: a conflicting or duplicate requirement, an untestable scenario, a task depending on an assumption.
- **MEDIUM**: terminology drift, an under-specified edge case.
- **LOW**: wording; a scenario with neither tag, which is treated as `[manual]` and never blocks `implement`.

Append the result to `tasks.md` as the consistency section of `formats/tasks.md`, listing every CRITICAL and HIGH finding as open.

## 4. Offer fixes

Propose concrete edits for the CRITICAL and HIGH findings and apply them only with the user's approval.
A fix that changes behaviour is a decision: record it in the ledger first.
Mark each fixed finding resolved in the consistency section.

## 5. Close

The phase is done when every story has its test, implementation, and verification tasks, every scenario is covered by one of them, and the consistency section is written.

1. Set the ledger status to `tasked`.
2. Verify on disk: `tasks.md`.
3. Report, in the conversation language, the task count per story, the `[user]` tasks, the parallel opportunities, and the open findings by severity, and suggest `/specsmith implement`. Open CRITICAL findings block `implement` until resolved or waived by the user.
