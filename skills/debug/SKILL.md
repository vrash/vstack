---
name: debug
description: Find and fix the cause of a bug, failure, or slowdown. Use when something is broken, throwing, failing, flaky, or slow.
---

# Debug

Do not read code and form a theory first. Build a command that shows the bug, then let the command tell you when you are right.

## 1. Build the loop

Make one command that fails because of this bug and will pass when it is fixed. Try these in order:

1. A failing test at whatever level reaches the bug.
2. A script that calls the running app: an HTTP request, a CLI call with a fixed input.
3. A browser script that drives the page and checks the result.
4. A saved real request, payload, or log replayed through the code.
5. A small harness that runs only the broken path.
6. For a bug that appeared between two versions, a script that checks one version, so the history can be bisected.

Then tighten it. Make it faster, make it check the exact symptom the human reported, and make it give the same answer every run. For a flaky bug, loop the trigger until it fails most of the time.

This step is done when you have run the command and seen it fail on the reported symptom. If you cannot build a loop, stop and say what you tried and what access or sample you need. Hide any secret in what you show.

## 2. Find the cause

- Shrink the input and the code path until the smallest case still fails.
- Write down one hypothesis at a time and what result would disprove it. Test it with the loop.
- Trace the symptom back to the first place something went wrong. That place is the cause. Where it surfaced is not.
- If two fixes built on the same assumption fail, the assumption is wrong. Test the assumption directly.

## 3. Fix it there

Fix the first wrong thing. A guard that hides a state that should never exist is not a fix. A guard is right only when the state is legitimate.

## 4. Prove and keep

- Run the loop. It passes.
- Run the wider tests. Nothing else broke.
- Keep the loop as a regression test when it is cheap to keep.
- Report the cause in one sentence, the fix in one sentence, and the command that proves it.
- If this class of bug could recur, run **learn-from-it** to make it impossible.
