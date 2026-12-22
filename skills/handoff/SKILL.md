---
name: handoff
description: Write a handoff note so a fresh agent session can pick up this work. Use for /handoff.
argument-hint: "What is the next session for?"
disable-model-invocation: true
---

# Handoff

Write a note that lets an agent with no memory of this conversation continue the work.

Start the note with the date and time. Tell the reader that every statement was true at that time and that live state must be checked again before acting on it: sent messages, schedules, records, branches.

Include, in this order:

1. **Goal.** What the human is trying to get done, in one or two sentences.
2. **Decided.** Each decision the human made, with their reason where they gave one.
3. **Done.** What is finished and how it was checked.
4. **Open.** What is left, in the order to do it. Mark anything that needs the human's approval.
5. **Ruled out.** What was tried or considered and dropped, so the next agent does not repeat it.
6. **Pointers.** Links, document names, ids, and paths for everything the next agent should read. Point to material. Do not copy it in.
7. **Skills.** Which skills the next agent should load.

Leave out passwords, keys, and personal details of third parties.

If the human said what the next session is for, shape the note around that.

Save the note as a file and tell the human where it is.
