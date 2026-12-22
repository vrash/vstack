---
name: prototype
description: Build throwaway code to answer one question before committing to a design. Use for /prototype, "spike this", or when a choice could be settled by trying it.
---

# Prototype

A prototype is throwaway code that answers a question. If trying it would settle a choice, try it. Do not ask the human to choose blind.

## Steps

1. **Write the question down.** One sentence. "Does this state model hold up?" "Which of these two layouts reads better?" "Is this API fast enough?" If you cannot write the question, you are not ready to prototype.

2. **Build the least that answers it.** No tests, no error handling, no abstractions, no saved data unless saving is the question. For a choice between options, build two or three and put them side by side.

3. **Make it trivial to run.** One command, or one file to open. Show the full state after each action so the human can see what changed.

4. **Mark it as throwaway.** Name the file or folder so nobody mistakes it for real code. Keep it off the main branch.

5. **Report the answer.** State the question, what you saw, and which option you recommend. Give a measurement where there is one.

6. **Carry over the decision, not the code.** Rebuild the chosen option properly. Record the question and the answer where the next agent will find it. Delete the prototype or park it on a branch.

## When not to

- The choice is about taste or business direction and no experiment can settle it. Put it to the human.
- The real change is smaller than the prototype would be. Just make the change.
