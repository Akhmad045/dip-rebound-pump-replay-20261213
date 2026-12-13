# Dip-Rebound Pump Replay

[![make.fun competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Akhmad045/dip-rebound-pump-replay-20261213/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Akhmad045/dip-rebound-pump-replay-20261213/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

Entry for the make.fun bounty [Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2 (Dec 13)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) (referral code `4g7knchf`).

A paper-trading bot for the house pump.fun replay: it starts with 10 SOL of
paper money, nothing is traded for real, and it is ranked on paper net PnL
after fees over a 6-hour window of chain data recorded after entries close.

## Strategy

Most fresh pump.fun launches are dumped to zero, and buying early strength
loses after the 1.25%-per-side curve fees. Backtesting the kit's published
dev window in 6-hour slices, the family that stayed above cash was the
**dip rebound**: a coin that already proved real demand (its real SOL
reserve once reached at least 10 SOL), then fell 35–85% from that peak
while still holding at least 5 SOL, and is being bought again — net inflow
over the last 60 slots, at least two distinct buyers, latest trade a buy,
creator has not sold.

- First buy at most 0.08 SOL, never above 0.99% of the coin's real reserve
  (the per-reply cap is 1%).
- Scale in with 0.20 SOL adds, up to 1.0 SOL invested per coin, while the
  position's liquidation value stays within 5% of cost and the coin still
  holds at least 5 SOL of real reserve: a rebound that is holding gets
  full size quickly, one that is already slipping stops receiving adds.
  Larger per-coin totals raised the slice mean but made the worst slice
  much worse, so 1.0 SOL is the compromise.
- Sell 40% at +20% liquidation value to bank part of the rebound; the rest
  rides with a trailing stop (armed at +25%, exits 15% under peak value),
  a 12% stop-loss, a 300-slot time stop, and an immediate exit if the
  creator sells. Each coin is entered at most once.
- Guardrail pacing: if distinct entered coins lag a pace of 26 coins in
  the first five hours, tiny 0.012 SOL probe round trips on liquid,
  non-collapsing coins top the count up toward the 20-coin minimum.
- An equity floor stops new main positions if the account falls below
  8.7 SOL, keeping drawdown far inside the 50% guardrail.

On the kit's dev window (`grade-local`, process driver) this scored
**+3.821 SOL net PnL** over 90 coins (703 fills, 96 round trips, win rate
0.333) with 7.4% max drawdown and guardrails met; the top 3 coins made
40% of the gains, and at 2× fees it still made +2.318 SOL. Dev scores are
provisional — the final window is unseen chain data.

## Layout

- `main.ts` — the strategy (Node 22+, no dependencies, deterministic).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## License

MIT — see [LICENSE](LICENSE).
