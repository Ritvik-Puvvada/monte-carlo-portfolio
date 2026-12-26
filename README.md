# Monte Carlo Portfolio Risk

If I invest ₹1,00,000 in five Indian stocks and gold, how much could I lose in a year, and how can I lower that risk?

**The whole idea:** nobody knows the future, so we create 10,000 possible years from past days and see what happens in them.

The full analysis is in [Monte_Carlo_Portfolio.ipynb](Monte_Carlo_Portfolio.ipynb).

## Results

**Raising gold from 10% to 30% cuts the loss in a bad year from 14% to 9%, and the typical gain stays at about 14%.**

| Gold in the portfolio | Gain in a typical year | Loss in a 1-in-20 bad year (95% VaR) | Chance of losing money |
|---|---|---|---|
| 0% | 14.6% | 17.2% | 24% |
| **10% (original)** | 14.4% | 14.3% | 22% |
| 20% | 14.3% | 11.7% | 19% |
| **30%** | 14.0% | **9.2%** | 17% |
| 40% | 13.7% | 7.2% | 15% |

![Effect of gold](images/gold.png)

Why it works: gold's correlation with these stocks is about 0, so it can hold up when they fall. This is **diversification**.

## How it works

1. **Load** 10 years of daily prices for Reliance, Infosys, HDFC Bank, ITC, Tata Motors and a gold ETF.
2. **Simulate a year:** pick 252 random past days and join them together. Repeat 10,000 times.
3. **Measure the risk:** look at the typical year and the 1-in-20 bad year.
4. **Compare** portfolios with different amounts of gold.
5. **Search for the "best" weights** using the Sharpe ratio, then check them on later years.

![Simulated years](images/simulation.png)

## Do the "best" weights stay best?

No. They were chosen on 2015 to 2021 and checked on 2022 to 2024:

| Portfolio | Sharpe 2015-2021 | Sharpe 2022-2024 |
|---|---|---|
| Original, 10% gold | 0.52 | 0.45 |
| More gold, 30% | 0.54 | **0.60** |
| "Best" weights | **0.81** | 0.10 |

The "best" weights only bet on what had already done well. Gold also had a strong run in 2022 to 2024, so this is one check, not proof.

## Data

NSE closing prices from 2015 to 2024, adjusted for splits and bonus shares, from
[eod2_data](https://github.com/BennyThadikaran/eod2_data).

## Run it

Use Python 3.11, 3.12 or 3.13. The data is included.

```bash
pip install -r requirements.txt
jupyter notebook Monte_Carlo_Portfolio.ipynb
```

## Limits

- It assumes the future will look like 2015 to 2024.
- Picking days at random ignores long bad spells.
- Dividends, taxes and trading costs are left out.

This is a learning project, not investment advice.
