---
feature: specsmith
change: root
status: implemented
---

# Decisions: specsmith

Build one generic, reusable skill that runs a spec-driven workflow on top of Matt Pocock's grilling, keeping the strengths of a project-specific Spec Kit fork (originally written for Copilot and ported to Antigravity).

## D-01 - Target platforms
**Decision:** Any agent that reads the Agent Skills format (`SKILL.md`), tested on Claude Code and Antigravity.
**Why:** The skill must outlive any one tool, so it names no tool-specific functions, uses no `handoffs:`, and never needs one skill to load another.
**Status:** decided

## D-02 - Packaging
**Decision:** One user-invoked skill with phase subcommands (`/specsmith <phase>`); each phase lives in its own reference file loaded on demand.
**Why:** The most reported failure of `grill-with-docs` is a skill that fails to load the skills it delegates to. One skill removes that failure, and per-phase files keep later steps out of view.
**Status:** decided

## D-03 - Optional phases
**Decision:** Market research becomes a fact lookup inside `grill`; `prototype` stays as an optional phase between `grill` and `spec`.
**Why:** Validating a new screen before the spec is a genuine strength of the original fork; a separate discovery phase duplicated the interview.
**Status:** decided

## D-04 - Grilling is vendored
**Decision:** The grilling protocol and the glossary and ADR formats are adapted into the skill, with MIT attribution.
**Why:** A runtime dependency on another skill reproduces the loading failure D-02 avoids.
**Status:** decided

## D-05 - Assumption policy
**Decision:** Grill until the frontier is empty; the user may say "assume the rest" at any time, and each remaining question becomes an `A-NN` entry with the recommended answer, listed in the spec and flagged on dependent tasks.
**Why:** Spec Kit caps questions and assumes silently; grilling forbids silent assumptions. Visible assumptions keep the speed without the silence.
**Status:** decided

## D-06 - Language
**Decision:** Skill instructions in English. The artifact language has no default: it is the first question of `setup`, or of the first phase when `setup` never ran.
**Why:** English makes the skill shareable; the artifact language belongs to each project.
**Status:** decided

## D-07 - Name and location
**Decision:** `specsmith`, in its own git repository.
**Why:** Chosen by the user among anvil, crucible, temper, whetstone, specsmith, crossexam.
**Status:** decided

## D-08 - Artifact layout
**Decision:** `GLOSSARY.md` at the root, ADRs in `docs/adr/`, rules in `docs/specsmith/rules.md`, features under a spec root whose path pattern comes from `setup` (flat by default, hierarchical when the project needs it).
**Why:** A configurable pattern lets a product hierarchy (system, module, tab) fit without hard-coding it.
**Status:** decided

## D-09 - Ledger format
**Decision:** `decisions.md` per change, with `D-NN` decisions and `A-NN` assumptions in one sequence per feature; superseded entries stay; each requirement cites its source entry.
**Why:** It closes grilling's documented gap: decisions that never leave the chat.
**Status:** decided

## D-10 - No global state
**Decision:** The active feature comes from the argument or the conversation, never from a global state file.
**Why:** Parallel sessions on different features break a single `feature.json`, as the original fork itself admitted.
**Status:** decided

## D-11 - What setup records
**Decision:** Artifact language, spec path pattern, canonical commands, architecture and conventions with reasons, workflow constraints, documentation targets, and an optional suggestion hook in `AGENTS.md` or `CLAUDE.md`.
**Why:** These are what an agent cannot find by looking; one-lookup facts stay in the environment.
**Status:** decided (extended by D-28, D-29, and D-51)

## D-12 - Invocation and gates
**Decision:** The skill fires only when the user types it, and every phase stops at its end and names the next command. Interception of natural-language feature requests becomes an optional one-line suggestion hook.
**Why:** The original fork's forced interception hijacked every request; a suggestion keeps the user in charge.
**Status:** decided

## D-13 - Spec content
**Decision:** Keep user stories with Given/When/Then scenarios, two-way links between scenarios and requirements, the `[auto]` tag, success criteria, edge cases, out of scope, and evolution history. Validate inside the phase instead of a separate checklist file. The flow diagram is optional.
**Why:** Traceability was the fork's strongest asset; the checklist file and the mandatory tab-based diagram were overhead or product-specific.
**Status:** decided (gap handling superseded by D-22; tags and examples extended by D-37 and D-40)

## D-14 - Test order
**Decision:** Test-first per user story for `[auto]` scenarios (red, then green); scenarios without `[auto]` are verified end to end or by hand and recorded.
**Why:** The fork contradicted itself (tests last in tasks, TDD in implement); the scenarios already exist, so test-first is nearly free.
**Status:** decided (refined by D-33 to D-52)

## D-15 - Task format
**Decision:** Keep the strict checklist line (`- [ ] T001 [P] [US1] description in path`) and one task per layer per story, adding the requirements each task serves.
**Why:** Requirement references make the coverage check mechanical.
**Status:** decided

## D-16 - Consistency check
**Decision:** The former analyze step runs automatically at the end of `tasks`, read-only, with open CRITICAL findings blocking `implement`. It adds two passes: every ledger entry reflected, and tasks depending on unconfirmed assumptions.
**Why:** A separate command was easy to skip; the new passes tie the check to the ledger.
**Status:** decided

## D-17 - Plan artifacts
**Decision:** Everything goes in `plan.md` sections; `data-model.md` only when data changes, contracts only for external interfaces. Unresolved technical choices get a short grilling round recorded in the same ledger.
**Why:** Fewer files, one place for every decision.
**Status:** decided

## D-18 - Doc scope
**Decision:** `doc` always reconciles spec, plan, data model, tasks, glossary, and ADRs with the built code; other documentation targets come from `rules.md`. Every divergence is asked, never silently edited.
**Why:** The fork's doc targets were product-specific folders.
**Status:** decided

## D-19 - Distribution
**Decision:** Repository in the Agent Skills layout (`skills/specsmith/SKILL.md` plus `references/`), installed by copying into `.claude/skills/` or `.agents/skills/`. A Claude Code plugin manifest may come later.
**Why:** Copying a folder works in every agent that reads skills.
**Status:** decided

## A-20 - Status lives in the ledger
**Assumption:** A change's status lives in the front matter of its ledger, not of `spec.md`.
**Why:** Supersedes the earlier choice of `spec.md`: `grill` runs before any spec exists, and an evolution needs a status of its own while the spec stays shared.
**Status:** confirmed

## A-21 - Fixed tokens
**Assumption:** IDs and tags (`D-NN`, `A-NN`, `US-N`, `FR-NNN`, `SC-NNN`, `TNNN`, `[P]`, `[auto]`) stay in English in every artifact language; headings are translated.
**Why:** Every phase must find them reliably regardless of language.
**Status:** confirmed

## D-22 - Spec closes small gaps itself
**Decision:** When `spec` finds ledger gaps, it closes them with rounds before writing, recording each answer in the ledger; it sends the user back to `grill` only when a whole coverage category was never explored.
**Why:** In the end-to-end test, four small gaps cost a full extra grill session; asking in place keeps the ledger-first rule without the round trip.
**Status:** decided

## D-23 - Existing agent rules stay the authority
**Decision:** When a project already keeps its rules in an agent file every session loads (`AGENTS.md`, `CLAUDE.md`), `setup` records that file as the authority in a new `Authority` section of `rules.md` and writes only specsmith-specific rules; it imports rules into `rules.md` only when no such file exists or the user asks.
**Why:** Testing `setup` on a real production project showed that copying `AGENTS.md` into `rules.md` creates two sources of truth that drift, which that project's `CLAUDE.md` explicitly forbids.
**Status:** decided

## D-24 - Tightened rules after the production-project test
**Decision:** Four rules were tightened after running grill, spec, and plan on two real features of a production project: `A-NN` entries come only from "assume the rest", and grill closes with a final round for anything still open; an interpretation between readings is a spec gap the user decides; round numbering continues from the highest `D-NN` or `A-NN` in the ledger; the conversation language is stated as never coming from the language of the instructions.
**Why:** In the test, grill recorded four assumptions nobody was asked about, spec settled two interpretations alone, round IDs collided with assumption IDs, and plan answered in English twice while everything else was in Portuguese.
**Status:** decided

## D-25 - Environments are part of setup
**Decision:** `setup` asks which environments exist, how the project selects one, and which side effects leave the machine, and records what each phase may touch in an `Environments` section of `rules.md`. Without that section, only `implement` touches databases or external services, and only non-production ones; a fact only production can answer becomes a manual step with the exact command.
**Why:** On a production project, setup never asked about test versus production, and the project rules covered only the database, not bank APIs, email, or paid APIs.
**Status:** decided (default refined by D-28)

## D-26 - Implement stops, resumes, and measures against a baseline
**Decision:** `implement` never writes `A-NN`: a behaviour question ends the turn with the question, and the next turn resumes from the first unchecked task, with or without the command. A technical choice nobody can observe from outside the code is recorded with `Kind: technical`. Before changing code, `implement` records a baseline of existing test, lint, and typecheck failures in `tasks.md`; "green" means nothing fails outside it, and a new failure counts as flaky only with rerun evidence. `tasks` marks required separate commits with `Commit:` checkpoint lines, and `implement` stops at each one for the user to commit. Every turn of `implement` ends by closing the phase when all tasks are done. The gate ends the turn and waits for an explicit answer. Tests never print credentials.
**Why:** Across four features of a production project, implement adopted three UI assumptions instead of asking, compared its E2E failures to nothing while the suite already had ten, merged refactors that the project required in their own commits, and left the status unset after a resumed run; `doc` then ran past the gate, and a test printed the test database password.
**Status:** decided (baseline extended by D-41 and D-53 to D-59, test changes by D-35, run cadence by D-34)

## D-27 - Conversation language at the top and in every report
**Decision:** The conversation-language rule opens `SKILL.md`, states that it also holds when a session is resumed, and every phase's report step says to report in the conversation language.
**Why:** After D-24, a resumed grill still answered in English to a Portuguese message, so the orchestrator had to append "answer in Portuguese" to every prompt.
**Status:** decided

## D-28 - Commands only check, and real data is production whatever its name
**Decision:** `setup` reads each command's full definition and records only checking commands; one that writes files, schema, or data gets a checking variant or is replaced. `implement` checks the working tree before and after the baseline run and stops when it changed. `setup` asks, for each data store, whether it could be fully regenerated if wiped, and records the stores that could not under Environments. Without that section, `implement` touches only stores it can prove disposable; any other store is production, whatever its environment is called.
**Why:** A baseline run of `eslint --fix` or `prettier --write` would rewrite the repository before the change began. In a local-first single-user app the development database holds real data, and an agent following D-25 would have treated it as safe because it was not called production.
**Status:** decided (run-time checks refined by D-30)

## D-29 - Artifact locations
**Decision:** `rules.md` gains an Artifact locations section for ADRs and the glossary, filled by `setup` from existing records: use the existing location or create the default. ADRs may be "none", in which case the rationale stays in the ledger; the glossary always has a location. Planning and history documents stay under Documentation targets. The README gains a "When not to use it" section instead of a lighter mode.
**Why:** The ADR format already deferred to a location in `rules.md` that no section held and `setup` never asked about. Skipping the glossary would add a special case to every phase that reads it. A lighter mode would break the guarantee that every decision reaches the ledger (D-12).
**Status:** decided

## D-30 - Guards around every command run
**Decision:** Every run of a command from `rules.md` in `implement`, not only the baseline, goes through guards. Before the run, the guard of each store under "Data that cannot be regenerated" must pass, or the command does not run; `setup` records that guard (usually the setting that selects the store and the value it must not hold) and an optional backup command, which runs once before the baseline. Around the run, a snapshot of the working tree's content (the diff against the last commit plus untracked files with content hashes) must not change.
**Why:** The `git status` check from D-28 cannot see gitignored files, where irreplaceable databases usually live, and misses a write to a file that was already modified. Checking before the run prevents the damage instead of detecting it afterwards, which matters because the data cannot be rebuilt and a live app may write to its store on its own, making a before-and-after fingerprint noisy. Tests run in every story, so a guard around the baseline alone would cover one run out of many.
**Status:** decided

## D-31 - Assess command and the pushback rule
**Decision:** A `/specsmith assess [feature] [point]` command gives an honest assessment of one point at any time, inside a phase or outside any feature: it checks the facts the point rests on, weighs every alternative against the same stated criteria, and reports the strongest case, pros, cons, any unconsidered option, a verdict that may agree or disagree, what would change it, and the remaining risk. It passes no gate, sets no status, and records a decision only after the user answers. Alongside it, a standing Pushback rule in `rounds.md`, referenced from every phase, makes the agent weigh any counterargument in a few lines before accepting it. The command lives only in specsmith for now.
**Why:** In real use the agent accepted a user's counterargument instantly; the conclusion may have been right, but nobody weighed it. A command alone fires only when the user already suspects a problem, so the standing rule covers the cases they do not. Neutral names were preferred over "pushback", which would bias the agent toward disagreeing, and over "reassess", which implies a prior assessment.
**Status:** decided

## D-32 - The round is the visible end of the turn
**Decision:** `rounds.md` requires every round to be the last text of the turn, each question in full in the template, written after any end-of-turn call the environment requires. The agent never summarizes a round, calls it sent, or lets a question in a host widget replace it, and checks before ending the turn that every ID it asks appears with its question and recommendation.
**Why:** In real use in the Claude desktop app, two rounds (a final grill round and a plan question) never reached the user: the agent narrated them ("the final round has three questions, the one that matters is D-55"), said the round was sent, and put a generic "How do you answer the final round?" in the app's next-step box, which holds one short question and cannot carry a round. The transcript showed the template was never written, so the text was not hidden by the app; the rule gives the agent something explicit to weigh against the host's push toward a short recap and one question.
**Status:** decided

## D-33 - Scope of the test rules change
**Decision:** The change closes four gaps in how tests are defined: which concrete cases a scenario's test covers, which level the test runs at (unit, integration, end to end), what a test may assert, and how the `[auto]` tag decides whether a scenario gets a test at all.
**Why:** Today the skill says one test task per `[auto]` scenario and leaves the rest to the closest analogue. Cases matter most, because reviewable cases are the only defence against a scenario misread the same way in the test and in the code. The tag is in scope because a scenario left untagged escapes every other rule.
**Status:** decided

## D-34 - When each suite runs
**Decision:** `implement` runs a fixed floor plus a regression scope named in `plan`. The floor: only the story's own tests during red and green; the fast checks (fast test suites, lint, typecheck) at the end of each story; every suite, slow ones included, at baseline and before close. On top, `plan` lists for each file the change modifies the existing slow tests that exercise it, found by searching the tests, and `implement` runs that scope at the end of the story that touches the file. `setup` records which commands are fast and which are slow.
**Why:** The user proposed deciding the cadence before `implement`, from what the change touches. In one production project the fast suite takes 67 s for 3249 tests while the end-to-end suite takes an estimated 13 to 40 minutes, and most stories modify existing files, so a full run after every story is not workable. A scope that is a list of test files in the plan is reviewable and checkable; the full run before close still catches a regression outside it, later and harder to attribute.
**Rejected:** A full run after every story (today's rule); the same fixed tiers for every change; asking the cadence in a `plan` round for every change.
**Status:** decided

## D-35 - Tests are frozen once they fail for the right reason
**Decision:** Once a test has failed for the reason its scenario describes, it is frozen. Changing an expected value, removing a case, skipping the test, or loosening an assertion ends the turn with the spec line quoted, and the user decides. Mechanical fixes stay allowed and are logged. No separate test author, not even as an optional path.
**Why:** Today `implement` may change a test "when the spec shows the test expects the wrong behaviour" and judges that alone. Test-first already keeps the author from fitting tests to code; the damage happens in the green step, when someone must say whether the test or the code is wrong, and only moving that judgment to the user closes it. An optional separate author would behave differently per agent for a small gain.
**Rejected:** A different session or subagent writing the tests: it does not stop anyone editing a file, and it writes against interfaces that do not exist yet.
**Status:** decided

## D-36 - A test that passes before the implementation exists
**Decision:** When a test passes before its implementation exists, `implement` first checks whether the behaviour already exists in the code. When it does, the test stays as regression coverage, its task is marked already satisfied, and the report lists it; `implement` also proves the test can fail (break the behaviour locally or invert the expectation once, then restore). When the behaviour does not exist, the test is vacuous: fix it until it fails for the reason the scenario describes.
**Why:** The current rule ("it tests nothing: fix the test") is wrong in an evolution, where the behaviour often exists already, and it pushes the agent to distort a valid test. Whether the behaviour exists is a fact the agent can verify, so a report is enough; the proof of failure keeps "already satisfied" from hiding a vacuous test.
**Rejected:** Ending the turn for the user to confirm every already-satisfied test: it is a fact, not a decision.
**Status:** decided

## D-37 - Concrete cases live in the spec
**Decision:** An `[auto]` scenario may carry examples in the spec: inputs and expected result, boundaries included. The test task cites them, and the consistency pass flags an example with no test. A boundary the ledger does not settle is a spec gap, asked as a question. Examples stay optional for a scenario with a single obvious case.
**Why:** Whether a rule applies at exactly the boundary value is a product decision, so it belongs where the user decides. It also gives each test an expected value that comes from the spec, not from the code, and reviewable cases are the only defence against a scenario misread the same way in the test and in the code.
**Rejected:** Cases derived by the agent in `tasks.md`, or chosen in `implement` and listed afterwards.
**Status:** decided

## D-38 - Test level
**Decision:** `tasks` picks the lowest level that can observe the scenario's "then" and writes it on the test task. The levels and their order are the project's own, recorded by `setup` in `rules.md`. A test placed above the lowest level states why, in the task line.
**Why:** Today the level is inferred from the closest analogue. The level decides both what a test proves and what it costs per run (about 11 s per end-to-end test in one project), so it must be visible before code exists. Levels differ by project: a Unity project has Core, Editor and Play, not unit, integration and end-to-end, and there a slow test is sometimes the only honest one ("only the real blade shows a miss").
**Rejected:** Deciding the level per scenario in `plan`; a cap on slow tests per story.
**Status:** decided

## D-39 - What a test may assert
**Decision:** Five rules for every test `implement` writes. It asserts the observable result of the scenario's "then", not internal calls. Its expected values come from the spec or its examples, never from running the code and copying the output. It never mocks the behaviour under test; it mocks only the external boundaries `rules.md` lists. A snapshot is never the only assertion of an `[auto]` scenario. It is deterministic: it waits for a condition, never for a fixed time, and time and randomness are injected or seeded.
**Why:** Each rule blocks a known way to write a test that passes while proving nothing. The fifth comes from real use: a play-mode test that waited a fixed 0.6 s missed a short state on a slow frame and had to be rewritten.
**Status:** decided

## D-40 - Every scenario is `[auto]` or `[manual: <reason>]`
**Decision:** `[auto]` stays, and every other scenario carries `[manual: <reason>]`. The consistency pass flags a scenario with neither. The reason is free text, and "a person must judge it" is a valid one. The level of an automated scenario is decided by D-38, with no special rule for UI flows.
**Why:** Whether a scenario gets a test at all was one unexplained judgment call in `spec`, and an untagged scenario escapes every other test rule. A stated reason makes the call reviewable without breaking the fixed token (A-21) or reinterpreting existing specs. A closed list of reasons was dropped because judgment scenarios are common in a game project (12 of 63 in one feature).
**Rejected:** Flipping the default and dropping `[auto]`: it would silently reinterpret every existing spec.
**Status:** decided

## D-41 - Skipped tests
**Decision:** The baseline records skipped tests with their reason, next to passed and failed, and a rise in skipped tests after the change counts as a failure outside the baseline. A test written for the change must actually execute: skipped is never green; when it needs a flag, a user, or data to run, `implement` sets that up or ends the turn with what is missing. A new test creates the data it needs and never skips itself because data is absent. `setup` records, for each test command, what it needs to run everything (flags, users, environment) and reports tests that can never run on this machine.
**Why:** In one production project 523 of 3249 tests (16%) were skipped behind 11 environment flags while the run reported OK, and some end-to-end tests skipped themselves when the test database lacked their data. The skill counted only passed and failed, so a new test that never ran could satisfy both the red and the green step.
**Status:** decided

## D-42 - Who verifies a manual scenario
**Decision:** Manual scenarios are of two kinds. A scenario with a result the agent can check itself is verified by the agent. A scenario that asks for a judgment or a perception becomes a task marked for the user: the agent first drives the feature as far as it can, then ends the turn with what it observed, labelled as its own view, any fact that affects the judgment (numbers, a contradiction with the spec), and what to try. The recorded outcome is the user's answer, never the agent's.
**Why:** Today the agent verifies every scenario without `[auto]` "as an end user would", so it would have to invent judgments such as "the warning can be seen". In real use on a game project the agent's own observation and a computed fact (a third heavy hit kills, so the stance break gets no window) made the user's judgment better, so a bare handoff would lose value; the verdict still belongs to the user.
**Rejected:** The agent verifying everything; sending every manual scenario to the user.
**Status:** decided

## D-43 - The freeze is checked through the git index
**Decision:** When a test is confirmed red, `implement` stages its file (`git add`, never a commit). From then on `git diff` on test files shows exactly the edits made after the freeze; a new test is staged when it goes red. Before a story closes, every such edit is either logged as mechanical or has already ended the turn.
**Why:** Test files grow across stories (in one project a single file gained tests in four tasks), so a hash per file would trip on every legitimate addition. The index is exact per line, survives a resumed session, and works in any language. The cost is that `implement` touches the user's index; the staged tests go into the commit the user makes at the next checkpoint anyway.
**Rejected:** A hash per file re-recorded after each story; the rule alone with no check.
**Status:** decided

## D-44 - Changing how an expectation is observed ends the turn
**Decision:** An edit to a frozen test that keeps the expectation but changes how it is observed (for example a fixed wait plus an assertion replaced by a check on every frame) ends the turn like a behaviour change: the agent shows before and after, says why the expectation is the same, and the user decides.
**Why:** "Same expectation, observed differently" and "loosened until it passes" look identical from the inside, and telling them apart is the judgment D-35 took from the agent. Such edits should be rare once tests are deterministic (D-39).
**Rejected:** Allowing it with a log entry in the final report.
**Status:** decided

## D-45 - Existing tests the change makes wrong
**Decision:** `plan` lists the existing tests whose expectations the change invalidates, each with the requirement that invalidates it, and `tasks` turns them into tasks. The user approves them by reviewing the plan, and `implement` may change exactly those. Any other existing test that fails ends the turn.
**Why:** A spec that changes behaviour on purpose must change old tests, and under D-35 each would stop `implement`. Approving the expected changes once, before code, keeps an unexpected failing test what it is: a possible regression.
**Rejected:** Ending the turn in `implement` for every one.
**Status:** decided

## D-46 - One test task per story and test file
**Decision:** A test task covers every `[auto]` scenario of one story that lands in one test file, and lists each scenario it covers. Coverage is counted in scenarios, not tasks.
**Why:** The rule of one test task per scenario produced near-identical lines; in real use one task covered up to eight scenarios of a story in one file and worked. Supersedes the "one test task per `[auto]` scenario" wording that followed from D-14, not its test-first order.
**Status:** decided

## D-47 - Examples are lettered lines under the scenario
**Decision:** An example is written as a lettered line under its scenario, `a. <inputs> → <expected result>`, and cited as `US-1/2a`.
**Why:** Each example gets an ID the test task and the coverage matrix can cite, and the form stays readable for a scenario with one or two examples.
**Rejected:** A table per scenario (heavier to write, no natural ID per row); free form.
**Status:** decided

## D-48 - `implement` needs recorded commands
**Decision:** `implement` stops when `rules.md` has no Commands section and asks for `/specsmith setup` first.
**Why:** D-34, D-38 and D-41 depend on `rules.md` naming the commands, their speed, the levels, and what they need to run, and the data guards of D-30 live there too. One real project ran `implement` with no `rules.md` at all, and the skill only suggested `setup`.
**Rejected:** `implement` finding and recording the commands itself; keeping the suggestion only.
**Status:** decided

## D-49 - `[user]` and `[manual: <reason>]` are fixed tokens
**Decision:** A task that waits for the user carries the fixed token `[user]` on its task line. `[user]` and `[manual: <reason>]` join the fixed tokens and stay in English in every artifact language; the reason text itself is in the artifact language.
**Why:** `implement` must find these tasks reliably to end the turn at them, the same reason A-21 gave for the other tokens. One project had invented its own bold word for it.
**Rejected:** A translated word chosen per project.
**Status:** decided

## D-50 - How the test rules meet existing work
**Decision:** The rules apply to whatever phase runs next, with two limits. A scenario in an existing spec with neither `[auto]` nor `[manual: <reason>]` is flagged by the consistency pass at LOW severity, never blocks `implement`, and is treated as manual. Existing tests are not rewritten to meet D-39; the assertion rules bind only tests the change writes or edits.
**Why:** The installed skill is replaced as a whole, so limiting the rules to new features cannot be honoured. Making untagged scenarios CRITICAL would block features already in progress on paperwork.
**Rejected:** Untagged scenarios as CRITICAL; applying the rules only to features started after the change.
**Status:** decided

## D-51 - A `rules.md` that lacks the new test facts
**Decision:** When `rules.md` has commands but lacks their speed (fast or slow), the test levels and their order, or what each command needs to run everything, `implement` stops and asks for `/specsmith setup`. `setup`, run on an existing `rules.md`, asks only for what is missing and keeps the rest.
**Why:** Same reason as D-48, at the cost of one short `setup` run per project. Continuing with defaults would quietly bring back the full run after every story.
**Rejected:** Defaults (every command slow, level from the analogue); `implement` asking for the facts and writing them itself.
**Status:** decided

## D-52 - Names of the test concepts
**Decision:** The references use these terms, each defined in the reference file that introduces it: **test level** (where a test runs, in the project's own order), **fast checks** and **slow suites** (the two speed tiers `setup` records), **regression scope** (the existing slow tests a plan names for a modified file), **frozen test** (a test that has failed for the right reason), **example** (a lettered concrete case under a scenario). This repository gets no `GLOSSARY.md`.
**Why:** The references are this repository's vocabulary; a glossary file would be a second place to keep in sync.
**Status:** decided

## D-53 - When a recorded run may be reused
**Decision:** A recorded run of a command stands in for running it again in two cases: the files are exactly as they were when it ran, or every file changed since is one specsmith itself writes as documentation (the spec root, `rules.md`, the glossary, the ADR folder, and the doc targets named in `rules.md`). Any other changed file means the command runs again, a whitespace change in a test file included.
**Why:** A baseline is a fact about a state of the code, not about a feature. Between two features the usual path (`doc`, then `grill` to `tasks`) writes only those documentation files, so the rule removes the baseline run of nearly every feature after the first without any judgment. One real project ran all 354 tests in `setup` and again, about 12 minutes, in the baseline that followed.
**Rejected:** Reuse only on the exact same files (loses the usual path); the agent judging that a change is too small to matter (an agent that wants to start tends to find it small).
**Status:** decided

## D-54 - What identifies the state that was tested
**Decision:** The state is a hash of the files as they are on disk, committed or not, covering everything git does not ignore. It is computed with a temporary copy of the git index (`git add -A`, then `git write-tree`), which leaves the real index and the frozen tests untouched, and two states are compared with `git diff --name-only`. Known limit: files git ignores, such as `.env`, are not in the hash.
**Why:** The close runs before the last commit, so a commit hash could never identify what it tested, and that is the run the next feature most wants. Checked in this repository: the hash changes with a new untracked file and with an edit, and returns to the same value when both are undone.
**Rejected:** The commit hash with a clean working tree.
**Status:** decided

## D-55 - Where the record lives
**Decision:** In a file inside the repository's shared `.git` folder (`git rev-parse --git-common-dir`), never committed and shared by all worktrees of the clone. The baseline section of `tasks.md` still gets the totals, with a line saying which were reused, from which run and when.
**Why:** Results depend on the machine: one real project skips 523 tests behind environment flags, so a record from one machine must not reach another. Inside `.git` it needs no `.gitignore` entry and cannot be committed by mistake.
**Rejected:** A committed file under `docs/specsmith/`; an ignored file in the working tree.
**Status:** decided

## D-56 - What gets recorded, and by whom
**Decision:** One entry per command, the latest only, written whenever any phase runs a whole command of `rules.md` through the guards: the baseline, the close, a whole suite run during a story, and `setup` when it runs commands. A filtered run (one test, one file) writes nothing. An entry holds the command text, the state hash, the date, the totals of passed, failed and skipped, each failure, and each group of skips with its reason. The baseline runs only the commands with no valid entry. An entry is dropped when the command's text in `rules.md` changes.
**Why:** Runs come in pieces: in the project observed, `setup` ran four commands separately with a fix in between, and per-command entries keep the pieces that are still valid.
**Rejected:** One record for a full run of everything, written only by the baseline and the close.
**Status:** decided

## D-57 - The close reuses too
**Decision:** The close uses an entry under the same rule as D-53, and its report says which totals were reused.
**Why:** The same state gives the same result; a second run only informs about flakiness, which already has its own rule.
**Rejected:** The close always running everything.
**Status:** decided

## D-58 - Edges of the test record
**Decision:** (1) With no git repository, no entry, an unreadable entry, or a state git can no longer compare, the command runs; reuse never guesses. (2) "Fresh baseline" in the command's notes makes every command run. (3) The backup of irreplaceable data runs before the first command `implement` runs, whether or not the baseline ran anything. (4) Failures in a reused entry enter the baseline as failures the change did not cause, as a fresh run would record them. (5) The concept is named **test record** and defined in `implement.md`.
**Why:** A wrong reuse costs time blaming the change for an old failure, so every unclear case falls back to running. The backup protects the store from the story runs too, not only from the baseline.
**Status:** decided

## D-59 - How the test record meets existing work
**Decision:** The test record needs no new fact in `rules.md`, so no project runs `setup` again; the first `implement` after the update finds no entry and runs everything. `setup` stays free to run the commands or only ask about them. Runs inside a story (the fast checks and the `Regression:` line) never take results from the record.
**Why:** A run inside a story follows a code change by definition. Forcing `setup` to run every command would make it slow on projects where the user already knows the timings.
**Rejected:** `setup` always running every command to seed the record.
**Status:** decided
