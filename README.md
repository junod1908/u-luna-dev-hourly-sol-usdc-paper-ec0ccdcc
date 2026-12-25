# 16h Momentum, 8h Rebal, Top4, Gate+0.5%, 55% Inv, 15% Start

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/junod1908/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/junod1908/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

A deterministic paper-trading bot for the make.fun `solana-bars-1h`
template (`bars-replay/v1`), built for a cold-start 72-bar final.

- Opening bar: a 15% equal-weight starter sleeve across all seven
  symbols bridges the first 16 bars and banks seven fills toward the
  8-trade guardrail.
- Every 8 bars from bar 16: rank by trailing 16-bar return, keep the
  top four clearing a +0.5% gate, sell the remainder first, then top
  leaders up toward 55%/4 of equity each on the following bar, never
  beyond the 25% single-name cap.
- No leader clearing the gate means holding cash and aiming to lose
  less than buy-and-hold. No stop-loss, no clock, no randomness, no
  network, no environment access.

Local evidence on the dev window (136 bars, 17 cold-start 72h windows,
approximate fills): median -$16, mean -$12, beat buy-and-hold 13/17,
minimum 22 trades, worst drawdown 2.1%. Paper money only.

Dev-window grade (kit grader, process driver): net PnL +$9.75,
35 trades, max drawdown 1.31%, valid, no rejected orders.
