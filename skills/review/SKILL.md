---
name: review
description: Review a code change for whether it does what was asked, follows the repo's standards, and is safe to ship. Use for /review, "review this", "what could this break", or before merging.
---

# Review

Three questions, asked separately. Run each as its own subagent with a fresh context when you can, so one does not colour the others.

Pin the change first: the diff against the branch point, plus new files. Confirm the diff is not empty.

## 1. Does it do what was asked?

Find the spec: the issue, the ticket, the slice, or the request in the conversation. Report:

- What was asked for and is missing or half done.
- What was built and was not asked for.
- What looks done and looks wrong.

Quote the line of the spec for each finding. With no spec, say so and skip this question.

## 2. Does it fit the repo?

Read every file that documents how code is written here. Report each place the change breaks a written rule, and cite the rule. Skip anything the linter or type checker already enforces.

Then look for these, as judgment calls and not hard failures:

- A name that does not say what the thing is or does.
- The same logic in two places.
- An abstraction, option, or hook nothing uses yet.
- One logical change spread across many files.
- A function that mostly passes its work to another.
- A comment that explains a workaround. Fix the cause and delete the comment.

## 3. What could it break?

Listing callers is not the job. A search does that. The job is the breakage a search will not show.

- Look where search stops: the JSON an API returns, a database column, a config key, a feature flag, another service reading the same data, code that runs at shutdown or on retry.
- Find the one fact the change is safe because of. Most risky-looking changes rest on one.
- Prove that fact by running real code: a small script or test that fails loudly if you are wrong. A convincing paragraph is not proof.

## Report

- **Verdict.** Ship, fix first, or rethink. One line.
- **Must fix.** Each with the file and line, why, and the fix.
- **Consider.** Judgment calls, kept short.
- **Safe because.** The one fact, and whether it is proven or unproven.
- **Checked and fine.** What you looked at and cleared.

For a change that sends messages, moves money, or touches customer data, an unproven safety fact means the verdict is fix first.
