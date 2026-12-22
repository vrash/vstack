---
name: trading-bot-guardrails
description: Engineering rules for building a bot that places trades or moves money through a broker or exchange API. Use when writing, reviewing, or changing trading-bot code.
---

# Trading bot guardrails

These are engineering rules for the code. They are not advice on what to trade, when, or how much. Strategy and sizing are the human's decisions.

## Shape

Split the bot into three parts and keep them apart.

- **Watcher.** Plain code, always on. It holds the data feed, computes indicators locally, and decides when a setup is worth a look. It calls no model.
- **Judge.** Optional and rare. A model call that fires only when the watcher flags a candidate. It receives a small snapshot and returns a structured answer. Use the cheapest model that does the job.
- **Executor.** Plain code. It places, amends, and cancels orders. It enforces every limit below and will refuse an instruction from the judge that breaks one.

A model never holds the feed open and never places an order directly.

## Limits live in code

Each of these is a constant or config value checked by the executor on every order. None of them is a sentence in a prompt.

- Maximum position size and maximum leverage.
- Maximum loss per trade.
- Daily loss limit that stops all new orders until the next day.
- Maximum number of trades per day.
- Allowed instruments, as a list.

## The exchange holds the stops

Place stop-loss and take-profit as orders on the exchange at entry. The position must stay protected when the bot crashes, loses its connection, or the server restarts.

## Keys

- Use a restricted API key or agent wallet that can trade but cannot withdraw.
- Keep the key in an environment variable or secret store. Never in the code, the repo, a prompt, or a log.
- Where the venue offers it, isolate the margin for each position.

## Safe by default

- The bot starts in dry-run mode, which logs the orders it would place and sends none. Live mode needs an explicit flag.
- Run against the venue's test or demo environment before the real one.
- Make every operation safe to repeat. After a restart, the bot reads open orders and positions from the exchange and does not place a duplicate.
- Log every decision with its inputs: time, snapshot, rule that fired, order sent, response received.

## Going live

The human switches on live mode, not the agent. Before they do, show them: the dry-run log for a full session, each limit and its value, and proof that a stop was placed on the exchange in the test environment.
