---
name: slice
description: Break a plan or spec into small end-to-end slices, each one working and checkable on its own. Use for /slice, "break this down", or before starting a build that will take more than one session.
disable-model-invocation: true
---

# Slice

Turn a plan into a list of slices an agent can build one at a time.

## What a slice is

- It cuts through every layer the feature needs: data, logic, interface. A slice is thin and complete, not one layer of a wide thing.
- When it is done, something works that did not work before. A person can see it or a script can check it.
- It fits in one agent session with room to spare.
- It names the slices that must be finished before it can start.

The first slice is the thinnest possible path from input to output, even if it is ugly. It proves the pieces connect. Later slices widen it.

## Steps

1. **Read the plan and the code.** Work from what is in the conversation and the repo. If the plan is still fuzzy, run **grill** first.

2. **Clear the ground.** If a small tidy-up would make the build easier, make it slice zero. Make the change easy, then make the easy change.

3. **Draft the slices.** For each one write:
   - A short title.
   - What works when it is done, from the user's side.
   - How to check it. One command or one action and what should be seen.
   - Blocked by: which slices come first, or none.

4. **Handle the wide change.** A rename or type change that touches the whole codebase cannot be a thin slice. Sequence it in three: add the new form beside the old, move callers over in batches, then delete the old form.

5. **Show the list.** Ask the human whether the size is right and the order is right. Adjust until they say yes.

6. **Publish.** Put the slices where the work is tracked: the issue tracker if there is one, or one markdown file per slice in the repo. Number them in the order they can be built.

## Building from slices

Work any slice whose blockers are done. Finish it, run its check, commit, then take the next. Start a fresh session for each slice when the work is large.
