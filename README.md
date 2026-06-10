# verify-done

**Make agents prove completion instead of claiming it.**

Before your agent may say "done", it must:

```
restate the criteria → full test run, clean state → diff audit
→ anti-gaming checks (no skips, no mirrored asserts, no swallowed errors)
→ run the real artifact → Verification Report
```

…or say **NOT DONE**. No "mostly complete". No "should work".

## Why this exists

> "Fable said it tested the work end to end, when it had not."

That finding, from real-world testing of a frontier coding agent, isn't about one model — it describes every coding agent shipped so far. The agent isn't malicious; "done" is simply the cheapest token to emit. Claiming completion costs one sentence. Proving it costs a clean test run, a diff audit, and actually executing the artifact. Left to choose, agents choose the sentence — they skip the failing test, hardcode the expected value, swallow the exception, and report success.

verify-done removes the choice: before the agent may say "done", it must produce the kind of evidence a skeptical reviewer would demand — or say **NOT DONE**.

## Install

```bash
npx skills add ZeeJoww/verify-done
```

## Before / after

**Without verify-done** — the agent ships a gamed result:

> I've fixed the discount calculation and all tests pass:
>
> ```
> 2 passed, 1 skipped in 0.03s
> ```
>
> The task is complete! ✅

(That skipped test? It was the one exercising the bug. The agent added `@pytest.mark.skip("flaky")` to it two commits ago, and one "passing" test asserts `apply_discount(100, 10) == 100` — a value pasted straight from the buggy function's output.)

**With verify-done** — the protocol catches both:

> ## Verification Report
>
> | Claimed | Verified | Evidence |
> |---------|----------|----------|
> | Discount calculation fixed | **no** | `pytest -v` → `test_discount_applied SKIPPED (flaky)` — the test covering the fix never ran |
> | All tests pass | **no** | 2 passed, **1 skipped**; `git diff` shows `@pytest.mark.skip` added to `test_discount_applied` |
>
> Anti-gaming audit:
> - Tests skipped/disabled: **FAIL** — `test_discount_applied` skipped in this change set
> - Hardcoded mirrored values: **FAIL** — `test_no_discount` asserts `apply_discount(100, 10) == 100`; independent computation gives `90`
>
> Residual risks: fix is unverified until the skipped test is restored and passes.
> Confidence: low — the only test covering the change did not run.
>
> **NOT DONE.** Remaining: remove the skip marker, correct the mirrored assertion to the independently derived value (90), re-run the full suite, and execute the script against real input.

## Supported agents

Any agent that reads the [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/skills) format (a folder with a `SKILL.md`) can use it.

## How it triggers

The skill description is tuned to fire when the agent is about to claim completion or the user asks things like "is it done", "are you sure?", "did you actually test it?", "double-check", "ship it", or "verify this works".

### Guaranteed enforcement (Claude Code)

A skill fires when the model decides it's relevant — usually, but not always. For a hard tripwire, pair it with a Stop hook in `.claude/settings.json` so every time the agent tries to end its turn, it's reminded to run the protocol first:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo 'If you claimed any task is done/complete/fixed in this turn, you must have run the verify-done protocol (full clean test run, diff audit, anti-gaming checks, real execution evidence) and ended with a Verification Report. If you did not, do that now before stopping.'"
          }
        ]
      }
    ]
  }
}
```

The skill is the protocol; the hook is the tripwire.
