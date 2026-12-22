---
name: catch-up
description: Tell the human what happened since their last message and what is waiting on them. Use for /catch-up.
disable-model-invocation: true
---

# Catch up

The human has been away. Assume they remember their last message and nothing after it.

Write two parts.

**What changed.** Say what is different now, in plain words, in the order that matters to them. Say "the email went out", not how you sent it. Leave out ids, file paths, commands, and tool names. Three to five lines.

**Waiting on you.** List every decision or action that needs the human. For each one, give:

- The question, worded so a short reply answers it.
- What they need to know to answer, in one or two lines. They should not have to scroll up.
- Your recommendation.

If nothing is waiting, say so in one line.

Put the most urgent item first. If something went wrong or was left unfinished, it goes at the top of the first part, not the bottom.
