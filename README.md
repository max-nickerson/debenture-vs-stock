# Debenture vs stock

**`stock_signal_v5.ipynb` (current):** one row per debenture (duration, rate, spread over CDI or NTN-B, stock, B3 trades). Charts the fund's PnL against the stock rule, the ML that avoids losses, an active ML and CDI. Put it next to `sql_func.py` and run all. The ML in `stock_signal_v3.ipynb` is superseded: its company average price used debentures not yet issued, which leaks the future.

Does a company's debenture come back to the price its stock implies? One short notebook, two rules:

- **A, buy the dip:** buy when the debenture falls well below fair (z-score under -2), sell when it is back at fair, then hold nothing.
- **B, follow the stock:** hold the debenture only while the stock is up over the last 20 days.

## Rule B with fewer trades
[rule_b.ipynb](rule_b.ipynb) runs both companies at once. It buys only when the stock is up more than 10% in 20 days, and sells when that return falls below zero. Set `ENTER = 0` for the original version.

| | Trades | Made money | Profit (points of par) |
|---|---|---|---|
| Rede D'Or, any rise | 48 | 48% | +3.97 |
| Rede D'Or, above 10% | 17 | 59% | +4.51 |
| Hapvida, any rise | 53 | 47% | +9.47 |
| Hapvida, above 10% | 25 | 60% | +9.62 |

**On 60 other companies** the 10% rule made about 820 trades, about half made money, and the average was only +0.04 points per trade. That is too small to tell apart from luck (t-stat 0.6). Entry levels of 0, 5, 10, 15 and 20% were tried, plus four versions that also waited for the debenture to be down first. Those four lost money on the other companies.

## Rule B on every company
[rule_b_all_companies.ipynb](rule_b_all_companies.ipynb) runs the 10% rule on 113 stocks that have debentures. It reads prices from a SQL database through `try_retry(query)` in your own `sql_func.py` (not included), which must return a DataFrame. Blanks are filled for at most 3 days.

On public prices (85 companies, since 2017): 1,175 trades, 50% made money, +0.05 points per trade, t-stat 0.6. Not proven.

## Rule B inside a fund
[fund_rule_b.ipynb](fund_rule_b.ipynb) takes a fund's real debenture book day by day and compares it with two versions that follow the stock signal: **avoid losses** (sell debentures whose stock fell more than 10% in 20 days, spread the money over the rest) and **active** (also 50% more in debentures whose stock rose more than 10%). PnL comes from the fund's positions view, checked against ANBIMA prices; trades happen only on days the debenture traded on B3. Data is saved to `dados/raw`, `dados/clean` and `dados/features` (not in the repo). Needs your own `sql_func.py`.

**Version 2:** [fund_rule_b_v2.ipynb](fund_rule_b_v2.ipynb) keeps only the weak side, counts one signal per company, adds a machine-learning filter (meta-labeling: a walk-forward gradient-boosting model that decides whether to act on each signal, trained on total return versus the other debentures) and prints an alert list for today. Reuses `dados/raw` if already downloaded.

**Version 3 (current):** [stock_signal_v3.ipynb](stock_signal_v3.ipynb) trains the machine-learning filter on all companies with stock and debentures since 2021 (weighted by how big each fall was), tests it on an equal-weight book of all those debentures and on the real fund, and saves a daily alert list. Downloads year by year into `dados/raw` and only fetches what's missing.

## Result
Profit in points of par, without interest, after 1 bp each way. Public prices, 2022 to 27/10/2026.

| | Rede D'Or | Hapvida |
|---|---|---|
| A: buy the dip | -2.46 | -21.65 |
| B: follow the stock | **+3.90** | **+9.36** |
| Always hold | +3.39 | -28.72 |

![Rule A](rule_a.png)
![Rede D'Or](result_rdor.png)
![Hapvida](result_hapv.png)

**Why A loses:** the fair line is mostly a 60-day average of the debenture itself. When the debenture falls, fair falls to meet it, so the gap can close at a loss.

**Limits of B:** only two companies, rule B was chosen after seeing A fail, and indicative prices may not be tradable. Waiting 5 days instead of 2 turns Hapvida negative (-2.73). This is a study, not investment advice.

## Run
`pip install pandas openpyxl matplotlib jupyter`, put `data.xlsx` beside the notebook and run all cells. The data is not included.

| Sheet | Columns |
|---|---|
| Sheet1 | Date, HAPV3, RDOR3 (prices adjusted for splits) |
| Sheet2 | Date, one column per Rede D'Or debenture (% of par) |
| Sheet3 | Date, one column per Hapvida debenture (% of par) |

For Hapvida, change the `STOCK, SHEET` line in the first cell of `debenture_vs_stock.ipynb`.
