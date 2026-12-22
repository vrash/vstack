---
name: vstack-help
description: Pick the right vstack skill for a situation. Use for /vstack-help.
disable-model-invocation: true
---

# vstack help

Match what the human describes to one skill. Name it, say in one line why it fits, and offer to run it. If two fit, say which goes first.

| Situation | Skill |
| --- | --- |
| Starting any session and wanting the agent to work this way | vrash-mode |
| "I have an idea but it is not thought through" | grill |
| "The task is clear but the result will be shallow" | sharpen |
| "Design this", a change across several modules | shape-first |
| "Break this down", a build bigger than one session | slice |
| "Which option is better?" where trying it would tell | prototype |
| "It is broken", "it is flaky", "it is slow" | debug |
| "Review this", "what could this break?" | review |
| "The agent says fixed and it is not" | verifier |
| "Reply to", "nudge", "chase", "follow up with" | draft |
| "Check this every morning", "monitor", "send me a daily" | standing-agent |
| Code that places trades or moves money | trading-bot-guardrails |
| "Is this worth it?", a lead, tender, deal, or tool | go-no-go |
| "I did not follow that" | eli5 |
| "This reads like a robot wrote it" | unslop |
| "What did I miss?" | catch-up |
| "Is it really done?" | prove-it |
| The session is ending or getting long | handoff |
| "You keep doing that" | learn-from-it |

## Common sequences

- New product or feature: grill, then shape-first, then slice, then build each slice, then review, then prove-it.
- New repo: verifier first, so every later change can be proven.
- Bug: debug, then review, then learn-from-it.
- New project that is not code: grill, then sharpen, then the work, then prove-it.
- Outreach: go-no-go on the list, then draft for each one, then standing-agent to watch replies.
- Automation: grill, then standing-agent, then prove-it with one live run.
- End of a long session: learn-from-it, then handoff.
