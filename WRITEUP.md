# Write-Up: Crypto Trader Sentiment Analysis
*Max 1 page summary — Methodology · Insights · Strategy*

---

## Methodology

Two datasets were merged on date: 211,224 crypto derivative trades from 32 unique traders, and daily Fear & Greed Index classifications (Extreme Fear → Extreme Greed). Trades were timestamped, aligned to calendar dates, and enriched with `is_profit`, `abs_size`, and trader-level segment flags (consistent vs inconsistent; frequent vs infrequent). Performance metrics — average PnL, win rate, trade frequency, and average trade size — were aggregated by each sentiment regime and charted in three figures.

---

## Key Insights

**Performance follows sentiment.** Average PnL rises from $1.89 in Extreme Fear to $205.82 in Extreme Greed. Win rate follows the same staircase: 29% → 38% → 49% → 44% → 55%. The market rewards patience and trend-following.

**Volume spikes in Fear, not Greed.** Fear accounts for 13,869 trades — the busiest regime — but delivers mixed returns. This suggests emotional, reactive over-trading when news is bad, rather than disciplined entry.

**Long bias inverts counterintuitively.** Traders go 52.7% long during Fear but drop to 29.5% long in Extreme Greed — trying to short the top. Given PnL is highest in Extreme Greed, this short bias appears to be a costly timing mistake.

**Consistent traders are insulated.** Traders with a win rate above 55% maintain positive PnL across all five sentiment regimes, while inconsistent traders post losses in both Fear and Extreme Fear. Discipline, not market timing, is the differentiator.

---

## Strategy Recommendations

| # | Regime | Action |
|---|--------|--------|
| 1 | Extreme Fear | Cut size ≥50%. Capital preservation over activity. |
| 2 | Fear | Scale in gradually — institutions accumulate here. Use wider stops. |
| 3 | Greed / Extreme Greed | Trail stops; ride momentum. Avoid premature shorts. |
| 4 | All regimes | Follow consistent-trader discipline: defined stops, trend-aligned entries, no revenge trading. |

---

*211,224 trades · 32 traders · Fear & Greed Index merged on trade date*
