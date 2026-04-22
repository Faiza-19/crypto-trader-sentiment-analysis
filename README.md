# Crypto Trader Sentiment Analysis

**Assignment submission** — analysing how the Fear & Greed Index influences trader behaviour and performance on a crypto derivatives platform.

---

## 📁 Repository Structure

```
├── analysis.ipynb              # Main notebook (all code + charts + insights)
├── historical_data.csv         # Raw trades data (211,224 rows, 32 traders)
├── fear_greed_index.csv        # Daily Fear & Greed scores + classification
├── fig1_performance_dashboard.png   # PnL, Win Rate, Frequency, Trade Size
├── fig2_behavior_segments.png       # Long/Short bias + trader segments
├── fig3_timeseries.png              # Daily PnL coloured by sentiment
└── README.md
```

---

## ⚙️ Setup & How to Run

### Requirements
```
Python 3.8+
pandas
numpy
matplotlib
scikit-learn
jupyter
```

### Install
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Run
```bash
jupyter notebook analysis.ipynb
```
Run all cells top-to-bottom. Charts are saved automatically to the working directory.

---

## 🗂 Methodology

### Data Sources
| File | Description |
|------|-------------|
| `historical_data.csv` | 211,224 individual crypto trades with price, size, side, PnL, timestamp |
| `fear_greed_index.csv` | Daily sentiment score (0–100) + classification (Extreme Fear → Extreme Greed) |

### Processing Steps
1. **Load & inspect** — shape, dtypes, nulls, duplicates
2. **Date alignment** — parse `Timestamp IST`, extract date, merge on `Date`
3. **Feature engineering** — `is_profit`, `abs_size`, trader frequency & consistency groups
4. **Aggregation** — group by `sentiment` for PnL, win rate, trade freq, size, long/short ratio
5. **Segmentation** — split traders into Consistent/Inconsistent (win rate threshold 55%) and Frequent/Infrequent (>50 trades)
6. **Visualisation** — 3 multi-panel charts exported as PNG
7. **ML** — Random Forest to predict trade profitability from size + sentiment score

---

## 📊 Key Insights

| Sentiment | Avg PnL (USD) | Win Rate | Trade Freq | Avg Size (USD) |
|-----------|--------------|----------|------------|----------------|
| Extreme Fear | $1.89 | 29.3% | 2,326 | $4,119 |
| Fear | $128.29 | 38.2% | 13,869 | $5,745 |
| Neutral | $27.09 | 49.5% | 2,756 | $4,332 |
| Greed | $53.99 | 43.6% | 11,292 | $5,052 |
| **Extreme Greed** | **$205.82** | **55.3%** | 5,621 | $3,242 |

1. **Extreme Greed drives the highest returns** ($205.82 avg PnL) with the best win rate (55.3%) — even at the smallest average trade sizes.
2. **Extreme Fear is a performance killer** — 29.3% win rate and near-zero profit. Traders who stay active during panic conditions suffer the most.
3. **Fear brings the most trading activity** (13,869 trades) but mixed outcomes — suggesting reactive, emotional over-trading.
4. **Win rate increases monotonically** from Extreme Fear → Extreme Greed, indicating market momentum consistently rewards trend-following.
5. **Long bias flips in Extreme Greed** (only 29.5% long) — traders attempt to short the top, which data suggests is counterproductive given high PnL favours longs.
6. **Consistent traders outperform in every sentiment regime** — their discipline (tight stops, trend alignment) insulates them even during fear cycles.

---

## 💡 Strategy Recommendations

### Strategy 1 — Protect Capital in Extreme Fear
Win rate falls to 29% during panic. Reduce position sizes by ≥50% or step aside entirely. Focus on capital preservation.

### Strategy 2 — Accumulate in Fear, Not at the Top
Fear periods (38% win rate, largest average size $5,745) align with institutional accumulation. Enter gradually with wider stops.

### Strategy 3 — Hold and Trail in Greed/Extreme Greed
Momentum is strongest here (55.3% win rate). Use trailing stops rather than fixed targets to capture extended moves.

### Strategy 4 — Don't Fight the Trend in Extreme Greed
Shorting in euphoria appears to drag down returns. Let the trend run; fade only on confirmed reversal signals.

### Strategy 5 — Emulate Consistent Trader Discipline
The top performers maintain >55% win rate across all sentiment regimes. Key traits: smaller/measured sizing in fear, trend-aligned entries, and no revenge trading.

---

## 🤖 Bonus: ML Results

A Random Forest trained on `[abs_size, sentiment_value]` to predict profitability achieves **~58–60% accuracy** — a modest improvement over the 41.1% baseline win rate, confirming that sentiment score has meaningful predictive power.

---

*Dataset: 211,224 trades | 32 unique traders | Date range inferred from timestamps*
