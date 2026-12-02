# Live track record

Updated as results come in, good or bad. Last update: 2 December 2026 (prices to 1 December).

## Paper trading (simulated money, real prices, real costs)

Book C2: each session, buy the 5 highest-ranked and short the 5 lowest-ranked stocks (Rs 10,000 each) at the open, close all at
the close. Charges: brokerage, STT, stamp duty, exchange fees, GST, SEBI fee and 10 bps slippage per side.

A session counts only if its order file was written before the open. Order files written later are kept for audit but not scored.

| Week | Scored sessions | Net | Note |
|---|---|---|---|
| 17 - 23 Nov 2026 | 4 | −Rs 3,434 | Poor start. Losses came mostly from two short squeezes (+8.9 %, +6.2 %). 17 Nov is not scored: its order file was written after the open (+Rs 107 not counted). |
| 24 - 30 Nov 2026 | 4 | +Rs 194 | 24 Nov was a market holiday. |
| 1 Dec 2026 | 0 | – | Not scored: a software fault stopped the order file from being written before the open. Fixed the same evening. |
| **Total** | **8** | **−Rs 3,240 (−3.2 % of Rs 1 lakh)** | 37 of 80 trades won; costs Rs 802. |

**Correction (2 Dec):** an earlier version of this page counted 17 Nov (5 sessions, −Rs 3,327 for the first week). Under the
book's rules 17 Nov is not scored, so the first week is 4 sessions, −Rs 3,434.

Tests of a liquidity floor and a stop-loss on 2024-25 data did not improve the book, so the rules stay unchanged.

Backtest expectation for this book (Jan 2024 - Sep 2025): +0.346 % a day after costs, with a daily swing of about ±1.1 %.
So far the book is well below that. The ranking itself is holding up: over the 6 live days scored so far, 59.1 % of the top and
bottom 2 % calls beat or lagged the market as called (backtest: 59.2 %). The losses came from a few extreme names in the 5 + 5 book.
A fair live verdict needs about 20 to 30 scored sessions (late December 2026).

## Shadow test (next version vs live model)

Candidate next versions run every night next to the live model without changing anything that is published. They are scored once
each forecast's outcome is known. A switch needs at least 10 scored days.

| Scored days | Live model IC (average) | Candidates vs live | Note |
|---|---|---|---|
| 6 (20 - 30 Nov 2026) | 0.055 | +0.003 to +0.004 | Too close to call after 6 days. Daily live IC ranged from −0.150 (26 Nov) to +0.211 (23 Nov). |
