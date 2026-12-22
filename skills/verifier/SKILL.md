---
name: verifier
description: Generate a project-local skill that lets an agent start the app, use it the way a user does, and capture proof. Use for /verifier or when a repo has no scripted way to prove a feature works.
disable-model-invocation: true
---

# Verifier

An agent that cannot run the app cannot know its change works. Build that ability once per project, as a skill the next agent reads cold.

The output is a skill at `<skills>/verify-<app>/SKILL.md`, in whichever project skills folder this repo already uses.

## 1. Learn the repo

Answer these from the code. Ask the human only what you cannot find.

- **Surface.** What does a user touch? A web page, a CLI, an API, a bot, a scheduled job.
- **Run.** How does it start locally? Note the command, ports, environment variables, seed data, and sign-in.
- **Drive.** How can an agent use it? Existing end-to-end tests first. Then a browser script for web, a terminal session for a CLI, plain HTTP for a service.
- **Observe.** What can be captured as proof? Screenshots, responses, logs, exit codes, rows in a database.
- **Safe mode.** Does the app send, spend, or write to a live system? Find or build the mode that does not: a test account, a sandbox, a dry-run flag.

If the app does not start as checked out, fix that or report it before going further.

## 2. Write the skill

Give it frontmatter with a name and a description that names the app and when to use it. Then these sections, with real commands from this repo and no placeholders:

- **Launch.** The exact command, how to tell it is ready to use, and how to stop it.
- **Health check.** One read-only command that answers "is this instance worth using?"
- **Drive.** How to perform a user action, with real selectors, routes, or commands. Prefer a small helper script over prose.
- **Proof.** What to capture and where it goes. Capture the action and the resulting state. Check side effects: the row written, the message queued, the file saved.
- **Safe mode.** How to make sure nothing real is sent or charged. Check what the dry run skips by looking, not by trusting its name.
- **Cleanup.** Stop only what this run started. Keep the proof.

## 3. Map the features

Add one short file per main feature, three to five to start. Each says what the feature is, how a user gets to it, how to drive it, and what end state proves it works.

## 4. Prove the verifier

Follow the new skill from the top, once: launch, health check, drive one feature, capture proof, clean up. Fix what fails. A verifier that has never been run is a draft.

## 5. Hand over

Tell the human where the skill is and show the proof from step 4. From now on, **prove-it** uses this skill for every change in this repo.
