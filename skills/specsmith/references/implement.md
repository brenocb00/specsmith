# Phase: implement

Execute `tasks.md` story by story, test-first, until every story is green.

## 1. Gate

Read `tasks.md`, `plan.md`, `data-model.md` when present, the spec scenarios, and `rules.md`.
When the consistency section has open CRITICAL findings, list them and stop, unless the user waives them; record a waiver in the ledger.
When tasks still carry `(needs A-NN)`, ask the user to confirm or change those assumptions first, and update the ledger.

**Commands.** This phase cannot run without the Commands section of `rules.md`: the test levels, each test command with its speed, its single-test form and what it needs, plus lint and typecheck.
When `rules.md` is missing, or that section lacks any of these, stop and ask for `/specsmith setup`; do not look the commands up yourself.

**Resume.** This phase runs in several turns: it stops for questions, commit checkpoints, and failures.
When some tasks are already `[X]`, continue from the first unchecked task and keep the existing baseline.
This holds whether the turn starts with the command or with a plain request to continue.

## 2. Guards

Every run of a command from `rules.md` (tests, lint, typecheck, build) goes through these guards, in the baseline, in every story, and before closing.

- **Irreplaceable data.** Before the run, check the guard of each store under "Data that cannot be regenerated" in `rules.md`. When a guard fails or cannot be checked, do not run the command: report it and stop.
- **Backup.** Before the first command this phase runs, whether or not the baseline runs anything, run the backup command of each store that has one, and report where the copy went.
- **Working tree.** Snapshot the working tree's content before and after the run: the diff against the last commit (`git diff HEAD --binary`) plus every untracked, non-ignored file with a hash of its content. Comparing content, not the list of changed files, also catches a write to a file that was already modified. When the snapshot changed, stop: a command writes instead of checking. Report the command and the changed files, leave them as they are for the user to inspect, and ask for a checking variant to record in `rules.md`.

## 3. Baseline

Before changing any code, the baseline needs a result for every test command of `rules.md`, the slow suites included, plus lint and typecheck.
Run each command through the guards, except a command whose entry in the test record (below) is valid: take its result from the entry.
Write the totals of passed, failed, and skipped to the baseline section of `tasks.md` (`formats/tasks.md`), with every failure and every group of skipped tests with its reason: these are the failures and the skips the change did not cause.
Failures and skips taken from an entry count the same as those of a fresh run.
Mark each reused result with the date of the run it came from.
An empty baseline is written too, as "no failures, nothing skipped".

### The test record

The **test record** holds the latest result of each command of `rules.md`, so a command is not run twice on the same code.
A result is a fact about a state of the files, not about a feature.

- **Where.** The file `specsmith/test-record.md` inside the folder `git rev-parse --git-common-dir` prints. It is never committed, and every worktree of the clone shares it.
- **State hash.** A hash of every file git does not ignore, committed or not. Compute it on a temporary index, so the real index and the frozen tests stay untouched: copy the index file (`git rev-parse --git-path index`) to a temporary path when it exists, then run `git add -A` and `git write-tree` with `GIT_INDEX_FILE` set to that path. Files git ignores, such as `.env`, are not in the hash.
- **Entry.** One per command, the latest only: the command text as `rules.md` has it, the state hash, the date, the totals of passed, failed, and skipped, each failure, and each group of skipped tests with its reason.
- **Writing.** Write the entry every time a whole command runs through the guards: in the baseline, in a story, or before closing. A filtered run (one test, one file) writes nothing.
- **Valid.** An entry is valid when its command text equals the one in `rules.md` and `git diff --name-only <entry hash> <current hash>` lists nothing, or lists only documentation specsmith itself writes: files under the spec root, `rules.md`, the glossary, the ADR folder, and the doc targets named in `rules.md`. Any other changed file makes it invalid, a whitespace change in a test file included. This is a mechanical check: never judge that a change is too small to matter.
- **When in doubt, run.** With no git repository, no entry, an unreadable entry, or a hash git can no longer compare, run the command.
- **Fresh baseline.** When the user's notes ask for a fresh baseline, run every command.

Only the baseline and the close take results from the test record.
Every run inside a story, and every rerun that investigates a failure, is a real run.

## 4. Work each story phase

Take the Foundation phase first when it exists, then the story phases in order.
Inside a phase, run `[P]` tasks together when your environment allows; run the rest in order.

For each story:

1. **Red.** Write the test tasks, following the test rules below, and change the existing tests the tasks name to their new expectation. Run only these tests, with the single-test form of their command, and watch each fail for the reason the scenario describes. Each one is then a frozen test (section 6).
2. **Green.** Before creating any file, read the analogue the plan names and follow its structure, naming, and helpers. Implement the layer tasks until the story's tests pass, still running only the story's tests.
3. **Verify.** Run the story's verification task: drive the feature as an end user would and record what you saw next to the task. Then handle each `[user]` task as described below.
4. **Check.** Run the fast checks of `rules.md` and the tests on the story's `Regression:` line, then check the frozen tests (section 6). The story is done when nothing fails outside the baseline and no more tests are skipped than in the baseline.

Mark each task `[X]` in `tasks.md` the moment it completes, and report progress per task.

**A test must run.** A skipped test is neither red nor green.
When a test of the story needs a flag, a user, or data to run, set that up as the Needs of its command in `rules.md` say, inside the Environments limits; when you cannot, end the turn with what is missing.

**A test that passes before the implementation exists.** First check in the code whether the behaviour already exists.
When it does, keep the test as regression coverage: prove it can fail (break the behaviour locally, or invert the expectation once, then restore), mark its task done as "already satisfied", and list it in the report.
When it does not, the test is vacuous: fix it until it fails for the reason the scenario describes.

**`[user]` tasks.** A `[user]` task asks for a judgment only the user can make.
Drive the feature as far as you can first, then end the turn with: what you observed, labelled as your own view; any fact that affects the judgment (a number, a contradiction with the spec); and what to try.
The next turn records the user's answer next to the task and marks it `[X]`; never mark it from your own observation.
A fact you find that contradicts the spec is reported as a finding, whatever the user's judgment.

## 5. Test rules

Every test this phase writes or edits follows these rules; existing tests it does not touch are left as they are.

- It asserts the observable result of the scenario's "then", not which internal functions were called.
- Its expected values come from the spec and its examples, never from running the code and copying the output. One case per example, cited in the test by its ID (`US-1/2a`).
- It never mocks the behaviour under test. It mocks only the boundaries `rules.md` lists.
- A snapshot is never the only assertion of an `[auto]` scenario.
- It is deterministic: it waits for a condition, never for a fixed time, and time and randomness are injected or seeded.
- It creates the data it needs and removes it afterwards. It never skips itself because data is absent.
- Tests, assertion messages, and logs never print credentials, tokens, or connection strings; mask them.

## 6. Frozen tests

A **frozen test** is a test that has failed for the reason its scenario describes.
From that moment its expectations are the user's to change, not yours.

**Freeze.** When a test is confirmed red, stage its file (`git add <test file>`; never commit).
Tests that existed before the change are frozen from the start, as committed.
`git diff` on the test files then shows every edit made to a frozen test, and nothing else: a new test is not in it until it goes red and is staged.

**Edits.** An edit to a frozen test is one of three kinds:

- **Mechanical**: imports, setup and teardown, renamed identifiers, fixture paths. Every assertion and every case stays as it was. Make the edit, log it in the test changes section of `tasks.md` (`formats/tasks.md`), and stage the file again.
- **Planned**: a change to an existing test that the plan lists as invalidated and a task names. Make it in the Red step, log it, and stage the file.
- **Anything else ends the turn**: changing an expected value, removing a case, skipping or disabling the test, loosening an assertion, or keeping the expectation but changing how it is observed (a wait, a polling loop, a different thing looked at). Do not make the edit. Quote the spec line, show the test before and after, say which of the two you believe is wrong and why, and leave the remaining tasks unchecked. The next turn applies the user's answer, logs it, and resumes; an answer that changes behaviour is recorded in the ledger first.

**Check.** Before a story closes, run `git diff` on the test files.
Every edit it shows must already be in the test changes section; one that is not is undone or put to the user as above.

## 7. Commit checkpoints

A `Commit:` line in `tasks.md` marks work that must land in its own commit.
When every task above it is `[X]` and the checks pass, stop: list the files for that commit with the proposed message, and end the turn.
Continue from the next task once the user has committed or told you to commit.

## 8. When something fails

- A failing test reveals a bug or a wrong test. Fix the code. When you believe the test is wrong, that is the user's call: section 6.
- An existing test that fails and is not listed in the plan as invalidated is a regression until shown otherwise. When you believe the change makes its expectation wrong, end the turn with the requirement that says so.
- A failure outside the baseline is a regression until shown otherwise, and so is a test that ran in the baseline and is now skipped. When it passes when run alone, run it alone three more times and the full suite once more. Report it as flaky, with that evidence, only when it passes alone every time and the change touches nothing it exercises; the user decides whether to accept it.
- Stop on a failed sequential task and report the error with its context. For `[P]` tasks, finish the others and report the failures together.
- An unfixable failure ends the phase early: report what is done, what failed, and what the user must decide.

## 9. Decisions during implementation

Implementation keeps meeting small questions the plan did not answer.

- A question with one obvious answer from the code or `rules.md` is a fact: follow it.
- A choice nobody can observe from outside the code (where a helper lives, how a module is imported) is a technical decision: record it in the ledger with `**Kind:** technical` and list it in the report.
- A question with real alternatives that change behaviour (what the user sees, what is stored, what an API returns) is the user's decision. Write the question with your recommendation, leave the remaining tasks unchecked, and end the turn. The next turn records the answer in the ledger and resumes.

`implement` never writes `A-NN` entries: an assumption adopted here is a decision the user never made.

When the code must diverge from the plan in a way that changes behaviour or contradicts a ledger entry, that is the user's decision too.
List structural deviations (an extra helper, a refactored test) in the final report; `doc` reconciles the plan with them.

Tell the user explicitly about every manual step the change needs (a migration to run, a secret to set, a service to enable), as `rules.md` requires.

## 10. Close

End every turn of this phase with this check: when every task is `[X]` and every story's tests are green, run every test command of `rules.md`, the slow suites included, plus lint and typecheck, through the guards.
A command whose entry in the test record is valid (section 3) is not run again: its entry is the result.
When nothing fails outside the baseline and no more tests are skipped than in the baseline, close the phase.
A turn that stops early (a question, a `[user]` task, a checkpoint, a failure) does not close.

1. Append the coverage matrix to `tasks.md` from `formats/tasks.md`: one row per scenario, with its requirement, its test (file and test name) or verification outcome (who verified it, and the user's answer for a `[user]` task), and its status.
2. Set the ledger status to `implemented`.
3. Verify on disk: `tasks.md` and the files the plan named.
4. Report, in the conversation language, the totals of passed, failed, and skipped against the baseline, which of them were taken from the test record, every row of the test changes section, the tests marked already satisfied, the coverage matrix gaps, the manual steps pending, and suggest `/specsmith doc`.
