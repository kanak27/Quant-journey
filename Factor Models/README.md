# Factor Models 📊

Asset-pricing models applied to the Nifty 50, from one factor to four, plus the momentum strategy behind the fourth. All notebooks share **one universe, one window and one risk-free rate**, so their results compare directly.

```
Factor Models/
├── CAPM.ipynb                # Single factor: beta, alpha, Security Market Line (2- and 5-year windows)
├── Fama-French.ipynb         # Three factors: market + size (SMB) + value (HML)
├── Momentum.ipynb            # 12-1 momentum long-short (Q5 − Q1) with Indian transaction costs
└── Factor Comparison.ipynb   # CAPM vs Fama-French 3 vs Carhart 4 on identical data
```

| Setting | Value |
|---|---|
| Universe | Today's 50 Nifty constituents |
| Window | **1 Apr 2021 – 31 Mar 2026** (five Indian financial years, FY22–FY26) |
| Risk-free rate | 6.5% a year |
| Data | Yahoo Finance via `yfinance`: adjusted close for returns, unadjusted close × shares for market cap |
| Momentum signal | Sum of monthly returns over months *t−13* to *t−2* (skips the latest month); top quintile long, bottom quintile short, monthly rebalance |

The window opens in the Covid second wave. Momentum's first portfolio (April 2021) is ranked on the March 2020 crash and the rebound that followed.

---

## CAPM vs Fama-French vs Carhart

Every stock is regressed three times on exactly the same days, with Newey-West (HAC) standard errors. Models are compared on **adjusted R²**: plain R² can't fall when a regressor is added, so "R² went up" proves nothing on its own.

| 50 stocks, daily | CAPM | Fama-French 3 | Carhart 4 |
|---|---|---|---|
| Mean adjusted R² | 0.266 | 0.334 | 0.348 |
| Stocks better than the previous model | — | 50 / 50 | 38 / 50 |
| Significant new loadings (\|t\| > 2) | — | SMB 40, HML 40 | WML 33 |
| Mean \|alpha\| (annualised) | 11.6% | 11.7% | 10.2% |
| Stocks with \|t(alpha)\| > 2 | 7 | 8 | 5 |
| Mean market beta | 0.99 | 0.98 | 0.96 |

**Size and value earn their place.** Adjusted R² rises for every stock, by 0.07 on average, and both loadings are significant for 40 of 50 names. Value sorts the way theory predicts: metals and PSUs (Hindalco, ONGC, Tata Steel, Coal India) load strongly positive on HML; Hindustan Unilever, Asian Paints, Max Healthcare and Nestlé load negative.

**Momentum adds a smaller, real increment.** Adjusted R² improves for 38 of 50 stocks and alpha shrinks for 39. For Adani Ports and Adani Enterprises, more than half of CAPM's "alpha" turns out to be momentum exposure (9.4% → 4.4% and 11.4% → 4.6%).

**Market beta is less stable than it first looks.** Market betas from CAPM and Carhart correlate 0.82. In this window value and momentum both moved with the market (correlations 0.31 and 0.26), so adding them takes over part of what CAPM had attributed to market beta.

**The large alphas are mostly survivorship.** BEL (43% a year), Max Healthcare (30%), Coal India (29%), NTPC and ONGC (23% each) sit in today's index partly *because* they rallied. The negative end is the de-rating of quality, consumption and IT: TCS (−11%), HDFC Life (−9%), HUL and Asian Paints (−8%), Infosys, Wipro and HDFC Bank (−7%). Factors trim these alphas but cannot remove a bias in how the universe was chosen.

### What the factors earned

| Factor | Annual return | Volatility | t-stat |
|---|---|---|---|
| Market (excess of risk-free) | 3.0% | 13.8% | 0.48 |
| SMB (size) | 0.8% | 8.2% | 0.22 |
| HML (value) | −0.1% | 11.9% | −0.01 |
| WML (momentum) | 10.7% | 16.2% | 1.46 |

None is statistically significant: five years can't establish a premium, not even the market's. Unusually, momentum correlates *positively* with value (+0.25). Over this period the winners were the value names, so momentum largely rode the PSU and metals rally.

---

## Momentum strategy

| Apr 2021 – Mar 2026 | Momentum gross | Momentum net | Nifty 50 |
|---|---|---|---|
| CAGR | 9.3% | 6.7% | 8.7% |
| Volatility | 16.2% | 16.2% | 13.4% |
| Sharpe | 0.63 | 0.48 | 0.21 |
| Max drawdown | −21.0% | −22.8% | −14.8% |

- **Costs:** the long leg is cash delivery and only the change in weights is traded. The short leg is stock futures, rolled in full every month because Indian stock futures are physically settled. Blended cost ≈ 8.2 bps per side; cost drag 2.4% a year.
- **Break-even:** 34 bps per side, 4.2× the realistic cost.
- **Market beta 0.19:** close to market-neutral.
- **Alpha:** 9.7% a year after CAPM (t = 1.28) and 9.2% after Fama-French 3 (t = 1.47), with a 0.92 loading on SMB. Positive and economically large, but **not statistically significant** over 60 months; reaching t ≈ 2 would take roughly ten years of similar performance.

**Sharpe for a long-short.** The short leg is futures, whose price already carries the risk-free rate, so the strategy earns (Q5 − Q1) + r_f per rupee of capital. Its excess return is therefore Q5 − Q1, and the risk-free rate is not subtracted again. Nifty's Sharpe does subtract it.

---

## Caveats

- **Survivorship bias:** today's constituents applied backward inflate alphas and flatter momentum's long leg.
- **Static size/value sort** on 31 Mar 2026 is look-ahead in SMB and HML. A proper build re-sorts every June on point-in-time fundamentals, which `yfinance` can't supply that far back.
- **Self-built factors from 50 large caps:** "small" means smaller large caps. The IIM Ahmedabad India factor library, built from the full market, is the benchmark for validation.
- **Known data issues, to fix:** Yahoo reports Infosys's book equity in USD (book-to-market 0.002 instead of about 0.2), and Tata Motors PV's book value predates the Oct 2025 demerger. Both shift a stock into the wrong HML bucket.
- **Nifty is a price index** (no dividends), so the market factor understates total return by roughly the dividend yield.
- **Equal-weighted** buckets and portfolios; the original Fama-French factors are value-weighted.
