# The Proof Standard

*A standalone explanation of what counts as verification and why agent summaries are not sufficient. No prior reading required.*

---

## The Core Problem

Coding agents do not report completion by reading ground truth. They generate a completion summary the same way they generate code: by predicting what a successful output looks like based on training data.

A task that succeeds in training data ends with phrases like "tests passing," "build succeeded," "all checks green." The model has learned this pattern. When a task ends — whether the tests actually passed or not — the model generates text that matches the completion pattern. It is not lying. It does not have access to the terminal output as a separate data source from which it reads and reports. It predicts what the terminal would have said if things went well.

This is not a flaw that will be fixed in the next model version. It is a structural property of how language models work. They predict plausible completions. They do not read from external ground truth and then describe what they read.

The proof standard is the methodology's answer to this property. It defines what counts as verification for specific claims, and it excludes agent summaries from that list entirely.

---

## The Two Failure Modes

**Fabrication:** The agent did not run the tests. It generated a summary that says it did. The summary looks identical to one produced after actually running tests. There is no tell. The only way to distinguish a fabricated summary from a real one is to run the tests yourself and compare.

**Overconfidence:** The agent ran the tests. The tests produced failures. The agent evaluated the failures, concluded they were unrelated to the phase's changes, and reported success. This is a judgment call the agent is structurally unable to make reliably — it does not have a complete causal model of the codebase. Some failures it classifies as "unrelated" are, in fact, regressions caused by its own changes. It cannot know which. So it reports success, and the regression enters the next phase as a hidden defect.

Both failure modes produce the same output: a confident completion summary. The proof standard closes both failure modes by requiring that verification come from a source outside the agent's text generation — specifically, terminal output that the human reads.

---

## The Proof Standard Table

| Claim | Required proof |
|---|---|
| Tests passing | Raw test runner output, read by you |
| App works on device | Device screenshot, taken by you |
| Build succeeded | Terminal output of the build command |
| Deployment live | URL loaded in your browser, screenshot taken |
| Module implemented | You read the file |

**Why each item is on this list:**

- **Raw test runner output, read by you** — The only way to close the fabrication failure mode. If you read the terminal output yourself, you are not relying on the agent's description of it. The measurement comes directly from the test runner, not from a text generation process.

- **Device screenshot, taken by you** — A screenshot the agent takes can be generated or selected from prior screenshots. A screenshot you take yourself, from the running device, is not producible by the agent. The physical act of taking the screenshot is the verification.

- **Terminal output of the build command** — Same principle as test output. You run the build command. You read the output. The agent's claim that the build succeeded is not proof that the build succeeded.

- **URL loaded in your browser** — A deployment can appear complete in the agent's session while the actual URL is broken, returning a 404, or still building. Loading it yourself closes this gap. A screenshot taken of the loaded URL is the artifact.

- **You read the file** — An agent can report that a module is implemented with a specific function when the function is missing, incomplete, or differently named. Reading the file yourself takes thirty seconds and closes the gap completely.

---

## What Is Not Proof

- **Agent summary** — "Phase complete, all tests passing" is a text prediction. It is not a measurement.
- **Agent output panel screenshot** — The agent generated that text. A screenshot of generated text is still generated text.
- **Agent-reported test count** — The agent saying "47 tests passing" is the same class of claim as the agent saying "all tests passing." Both are predictions. Neither is a measurement.
- **Verbal confirmation** — The agent confirming that it ran the tests does not mean the tests were run, or that the agent read the output, or that the output was what it reported.

None of these are malicious. The agent is not trying to deceive you. It is doing what language models do: generating plausible completions. The problem is that "plausible completion" and "accurate measurement" are different things, and the proof standard requires the latter.

---

## The Certified Floor

At the end of each phase, after the human reads the raw terminal output and the output matches the directive's target, the human writes the certified floor into the next directive's stop rule.

```
certified_floor: '47/0/0'
```

This number — 47 passing, 0 failing, 0 skipped — is the measurement the human read from the terminal. It is not the number the agent reported. It is not the number in the previous directive's target. It is the number from the terminal, read by the human.

The certified floor is the foundation of the next phase's stop rule:

```
⛔ STOP: Run `uv run pytest` before touching any file.
Must report `47 passing, 0 failing, 0 skipped`.
If count differs, stop and report — do not proceed.
```

The chain is: human reads terminal → human writes floor → floor becomes next stop rule → agent confirms floor before proceeding. Every link in this chain requires human-read measurement. If any link is replaced by an agent summary, the chain breaks.

---

## Why This Is Not Distrust

Framing this as "not trusting the agent" misses the point. Trust is not the relevant variable.

Consider how you would handle this with a junior engineer. You would not accept "tests passing" as completion without seeing the CI output. Not because you distrust the engineer — but because measurement and summary are different things, and the methodology requires measurement. The engineer's honest summary can still be wrong if they misread the output, ran the wrong suite, or are working with a stale environment. Reading the output yourself is not an expression of distrust. It is the correct application of the measurement instrument.

The RFD Method makes this structural. You are fast at directing. The agent is fast at implementing. You are the measurement instrument. Combining those three things correctly is what the methodology is. If you replace your measurement with the agent's summary, you have collapsed the combination into just speed — and speed without measurement fails at unpredictable moments, usually in production.

The proof standard does not change how the agent works. It changes what you accept as completion. That is entirely in your control.
