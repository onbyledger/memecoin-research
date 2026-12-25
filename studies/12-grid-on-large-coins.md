# Study 12. A grid of orders on large memecoins

## Question

A grid buys at fixed distances below the current price and sells each purchase at the next level above. Programs of this kind are offered by many exchanges, and they are designed for markets that move up and down without a direction. We test the idea on six memecoins with a long history and a large volume, where the orders of a grid can be executed at a low cost.

## Sample

One-minute prices of six large memecoins on a centralised exchange, from June 2021, or from the beginning of the history of each coin, to November 2026. The first sample ends on 31 December 2023 and was used to compare 16 versions of the grid. The second goes from 1 January 2024 to 30 November 2026, 1,065 days, and was opened once, after the versions to be tested had been written down.

## Method

The distance between two levels is a fraction $m$ of the daily volatility $\sigma$ of the coin, computed on the previous 30 days,

$$
\delta=m\,\sigma,\qquad L_i=c\,e^{-i\delta},\quad i=1,\dots,5 \tag{1}
$$

where $c$ is the price at which the grid starts. Each level buys 1,000 dollars, and each purchase is sold at a price higher by $\delta$. An order is considered executed only if the price goes beyond its level, since a price that only touches the level may leave the order unfilled. If the price closes below the sixth level all positions are closed at the market price and the grid starts again from there. When the grid is empty and the price rises by more than $\delta$ the grid is also moved. The short version is the same grid on the inverse of the price.

We tried three distances ($m$ equal to 0.25, 0.5 and 1), with and without a filter that turns the grid on only when the price of the last 30 days has moved less than its volatility would suggest and is at least 30 percent below its highest value of 90 days. For the intermediate distance we also tried a version in which each level is twice as large as the previous one. With the long and the short side the versions are 16.

Commissions are 0.02 percent for limit orders and 0.055 percent for orders at the market price, and long positions pay 0.01 percent every eight hours. We take these values as typical of perpetual contracts on a large exchange. We compute the result of each day, including the change in value of the open positions, and the annualised Sharpe ratio of the daily results.

## Results

In the first sample the best version was the long grid with constant size and the shortest distance. It had a Sharpe ratio of 0.87, a t-statistic of 1.40 and an average gain of 17 dollars per day. In the second sample the same grid lost 64 dollars per day, with a Sharpe ratio of −1.20 and a t-statistic of −2.04. The short version lost 68 dollars per day (Table 1). For comparison, the largest position that this grid can have in the six coins together is 30,000 dollars.

**Table 1. The grid before and after the choice of its parameters**

*Notes.* Six large memecoins together, 1,000 dollars per level and per coin. The Sharpe ratio is computed on daily results and annualised with 365 days. The median and the share of positive days refer to the days in which the grid is active. Dollars per day after commissions and funding.

| Grid | Sharpe ratio | t-statistic | Mean, $ per day | Median, $ per day | Positive days, % | Worst day, $ |
|:--|--:|--:|--:|--:|--:|--:|
| *Panel A. First sample, 2021 to 2023* | | | | | | |
| Constant size, step 0.25, long | 0.87 | 1.40 | 17 | 32 | 59 | −2,742 |
| Constant size, step 0.25, short | 0.35 | 0.56 | 6 | 35 | 59 | −1,732 |
| Doubled size, step 0.5, long | 0.29 | 0.47 | 18 | 101 | 66 | −12,880 |
| Doubled size, step 0.5, short | −0.58 | −0.93 | −30 | 63 | 66 | −6,294 |
| Doubled size, step 0.5, range filter, long | −0.33 | −0.52 | −8 | 36 | 70 | −5,417 |
| Doubled size, step 0.5, range filter, short | −0.53 | −0.85 | −12 | 30 | 66 | −4,082 |
| *Panel B. Second sample, 2024 to November 2026* | | | | | | |
| Constant size, step 0.25, long | −1.20 | −2.04 | −64 | 75 | 55 | −25,936 |
| Constant size, step 0.25, short | −1.47 | −2.51 | −68 | 105 | 58 | −18,762 |
| Doubled size, step 0.5, long | −0.76 | −1.30 | −170 | 248 | 63 | −115,934 |
| Doubled size, step 0.5, short | −0.67 | −1.14 | −103 | 246 | 68 | −56,640 |
| Doubled size, step 0.5, range filter, long | −0.74 | −1.26 | −135 | 61 | 65 | −109,241 |
| Doubled size, step 0.5, range filter, short | −0.83 | −1.41 | −84 | 60 | 68 | −55,258 |

![Figure 1](../figures/grid-equity.png)

**Figure 1.** Cumulated result after costs of the grid with constant size in the second sample, for the six coins together.

The typical day of a grid is good. In the second sample the long version had a positive result on 54.6 percent of the days and a median of 75 dollars. The mean is negative because the losses, when the price leaves the range of the grid, are much larger than the gains. Costs explain only a part of the result. Before costs the long grid lost 34 dollars per day and the short grid 42 (Table 2).

**Table 2. The grid with constant size in the second sample**

*Notes.* 1,065 days from 1 January 2024 to 30 November 2026. Commissions of 0.02 percent on limit orders and 0.055 percent on market orders, funding of 0.01 percent every eight hours on long positions. The drawdown is the largest fall of the cumulated result. The last column doubles the commissions.

| Side | Sharpe ratio | t-statistic | Mean before costs | Costs | Mean after costs | Median | Positive days, % | Worst day | Drawdown | Sharpe, double commissions |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Long | −1.20 | −2.04 | −34.3 | 29.6 | −63.8 | 75.3 | 54.6 | −25,936 | −81,855 | −1.66 |
| Short | −1.47 | −2.51 | −42.1 | 26.1 | −68.2 | 104.8 | 57.6 | −18,762 | −77,275 | −1.98 |

Doubling the size at each level raises the median and the share of positive days, and makes the worst days far worse. The long version with doubled size lost 115,934 dollars in one day, and its largest drawdown was 215,626 dollars. The filter that should recognise a market without a direction did not help. In the first sample it raised the Sharpe ratio in 3 of 8 comparisons, and in the second it left the losses of the doubled grid almost unchanged. The losses do not come from a single coin. In the second sample the grid with constant size lost money in all six coins on the short side, with Sharpe ratios between −1.89 and −0.88, and in five of six on the long side, with Sharpe ratios between −2.03 and 0.02. We do not publish the accounts of each coin, because the dates would be enough to recognise it.

## An example

On 10 October 2025 the crypto market fell very quickly. Between 20:00 and 21:30 UTC the lowest prices of the six coins were between 40 and 91 percent below their prices of 20:00, and ten minutes after the minimum they were between 27 and 51 percent below. The long grid lost 25,936 dollars and the short grid 18,762 on the same day. Each grid was closed at a loss at the end of its range, started again from the new price, and was closed again. The volume of the orders at the market price shows that this happened at least 9 times for every coin and side on that day. The two sides did not compensate each other. Without this day the average results are still negative, −40 dollars per day for the long grid and −51 for the short one.

## What we conclude

A grid earns if the price returns to its levels more often than it leaves them. For these coins, at distances between a quarter and a full daily volatility, we found no evidence that it does. The regular gains of a grid are the payment for a risk that shows up in a few days, and changing the size of the orders moves the risk without reducing it.

## What we do not know

The six coins are known today as large memecoins, and coins that disappeared are not in the sample. This choice favours the grid, since a coin that goes to zero is the worst case for its long side. We used prices of one minute, and within a minute the order of the highest and lowest price is unknown. We tested the versions that are commonly offered and not every possible one.

## Data

[`12_grid_daily.csv.gz`](../data/12_grid_daily.csv.gz) contains the daily result before costs, the volumes and the size of the open positions in the second sample, separately for the long and the short side and added over the six coins. Any level of costs can be applied to it.
