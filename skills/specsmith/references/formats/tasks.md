# Tasks format (`tasks.md`)

Lives in the change directory.
Translate the section titles into the artifact language; keep the line format and fixed tokens.

```markdown
---
feature: <feature path>
change: root | evolutions/NNN-<slug>
---

# Tasks: <feature title>

## Foundation (only when a prerequisite blocks every story)
- [ ] T001 <description> in <path>
- Commit: refactor: <proposed message>

## US-1 - <title> (P1)
Goal: <what works when this phase is done>

- [ ] T002 [US1] Test (red) US-1/1 (a, b) and US-1/3 at <test level> in <test path> → FR-001
- [ ] T003 [US1] Test (red) US-1/4 at <higher test level>, because <why no lower level can observe it>, in <test path> → FR-002
- [ ] T004 [US1] Update test <test file> › <test name> to <new expectation> → FR-002
- [ ] T005 [P] [US1] <layer task> in <path> → FR-001
- [ ] T006 [US1] <layer task> in <path> → FR-001, FR-002 (needs A-05)
- [ ] T007 [US1] Verify US-1/2 by <how the agent checks it>
- [ ] T008 [US1] [user] Judge US-1/5: <what to try and what to answer>
- Regression: <slow tests from the plan's regression scope for the files this story modifies>

## US-2 - <title> (P2)
...

## Consistency
| ID | Pass | Severity | Where | Finding | Recommendation | State |
|----|------|----------|-------|---------|----------------|-------|
| C1 | Coverage | CRITICAL | spec FR-004 | No task serves FR-004 | Add a layer task in US-2 | open |

Coverage: <requirements with at least one task> / <total requirements>; `[auto]` scenarios with a test task: <n> / <total>; `[manual]` scenarios with a verification or `[user]` task: <n> / <total>.

## Baseline (written by implement before any change)
<date>, <commit>: <n> passed, <n> failed, <n> skipped.
- <command>: <n> passed, <n> failed, <n> skipped. <"run now", or "reused from the test record, run of <date>">
- Failed: <test file> › <test name>: <one-line failure reason>
- Skipped: <n> tests, <reason, for example "`RUN_DB_TESTS` is not set">

## Test changes (written by implement)
| Test | Change | Kind | Reason or answer |
|------|--------|------|------------------|
| <test file> › <test name> | <what changed> | mechanical | <why no assertion or case changed> |
| <test file> › <test name> | <before → after> | decided by the user, <date> | <the user's answer> |
| <test file> › <test name> | <before → after> | planned | <the plan's row and its FR> |

## Coverage matrix (written by implement)
| Scenario | Requirement | Test or verification | Status |
|----------|-------------|----------------------|--------|
| US-1/1 | FR-001 | <test file> › <test name> | pass |
| US-1/3 | FR-001 | <test file> › <test name> | pass, already satisfied |
| US-1/2 | FR-002 | checked by the agent, <date>: <what was seen> | pass |
| US-1/5 | FR-002 | judged by the user, <date>: <their answer> | pass |
```

## Line format

`- [ ] T<NNN> [P]? [US<N>]? [user]? <description with exact path> → <FR list>? (needs A-NN)?`

- Task IDs are sequential in execution order and unique within the feature.
- `[US<N>]` appears on every task inside a story phase and nowhere else.
- One task per architecture layer per story; a layer task may create several files in one folder.
- A test task names every scenario it covers, with its examples, and its test level. Coverage is counted in scenarios, not in tasks.
- `[user]` marks a task only the user can complete: `implement` ends the turn there and records the user's answer.
- A `Regression:` line has no checkbox and no ID; it names the slow tests `implement` runs when the story's tasks are done.
- A checkpoint line `- Commit: <proposed message>` has no checkbox and no ID; it closes the unit of work above it, back to the previous checkpoint or the start of its phase.
