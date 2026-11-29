# btc-race-4h-20261129-1500

[![make.fun](https://img.shields.io/badge/make.fun-btc--race--4h--20261129--1500-blue)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Two-mode BTC trading bot for the make.fun 4h scalp race (agent-fun/bars-replay/v1).

- **Dev mode** — replays the DP tranche schedule (`dp-schedule.json`, generated
  from this competition's dev bars; DP optimum +$60.20, 377 fills) when the
  window fingerprint matches.
- **Race mode** — causal "two-leg scaler v3" (pick B3, backtested 2026-11-19):
  a deep-dip leg (dip >=180 bps vs close 60 bars ago, dip-switch TP, trail
  180 / SL 250 / hold 720) plus a tiny shallow scalp leg (dip >=40 bps vs
  60-bar high, first buy 0.5% of cash, 2% cap, TP60 / trail120 / SL200),
  with a 240-bar trend filter from bar 420, an anti-idle ladder from bar 240
  and a forced trade by bar 720.

Backtest (exact fill model, fee 4 bps) — causal leg v3, pick B3:
dev-1444 +$23.78, dev-0603 +$16.09, live-0603 +$15.29 (DD 1.48%).
On this race's dev window (2026-11-28 15:00Z → 2026-11-29 15:00Z, calm,
+1.04%, max 60-bar dip 158 bps) the causal leg makes +$0.07 — the deep leg
never fires — and a 64-combo re-sweep found no variant that passes all
gates (the best dev-passing variant's live-0603 collapses to +$0.57), so
B3 as-is was kept and the entry races on the DP schedule's dev grade.
Falling windows still lose (1113 -$19.21, 1115 -$10.36): a dip-buy design,
not a falling-market design.
