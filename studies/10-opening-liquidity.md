# Study 10. Liquidity at the opening of the pool

## Question

Every trade in a pool pays a fee, and part of it goes to those who provide the pool with SOL and tokens. A new pool is traded intensely. In the October recording the median coin that graduated after the creation block has 1,913 recorded trades in its pool during the first hour, for a total of 716 SOL, while the pool opens with 67.41 SOL. We ask what would have happened to a deposit made at the opening.

## Samples

The first sample was collected in November 2026. We listed the coins that graduated in two consecutive groups of days at the beginning of the month and followed the pools with SOL as their currency, 31 in the first group and 23 in the second, reading the balances from a public node after 1, 6, 24 and 72 hours. The first group was used to understand the structure of the pools, and the second was opened only after the question had been written down. Some balances could not be recovered, so the number of pools changes slightly with the horizon. Of the 54 pools, 23 belong to standard coins and 31 to special-mode coins. The first open with 67.41 SOL or slightly more, the second with 0.18 SOL in the median case.

The second sample is the October recording, with the pools of all standard coins that graduated.

## Method

The holder of a share $w$ of a pool with $s$ SOL and $M$ tokens owns $ws$ SOL and $wM$ tokens. The price of the pool is $(s+v)/M$, where $v$ is the 17.58 SOL that the platform sets aside for a standard coin and zero for a special-mode coin, as explained in the [common definitions](00-definitions.md). The tokens are therefore worth $w(s+v)$ and the whole share $w(2s+v)$. If no liquidity is added or removed, the value of a deposit changes by the factor

$$
\frac{V_t}{V_0}=\frac{2s_t+v}{2s_0+v} \tag{1}
$$

This ratio already includes the fees left in the pool for the liquidity providers. It does not include the cost of buying the tokens for the deposit or the loss from selling them at the end, which would lower the result. The tokens are valued at the price of the pool, and in a standard coin this price does not fall below a minimum even when there is almost no SOL left to pay for them. For this reason we also report how much of the deposited SOL remains in the pool.

We compare the deposit with the same SOL and tokens kept outside the pool. At the opening price a deposit in a standard pool consists of 44 percent of SOL and 56 percent of tokens. In special-mode pools the two parts are equal.

In all the pools of the November sample the only liquidity was the initial deposit made by the platform, whose shares had been destroyed. Nobody else had added liquidity. The calculation is therefore about a hypothetical provider, and we assume that a small deposit would not have changed the trades.

## An example

The standard pool closest to the median after one day opened with 67.41 SOL and had 0.61 SOL after 24 hours. From the equation, the value of a share was $(2\times0.61+17.58)/(2\times67.41+17.58)$, or 12.3 percent of the initial value. A deposit worth 10 SOL at the opening, with 4.42 in SOL and 5.58 in tokens, became 0.04 SOL and tokens worth 1.19 SOL at the price of the pool. The second amount is larger than all the SOL that the pool still contained, so that a holder could not have obtained it. Kept outside the pool, the initial SOL and tokens would have been worth 4.68 SOL at the same price.

## Results

Table 1 gives the results. In standard coins the median deposit was worth 14.0 percent of its initial value after one hour and 12.4 percent after 24 hours. These values are close to the minimum of the equation for an empty pool, which is 11.5 percent. Of the SOL deposited, 2.8 percent was left in the median pool after one hour and 0.9 percent after 24. In special-mode coins the median values are 14.0 and 12.3 percent. After one hour 6 of 48 pools were above their initial value, and after 24 hours none of 49. The two groups of days give the same median after 24 hours, 12.3 percent.

**Table 1. Value of a deposit made at the opening of the pool**

*Notes.* Pools opened between 4 and 10 November 2026. The first four columns after the number of pools describe the value of the deposit as a percentage of the initial value, equation (1), fees included. A pool is in profit if this value is above 100. The next column is the median value of the same SOL and tokens kept outside the pool, and the last one is the median share of the deposited SOL that is still in the pool.

| Time after the opening | Pools | Median | 25th percentile | 75th percentile | Pools in profit | Kept outside | SOL left |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Standard coins* | | | | | | | |
| 1 hour | 22 | 14.0 | 12.3 | 162.0 | 6 | 47.1 | 2.8 |
| 6 hours | 22 | 12.4 | 12.2 | 14.1 | 1 | 46.8 | 1.0 |
| 24 hours | 21 | 12.4 | 12.2 | 13.6 | 0 | 46.8 | 0.9 |
| 72 hours | 23 | 12.4 | 12.2 | 13.6 | 0 | 46.8 | 1.0 |
| *Panel B. Special-mode coins* | | | | | | | |
| 1 hour | 26 | 14.0 | 11.8 | 22.6 | 0 | 51.0 | 14.0 |
| 6 hours | 26 | 13.1 | 11.8 | 22.6 | 1 | 50.8 | 13.1 |
| 24 hours | 28 | 12.3 | 11.5 | 16.3 | 0 | 50.7 | 12.3 |
| 72 hours | 25 | 12.3 | 11.1 | 13.3 | 0 | 50.7 | 12.3 |
| *Panel C. All pools* | | | | | | | |
| 1 hour | 48 | 14.0 | 12.2 | 25.0 | 6 | 50.7 | 12.3 |
| 6 hours | 48 | 13.0 | 12.2 | 16.3 | 2 | 50.6 | 11.5 |
| 24 hours | 49 | 12.3 | 12.1 | 14.3 | 0 | 50.6 | 10.9 |
| 72 hours | 48 | 12.3 | 12.0 | 13.6 | 0 | 50.6 | 10.8 |

![Figure 1](../figures/opening-liquidity.png)

**Figure 1.** Value of a deposit made at the opening of the pool as a share of the initial value, for the November sample. Each point is a pool, grey for standard coins and white for special-mode coins, and the horizontal bars are medians of all pools. The vertical axis is logarithmic.

Someone who kept the same SOL and tokens outside the pool would have been left with 50.6 percent of the initial value after 24 hours in the median case, that is with the SOL and almost nothing else. The deposit was worth less than this in 48 of 49 pools, because a pool gives SOL and receives tokens during the whole fall. The fees did not come close to covering the difference.

The October recording gives the same picture on a larger number of pools (Table 2). From the fifth minute to the end of the first day the value of a share falls to 19.9 percent in the median later graduate and to 3.8 percent in the median coin completed at birth. It is higher at the end than at the beginning in 4.1 and 7.7 percent of cases.

**Table 2. Value of a deposit made later, October recording**

*Notes.* Value of a share of the pool at the second time as a percentage of its value at the first, fees included. All pools of standard coins seen in the recording. The last column is the median ratio of the SOL balances of the pool.

| Interval | Pools | Median | Mean | Above 100, % | SOL left |
|:--|--:|--:|--:|--:|--:|
| *Graduated later* | | | | | |
| From 5 minutes after graduation, 1 hour later | 3,051 | 31.7 | 51.8 | 11.9 | 14.9 |
| From 5 minutes after graduation, 24 hours after graduation | 2,847 | 19.9 | 34.6 | 4.1 | 6.6 |
| From 1 hour after graduation, 1 hour later | 3,181 | 99.7 | 94.1 | 17.7 | 98.5 |
| From 1 hour after graduation, 24 hours after graduation | 2,978 | 94.8 | 80.9 | 9.8 | 81.2 |
| *Completed in the creation block* | | | | | |
| From 5 minutes after graduation, 1 hour later | 4,739 | 7.9 | 37.5 | 21.9 | 0.4 |
| From 5 minutes after graduation, 24 hours after graduation | 4,478 | 3.8 | 18.3 | 7.7 | 0.2 |
| From 1 hour after graduation, 1 hour later | 5,063 | 100.0 | 93.0 | 18.7 | 100.0 |
| From 1 hour after graduation, 24 hours after graduation | 4,804 | 100.0 | 86.1 | 16.7 | 100.0 |

A provider who waits for one hour avoids most of the fall. In later graduates the median share then loses only 0.3 percent in the following hour, but by that time most of the trading is over. In the median pool the first hour contains 99 percent of the volume of the first day. The value of a share is higher at the end of the day than after the first hour in 9.8 percent of cases.

## What we conclude

Providing liquidity to a coin that has just graduated is equivalent to buying the coin gradually while it falls. The fees are included in the calculation, and they do not compensate for the value that leaves the pool. The absence of outside providers in all the pools that we examined is consistent with this result.

## What we do not know

The November sample is small and covers about a week. The two samples do not contain pools on other exchanges, where the provider can choose a price range and a higher fee. Study 11 looks at those.

## Data

[`10_opening_liquidity.csv`](../data/10_opening_liquidity.csv) contains the November pools, and the balances of the October pools are in [`04_graduates.csv.gz`](../data/04_graduates.csv.gz).
