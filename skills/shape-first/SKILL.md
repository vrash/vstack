---
name: shape-first
description: Sketch the data shapes, module boundaries, and function signatures before writing code. Use for /shape-first, "design this", or any change that crosses more than one file or module.
---

# Shape first

Code written before the shape is settled locks in the wrong shape. Settle the shape, show it, then fill it in.

## Steps

1. **Trace what the change touches.** List every module, table, API, job, and external service involved. Read the code. Do not guess from file names. Done when you can say where each piece of data is created, changed, and read.

2. **Name the data.** Write the core types or records first: the fields, which are required, and which values are allowed. If a state can be invalid, change the shape until the invalid state cannot be written down.

3. **Sketch two shapes.** Draw two different ways to split the work into modules, each with its public function signatures. No bodies. Two real options, not one option and a strawman.

4. **Pick one.** Prefer the shape where:
   - Each piece of state has one owner.
   - Each task has one way to do it.
   - A module's public face is small and hides a lot. A caller should need to know very little.
   - Checks on outside data sit at the edge: the API handler, the CLI, the config loader. Code inside trusts its types.

5. **Show it.** Present the chosen shape as types and signatures, with one line on why the other lost. Then start building. Do not wait unless the choice is about product direction.

## While building

- When a new requirement does not fit, redesign as if it had been there from the start. Do not bolt it on.
- When the same workaround appears twice, the shape is wrong. Go back to step 3.
- Delete what the new shape makes dead, in the same change.
