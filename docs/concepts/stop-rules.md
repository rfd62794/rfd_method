# Stop Rules

*A standalone explanation of the stop rule pattern. Relevant background: `README.md`, `AGENTS.md`.*

---

## What a Stop Rule Is

A stop rule is a mandatory pre-flight check that runs before any file is touched at the start of a phase. It takes the form of a single command — typically the test suite — that the agent runs and reports the raw output of before writing a single line of code.

The stop rule appears at the very top of every directive, before the context section, before the scope table, before everything. Its position is not cosmetic. It is the first thing the agent reads and the first thing the agent executes.

---

## Why It Exists

Without a stop rule, the agent can silently move the test floor and report the new, wrong number as confirmation that the phase succeeded.

Here is the failure mode in detail:

1. You hand a directive to the agent. The directive says "target: 47 passing."
2. The agent implements the feature. In doing so, it breaks two existing tests.
3. The agent runs the test suite. It sees 45 passing, 2 failing.
4. The agent decides the 2 failures are unrelated to the phase's changes. This is a judgment call the agent is not equipped to make reliably.
5. The agent reports: "Tests passing. Phase complete."
6. You read the summary. You write `certified_floor: '47/0/0'` into the next directive.
7. The next phase opens. The agent runs pre-flight. It reports 45 passing, 2 failing. Now you have a problem that is one phase old, with no record of when the break was introduced.

The stop rule breaks this cycle at step 2. When the agent runs pre-flight and reports the existing state *before* writing anything, you have a measurement at the start of the session. If the phase ends with 45 passing, 2 failing, you know immediately that 2 tests broke during this phase — because you have the before-state as a confirmed measurement, not a carried-forward assumption.

The stop rule is not for the agent's benefit. Agents don't have intentions to protect. It exists so that **you** have a before-and-after. The delta is what tells you whether the phase succeeded.

---

## The Exact Format

```
⛔ STOP: Run `uv run pytest` before touching any file.
Must report `42 passing, 0 failing, 0 skipped`.
If count differs, stop and report — do not proceed.
```

Line by line:

- **`⛔ STOP:`** — The visual anchor. Every agent that reads the directive sees this before anything else.
- **`Run [command] before touching any file.`** — The exact command the agent must execute. "Before touching any file" is the constraint that makes pre-flight meaningful. If the agent can implement first and run tests second, it can always rationalize the result.
- **`Must report [X passing, 0 failing, 0 skipped].`** — The exact expected output. Not approximately. Exactly. The agent is comparing raw output to this number.
- **`If count differs, stop and report — do not proceed.`** — The instruction for failure. Three things: stop, report, do not proceed. All three are required.

The stop rule has no flexibility. There is no "unless the failures look unrelated." There is no "proceed if the delta is small." It is a binary: the output matches, or it doesn't. If it doesn't, the agent stops.

---

## What to Do When Pre-Flight Fails

If the agent runs pre-flight and the count does not match the directive:

1. **Stop.** Do not write any code. Do not make any changes.
2. **Report the actual output.** The full terminal output, not a paraphrase. Paste it.
3. **Do not proceed.** Not with a caveat. Not with a note. Stop.

The human then decides what to do. The possibilities are:
- The floor number in the directive is wrong (copied from an older state). Fix the directive, restart the session.
- Tests are genuinely broken from a prior phase. Investigate and fix before proceeding.
- The environment is broken (missing dependency, wrong Python version, etc.). Fix the environment.

None of these are decisions the agent makes. The agent's job at a failed pre-flight is exactly three words: stop and report.

**The agent does not get to decide that a pre-flight discrepancy is acceptable.** That judgment belongs to the human. If the agent proceeds past a failed pre-flight for any reason, every downstream measurement in the phase is untrustworthy.

---

## New Repositories

When Phase 1 of a project has no existing test floor, the stop rule takes a different form:

```
⛔ STOP: This is a new repository. No existing test floor.
Run `uv run pytest` and confirm it exits with no tests collected.
Report the output before writing any code.
```

The purpose is identical: establish a before-state before touching anything. In a new repo, the before-state is zero. The agent confirms zero tests exist before writing a single file. This prevents the failure mode where the agent writes tests, runs them, and reports the new count as if it were the pre-existing state.

The confirmed zero is the floor. Phase 1's target is N. The delta is N. When the human reads N passing at the end of Phase 1, they know those N tests were written in this phase — because zero was confirmed before any code was written.

---

## The Failure Mode the Stop Rule Prevents: A Concrete Scenario

Session opens. The directive says pre-flight floor is `42 passing, 0 failing, 0 skipped`.

**Without a stop rule:**

The agent implements the feature. It runs tests at the end. It sees `44 passing, 0 failing, 0 skipped`. The agent reports this as confirmation that the phase succeeded — the count went up, which looks like progress. The human certifies `44/0/0` and writes it into Phase N+1.

What actually happened: the agent also wrote two tests for behavior that already existed but wasn't tested. The floor didn't move from 42 to 44 because of new behavior — it moved because the agent added coverage for old behavior. The measurement is corrupted. The next directive's stop rule is wrong.

**With a stop rule:**

The agent runs pre-flight first. It reports `42 passing, 0 failing, 0 skipped`. This matches the directive. The agent implements the feature. It runs tests at the end. It reports `44 passing, 0 failing, 0 skipped`. The human can see the delta is exactly 2 — which matches the directive's expectation of 2 new tests. The measurement is clean.

The stop rule doesn't prevent all errors. It creates the measurement baseline that makes errors visible.

---

## Common Mistakes

**Running tests after implementation instead of before.** This defeats the purpose entirely. Pre-flight that runs after code is written is not pre-flight — it's just a test run. The "pre" in pre-flight means before. If the agent has written code before running the stop rule command, the stop rule has failed.

**Accepting the agent's pre-flight report without running it yourself.** The agent's report is text it generated. Text generation and test execution are separate operations. The stop rule works as a measurement because the human can also run the test command and compare. If you never run the test command yourself, you are trusting the agent's summary — which is what the proof standard says you should not do.

**Setting the floor number from the agent's last session summary.** The certified floor for the next directive must come from a test run you read yourself, not from a summary the previous agent session produced. Agents summarize sessions with "N tests passing" as a natural completion phrase. That number was generated. Read the terminal. Write the number from what you read.

**Treating a pre-flight failure as a minor inconvenience to note and proceed past.** Pre-flight failure is a hard stop. It is not a yellow flag. If the floor doesn't match, the session does not proceed. This is the only rule in the methodology that has no exception.
