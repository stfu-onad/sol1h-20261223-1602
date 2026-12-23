# Solana 1H Momentum Rotation

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/stfu-onad/sol1h-20261223-1602/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/stfu-onad/sol1h-20261223-1602/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)

Deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`, ranked by net PnL, must beat buy-and-hold).

## Strategy

Breadth-gated volatility-normalised momentum rotation (rebalance 12 bar, top-4 skor > -0.5, target 25%):
rank FARTCOIN/JITOSOL/POPCAT/RAY/SOL/WETH/WIF by 3/6/12/24-bar momentum
scaled by 24-bar realised volatility; size by market breadth (share of
symbols up over 12 bars: full / 70% / 45% target weight); hard stop -6%
and trailing stop -7% checked every bar. Cash is a position in weak
breadth. No clock, no randomness, no network.

Local dev evidence: grade-local resmi (driver process, dev 136 bar x 7 simbol): net PnL +16.441374 USDC vs buy-and-hold baseline -869.338396 USDC (margin +885.78), 23 trades/6 simbol, max drawdown 0.0322, guardrails met, 0 rejected.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

## License

MIT
