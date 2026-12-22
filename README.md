# vstack

Agent skills for the founder who builds the product and runs the company.

One day you are shaping a data model and chasing a bug. The same afternoon you are nudging a prospect, scoring a tender, and setting up an agent to watch a campaign. vstack gives your agents one way of working across all of it: short plain replies, real checks, and nothing leaves the building without a yes.

![vstack skills board: Mode, then Think, Build, Run and Close](assets/vstack-board.svg)

vstack is a folder of plain Agent Skills. Each skill is one markdown file at `skills/<name>/SKILL.md`. They work in Claude, Claude Code, Codex, Cursor, and any other agent that reads the Agent Skills format.

## Install

```bash
npx skills add vrash/vstack
```

Pick the skills you want, then pick your agents. Or copy any `skills/<name>` folder into your agent's skills folder by hand.

Start a session with `/vrash-mode`. It sets the working style and routes to the other skills. Not sure which skill fits? Run `/vstack-help`.

## Skills

**Mode**

| Skill | What it does |
| --- | --- |
| `vrash-mode` | The working style. Plain short replies, act on reversible work, pause before anything is sent, spent, published, or deleted. |
| `vstack-help` | Picks the right skill for a situation. |

**Think**

| Skill | What it does |
| --- | --- |
| `grill` | Interviews you in rounds until a plan has no silent assumptions. Every question comes with a recommended answer. |
| `sharpen` | Rewrites a task to ask for deeper work, not more work. |
| `go-no-go` | Scores a lead, tender, deal, or tool against your criteria. Knockouts first, then a 0 to 100 fit with evidence. |
| `eli5` | Explains the last answer again in plain words with one worked example. |

**Build**

| Skill | What it does |
| --- | --- |
| `shape-first` | Data shapes, module boundaries, and signatures before any code. Two options sketched, one picked. |
| `slice` | Breaks a plan into thin end-to-end slices, each working and checkable on its own. |
| `prototype` | Throwaway code that answers one question, so a choice is made from evidence. |
| `debug` | Builds a command that shows the bug first, then finds and fixes the cause. |
| `review` | Three separate questions: does it do what was asked, does it fit the repo, what could it break. |
| `verifier` | Generates a project skill that lets an agent run your app like a user and capture proof. |

**Run**

| Skill | What it does |
| --- | --- |
| `draft` | Writes messages in your name. Checks every fact against a source, shows the text and recipients, sends only on a yes. |
| `standing-agent` | Designs a scheduled agent that survives having no memory between runs. |
| `trading-bot-guardrails` | Engineering rules for bots that trade. Limits in code, stops on the exchange, dry run by default. |
| `unslop` | Removes the signs of machine writing. |

**Close**

| Skill | What it does |
| --- | --- |
| `prove-it` | Checks finished work against the real thing before calling it done. |
| `catch-up` | Tells you what changed while you were away and what is waiting on you. |
| `handoff` | Writes a note so a fresh session can continue the work. |
| `learn-from-it` | Turns a repeated correction into a change that stops it happening again. |

## How a week looks

- **New feature.** `grill` the idea, `shape-first`, `slice`, build each slice, `review`, `prove-it`.
- **New repo.** `verifier` first, so every later change can be proven.
- **Bug.** `debug`, `review`, then `learn-from-it` so it cannot come back.
- **Outreach.** `go-no-go` on the list, `draft` each message, `standing-agent` to watch replies.
- **Back from a day of meetings.** `catch-up`.

## Where it comes from

vstack combines three sources.

**My own work.** Patterns that kept recurring across months of sessions: outreach and follow-ups, scheduled monitors, opportunity scoring, trading bots, and a habit of asking for the plain-language version. `draft`, `standing-agent`, `go-no-go`, `trading-bot-guardrails`, and `eli5` come from there.

**[pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan.** The mode-skill idea, principles that each name when they apply, verifying against the real result, building the tool that does the work, and encoding lessons in structure. `vrash-mode`, `prove-it`, `verifier`, `shape-first`, `sharpen`, `catch-up`, `unslop`, `learn-from-it`, and the what-could-it-break part of `review` draw on it.

**[skills](https://github.com/mattpocock/skills) by Matt Pocock.** Small skills that compose, interviews run in rounds with a recommended answer for each question, steps that end on a clear completion test, thin end-to-end slices, and building a feedback loop before touching a bug. `grill`, `slice`, `debug`, `prototype`, `handoff`, `vstack-help`, and the spec and standards parts of `review` draw on it.

All text here is written fresh. Both upstream projects are MIT licensed. Thank you to both authors.

## Differences from the upstream projects

- pstack and Matt Pocock's skills are built for engineers working in a codebase all day. vstack is for someone who is in the codebase in the morning and in the inbox by lunch. The same rules cover both.
- The pause list is wider. Anything a customer, prospect, or partner will see needs approval.
- It is small on purpose. Twenty skills, most under fifty lines. No language-specific rules. A skill that is not used gets deleted.

## Keeping it alive

Run `/learn-from-it` at the end of a session where you corrected the agent. It proposes an edit to the skill that should have prevented the mistake. That is how this repo is meant to grow.

## License

MIT
