# Cross-Asset Dynamics: Tracking Risk and Opportunity Across Modern Market Regimes (1995–2026)

**DATA 3453-001 – Data Visualization, Fall 2026** · Suhayb Sherif

When does diversification protect investors in a market shock, and when does it fail? This project compares stocks, Treasury bonds, gold, real estate, oil and the U.S. dollar across four shocks over 30 years of daily data. It then asks whether the 2023–2026 AI rally looks like the 1995–2000 Dot-Com rally.

**Hypothesis:** in inflationary shocks, stocks and bonds fall together, but at least one series still rises consistently.

---

## Key findings

| | Dot-Com bust | 2008 crisis | COVID crash | 2022 rate hikes |
|---|---|---|---|---|
| Stocks (S&P 500) | −49.1% | −55.2% | −33.7% | −24.5% |
| Treasury bonds | +37.6%* | +20.2% | +6.4% | **−15.4%** |
| Gold | – | +23.9% | −3.6% | −7.3% |
| Real estate | – | −69.3% | −41.5% | −31.9% |
| Oil | +5.2% | −41.4% | −56.2% | **+15.6%** |
| U.S. dollar | +2.1% | +13.3% | +2.9% | **+17.7%** |

\* Estimated from the 10-year yield (IEF did not exist yet).

- **Bonds protected in every deflationary shock and failed in 2022**, when they fell alongside stocks.
- **The U.S. dollar is the only series that rose in all four shocks.** Oil rose in 2022 and slightly in the Dot-Com bust (+5.2%), but collapsed in 2008 and 2020.
- **Real estate fell harder than stocks in all three shocks where it has data** (2008, COVID and 2022).
- **The stock–bond correlation changes sign over time.** It was mostly negative from 2000 to 2020, briefly turned positive in 2021, and has been mostly positive since mid-2022. It was also positive for most of 1995–1997.
- **The AI rally matches Dot-Com on price but not on conditions.** The Nasdaq was up 132% at day 979 against 150% for Dot-Com, but yields are lower (4.25% vs 6.07%), inflation is higher (3.28% vs 2.39%), and bonds have not rallied (+8% vs +51%).

---

## Charts

**Who gained and who lost in each shock**
![Shock returns](figures/6_shocks.png)

**Does the stock–bond relationship flip? (60-day rolling correlation)**
![Rolling correlation](figures/7_rolling_stock_bond_corr.png)

**Is the AI rally like the Dot-Com rally?**
![AI vs Dot-Com](figures/8_ai_vs_dotcom.png)

**Correlation of daily returns, 2005–2026**
![Era 2 heatmap](figures/5_era2_heatmap.png)

---

## Data

Daily data, January 1995 to November 2026. It is split into two eras because the bond, gold and real estate ETFs did not all exist until late 2004.

| Era | Period | Trading days | Series |
|---|---|---|---|
| 1 | 1995–2002 | 2,015 | S&P 500 (^GSPC), Nasdaq (^IXIC), WTI oil, 10-yr yield, VIX, Dollar Index |
| 2 | 2005–2026 | 5,511 | Era 1 series + SPY, QQQ, RSP, IEF, GLD, VNQ |

- **Yahoo Finance** (via `yfinance`): ^GSPC, ^IXIC, DX-Y.NYB, SPY, QQQ, RSP, IEF, GLD, VNQ
- **FRED** (via `pandas-datareader`): DCOILWTICO (oil), DGS10 (10-yr yield), VIXCLS (VIX), CPIAUCSL (CPI)

### Cleaning
1. All series aligned to S&P 500 trading days.
2. WTI's −$36.98 on 20 April 2020 (a futures-expiry artifact) set to missing and filled with the prior close ($18.31).
3. Remaining gaps forward-filled. Oil needed the most: 16.1% of Era 1 days and 2.7% of Era 2 days.
4. Returns are daily % changes. The 10-year yield uses the daily change in percentage points.
5. **Era 1 bond returns are estimated** as `yesterday's yield / 252 − 7.5 × change in yield`. Checked against IEF over 2005–2026: 0.96 daily correlation and the same volatility (6.7%).
6. CPI is converted to year-over-year inflation for the AI vs Dot-Com comparison.

---

## Critique and redesign

Two early default charts were redesigned. The versions are in [figures/before/](figures/before/) and [figures/after/](figures/after/), with matching file names.

| | Before | After |
|---|---|---|
| Heatmap | Default yellow–purple scale, ticker codes, no values, 12 series with duplicates | Red–blue scale centred on zero, plain names, values in every cell, 8 series |
| Shocks | Raw ETF prices on six different scales, no shocks marked | One total-return bar per asset per shock, shared scale, green = gain, orange = loss |

The shock, rolling-correlation and AI vs Dot-Com charts use Okabe-Ito colours, and the redesigned heatmap uses a red–blue diverging scale.

---

## Limitations

- Era 1 indices exclude dividends and Era 2 ETFs include them, so comparisons between the Dot-Com bust and later shocks are approximate (Dot-Com stock returns exclude dividends).
- There is only one clear inflationary shock (2022), so "consistently" rests mainly on it.
- Era 1 bond returns are estimated, and 16% of Era 1 oil values are filled.
- The Dollar Index and VIX are not directly investable.
- Correlation is not cause, and nothing here is a forecast.

---

## References

- Federal Reserve Bank of St. Louis. *Federal Reserve Economic Data (FRED)*: [DCOILWTICO](https://fred.stlouisfed.org/series/DCOILWTICO) (WTI crude oil), [DGS10](https://fred.stlouisfed.org/series/DGS10) (10-year Treasury yield), [VIXCLS](https://fred.stlouisfed.org/series/VIXCLS) (CBOE Volatility Index), [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL) (Consumer Price Index). Retrieved 27 November 2026.
- Yahoo Finance. Daily prices for ^GSPC, ^IXIC, DX-Y.NYB, SPY, QQQ, RSP, IEF, GLD and VNQ, accessed with the `yfinance` Python library. [finance.yahoo.com](https://finance.yahoo.com). Retrieved 27 November 2026.
- Python libraries: pandas, pandas-datareader, NumPy, matplotlib, yfinance.

---

## How to run

```bash
pip install pandas numpy matplotlib yfinance pandas-datareader
jupyter notebook Crossasset.ipynb
```

Run all cells top to bottom. The notebook downloads the data live, so the latest numbers may differ slightly from those above (retrieved 27 November 2026). Every chart is saved to `figures/`.

## Repository

```
Crossasset.ipynb        # full analysis: download, cleaning, charts
figures/
  1_era1_prices.png ... 8_ai_vs_dotcom.png   # every chart in notebook order
  before/  after/                            # critique and redesign pairs
```
