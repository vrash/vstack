---
name: learn-from-it
description: Turn a correction or a piece of friction from this session into a change that stops it happening again. Use for /learn-from-it or after the human corrects the same thing twice.
disable-model-invocation: true
---

# Learn from it

A correction that lives only in this conversation is lost when the conversation ends. Move it somewhere that lasts.

## Steps

1. **Collect.** Read back through the session. List each time the human corrected you, each retry, and each workaround. Quote the correction in the human's words.

2. **Filter.** Keep an item only if it would apply again in a different task. "Make this one shorter" is feedback on one draft. "Stop adding deadlines to nudges" is a rule.

3. **Pick the strongest fix available.** Try them in this order and stop at the first that fits:
   - Remove the cause. Change the setup so the mistake cannot be made.
   - Enforce it in code or config: a check, a limit, a template, a required field.
   - Add a step with a clear pass or fail to the skill that covers this kind of work.
   - Add one line to **vrash-mode**. Use this last. Every line there is read on every task.

4. **Propose.** Show the human each fix as a specific edit to a specific file. Wait for a yes.

5. **Apply and prove.** Make the edit. Then show that it would have caught the original mistake.

## Rules

- One correction is a data point. Two is a pattern. Do not write a rule from a preference that was stated once and contradicted another time.
- Edit an existing skill before you create a new one.
- Keep the wording operational. State the trigger and the action.
- When a skill has grown long, cut a line for each line you add.
