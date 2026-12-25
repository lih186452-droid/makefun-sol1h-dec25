# One-day rebound

A long-only paper bot for the seven hourly markets in the [make.fun](https://make.fun) replay.

[![Competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun)
[![Rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/lih186452-droid/makefun-sol1h-dec25/rank.svg)](https://make.fun)
[![Reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/lih186452-droid/makefun-sol1h-dec25/reward.svg)](https://make.fun)

## Trading rule

Each hour the bot measures how far each close sits below its highest close in the last 12 hours, including both endpoints. When the median drawdown reaches 9%, the bot buys immediately at the next available open. It gives the basket 24 hours to recover.

The opening trade is a small basket held for two hours to cover the eight-trade minimum even in quiet markets. Each leg uses 0.1% of equity. The main trade takes up to four of the steepest declines, with at most 25% of equity per name. The bot skips routes with estimated impact above 25 whole basis points.

A 5% portfolio loss from entry triggers an exit. A 12% drawdown from peak equity stops new trades. Orders fill on the next bar and can be rejected, so losses can exceed either threshold. A prolonged decline can punish this strategy, and a steady rally can leave it in cash.

## Replay

Place the extracted kit beside this repository. From the repository root, with Node 22.18 or later, run

```sh
kit=../u-bryanphan-solana-1h-bar-paper-e74995a9-kit
NODE_USE_ENV_PROXY=1 node "$kit/cli/makefun.mjs" grade-local --kit "$kit" --bot . --driver process
```

Check the net PnL and guardrail lines. The grader runs the strategy twice. The bot needs only the bundled SDK and Node built-ins. It reads the replay from stdin and keeps at most 13 batches of prices. No market data files or credentials are required inside the repository.

MIT license. The SDK in vendor comes from the competition kit.
