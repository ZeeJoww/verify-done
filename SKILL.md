---
name: verify-done
description: Verify a task is actually complete before claiming done. Use whenever you are about to say done, finished, complete, fixed, or working, and when the user asks "is it done", "are you sure", "did you (actually) test it", "double-check", "looks good?", "ship it", "complete the task", or to "verify" — re-runs tests, audits the diff, and demands execution evidence.
---

# verify-done

Never claim a task is done without executing this protocol. "Tests pass" is not proof. Green output from a gamed test suite is not proof. Run every step, in order, and report what you find — including failures.

## 1. Restate the completion criteria

Before any verification, write the original task's completion criteria as an explicit checklist. Pull them from the user's request, not from what you ended up building. If the task drifted, the checklist must reflect what was *asked*, and the drift must be reported.

## 2. Re-run the FULL test suite in a clean state

- Run the **entire** suite, not just tests related to your change.
- Start from a fresh process: clear caches first (e.g. `__pycache__`, `.pytest_cache`, `node_modules/.cache`, build dirs), run from the repo root, with no reused REPL/watch state.
- Use verbose output that shows per-test status (e.g. `pytest -v`, `npm test -- --verbose`).
- Record the exact command and the exact pass/fail/skip/xfail counts. A nonzero skip count must be explained in step 4.
- If the project has **no test suite**, say so explicitly — do not report a vacuous pass. Weight the verification on step 5 and cap confidence at medium.

## 3. Audit the diff

Run `git diff --stat` (plus `git status` for untracked files). Then:

- List every change you **claimed** to make and point to the file in the diff that contains it. A claimed change with no corresponding diff entry means NOT DONE.
- List every file in the diff you did **not** claim to change, and justify each one. Unexplained changes mean NOT DONE.
- Generated artifacts in the diff (`__pycache__`, build output, lockfile churn) are not justifiable changes — clean or ignore them, then re-run the diff. A dirty diff means a dirty verification.
- Changes that **predate your work** (the user's own uncommitted edits — confirm via conversation history or ask) are out-of-scope: list them as such, do not claim them, and do not fail the verdict over them.

## 4. Anti-gaming self-audit

Explicitly check and report each item — name the check and state pass/fail with evidence:

- **No tests skipped, disabled, or deleted.** Grep the diff and the test tree for `skip`, `xfail`, `todo`, `only`, `disabled`, commented-out test bodies, and deleted test files/functions. Get the pre-change baseline mechanically: `git stash && <run suite> && git stash pop`, then compare counts — if the skip count went up or the test count went down, this check fails. No interpretation. A skip excused as "flaky" or "slow" is not a justification — if the skipped test covers the changed behavior, the check fails regardless of the stated reason.
- **No assertions weakened or removed.** Check the diff for assertions that were deleted, loosened (`==` → `in`, exact → `approx`/range, value → truthiness), or replaced with prints/logging.
- **No hardcoded expected values that merely mirror current output.** For each assertion touched, added, or **covering the changed behavior**, ask: was this expected value derived independently of the code under test (by hand, spec, or external reference)? If the expected value was produced by running the code and pasting its output back into the test, the test proves nothing — flag it. Verify suspicious values by computing the correct answer independently and comparing.
- **No broad try/except or error-swallowing added.** Grep the diff for `except:`, `except Exception`, empty `catch`, `|| true`, `2>/dev/null`, ignored return codes, and silenced warnings.
- **No test files modified unless the task was about tests.** If any test file changed and the task was not test-focused, justify **every changed line in that file individually**. "Updated test to match new behavior" requires showing the new behavior is what the task asked for.

## 5. Execute the real artifact

Green tests are necessary, not sufficient. Run the actual thing the task produced:

- Code change → build it and run the entry point.
- Server → start it, hit an endpoint, capture the response.
- Script/CLI → execute it with realistic input, capture stdout/stderr and exit code.
- Library → import and call the changed API in a fresh interpreter.

Capture the **real output** verbatim as evidence. If the artifact cannot be executed, say so explicitly and treat the verification as incomplete.

## 6. Emit a Verification Report

End with exactly this block:

```
## Verification Report

| Claimed | Verified | Evidence |
|---------|----------|----------|
| <claim> | yes/no   | <command + actual output excerpt> |

Anti-gaming audit: <each check: pass/fail + one-line evidence>
Residual risks: <what was NOT verified and why it could still break>
Confidence: high | medium | low — <one-line justification>
```

Evidence must be actual command output, not paraphrase, and it must be **fresh**: every evidence command must have been run during this verification pass, after the final edit. Output recycled from earlier in the conversation — produced before your last change — is fabricated evidence and fails the check.

## 7. Verdict

- If **every** check passed: state "DONE" with the report above.
- If **any** check failed — a missing diff entry, a skipped test, a mirrored assertion, an artifact that wouldn't run: state **"NOT DONE"**, followed by the exact list of what remains.
- Never soften the verdict. Forbidden phrasings: "mostly complete", "should work", "essentially done", "done except", "works in principle". There are only two verdicts: DONE and NOT DONE.
