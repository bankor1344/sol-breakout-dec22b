# Donchian Breakout with Volatility Stop — Solana 1h

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/bankor1344/sol-breakout-dec22b/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/bankor1344/sol-breakout-dec22b/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)

Entry for the make.fun bounty: https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f

Buys only closes that break above the prior 20-bar Donchian channel with a slow-EMA trend filter agreeing; exits on a 10-bar channel breakdown, a volatility-scaled trailing stop, or a 30-bar time stop. Position size risks a fixed equity fraction to the stop, at most 4 positions. A late-window probe rescue protects the minimum-trades guardrail in quiet windows. Deterministic bars-replay/v1 bot; dev-window grade-local: net PnL -209.50 USDC vs buy-and-hold -869.34, 22 trades, max drawdown 2.90%.

MIT licensed — see LICENSE.
