---
name: standing-agent
description: Design an agent that runs on a schedule and reports back, such as a daily monitor, scan, digest, or performance check. Use when asked to set up a recurring or scheduled task.
---

# Standing agent

A scheduled run starts fresh every time. It has no memory of this conversation, of earlier runs, or of files on the human's computer. Most scheduled agents that fail, fail on one of those three.

## Design checks

Settle each of these before you create the task.

1. **One job.** State in one sentence what the run produces and who reads it. If the sentence needs "and", split it into two tasks.

2. **State lives outside the run.** If the output compares to yesterday, tracks what was already seen, or counts toward a total, the run must read and write that state somewhere that lasts: a sheet, a database, a file in cloud storage. Name the place in the prompt.

3. **Inputs are reachable.** Every file the run needs sits in cloud storage or a connected app. A file on a laptop is reachable only when the laptop is on and connected, so move it.

4. **The prompt stands alone.** Write it for a reader with no context. Include the goal, the sources in order of preference, the fallback when a source is down, the exact output format, and where the output goes. Use ids, not names, for campaigns, channels, and people.

5. **The report does not ask for a reply it cannot hear.** A run sends its message and ends. If a decision is needed, the report says where to give it, such as "reply in the app".

6. **No clash.** List the human's existing scheduled tasks. Check for a task that already does this, or that reports to the same place at the same time. Merge or move one.

7. **Limits are in the prompt as hard lines.** What the run may never do: send to customers, spend, delete, submit. Anything in that list is prepared by the run and approved by the human.

8. **Time zone is explicit.** Set the schedule in the human's local zone by name.

## Report format

Design the report for a phone. First line is the headline: what changed or what needs a decision. Then at most five lines of detail. "Nothing to report" is a valid report and should be one line.

## Prove it

Trigger one run now. Read the output where the human will read it. Fix the prompt and run again until the output is right. Then tell the human the task name, when it runs, where it reports, and what it will never do on its own.
