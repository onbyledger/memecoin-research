# Study 10. Liquidity at the opening of the pool

## Question

Every trade in a pool pays a fee, and part of it goes to those who provide the pool with SOL and tokens. A new pool is traded intensely. In the October recording the median coin that graduated after the creation block has 1,913 recorded trades in its pool during the first hour, for a total of 716 SOL, while the pool opens with 85 SOL. We ask what would have happened to a deposit made at the opening.

## Samples

The first sample was collected in November 2026. We listed the coins that graduated in two consecutive groups of days at the beginning of the month and followed the pools with SOL as their currency, 31 in the first group and 23 in the second, reading the balances from a public node after 1, 6, 24 and 72 hours. The first group was used to understand the structure of the pools, and the second was opened only after the question had been written down. Some balances could not be recovered, so the number of pools changes slightly with the horizon.

The second sample is the October recording, with the pools of all standard coins that graduated.

## Method

A pool of this type keeps the product of its two balances constant, apart from the fees that are added to it. The holder of a share $w$ of a pool with $s$ SOL owns $ws$ SOL and tokens that are worth the same amount at the current price, so that the value of the share is $2ws$. If no liquidity is added or removed, the value of a deposit changes in proportion to the SOL balance, and

$$
\frac{V_t}{V_0}=\frac{s_t}{s_0} \tag{1}
$$

This ratio already includes the fees left in the pool for the liquidity providers. It does not include the cost of buying the tokens for the deposit or the loss from selling them at the end, which would lower the result.

In all 54 pools of the November sample the only liquidity was the initial deposit made by the platform, whose shares had been destroyed. Nobody else had added liquidity. The calculation is therefore about a hypothetical provider, and we assume that a small deposit would not have changed the trades.

## An example

One of the pools had 68 SOL at the start and 1.89 SOL after 24 hours. A deposit worth 10 SOL at the start, half in SOL and half in tokens, would have been worth 0.28 SOL.

## Results

Table 1 gives the results. After one hour the median deposit had 12.3 percent of its initial value, and after 24 hours 10.9 percent. Of the 49 pools measured after 24 hours, none was above its initial value. The two groups of pools give almost the same median, 11.1 and 10.6 percent. Pools with more money at the start did worse. With at least 10 SOL the median share left after 24 hours was 0.9 percent.

**Table 1. Value of a deposit made at the opening of the pool**

*Notes.* Pools of coins that graduated in the first ten days of November 2026. The share is the SOL balance of the pool divided by the balance at the start, which for a constant-product pool equals the change in the value of a deposit, fees included. In percent of the deposit.

| Time after the opening | Pools | Median | 25th percentile | 75th percentile | Pools in profit |
|:--|--:|--:|--:|--:|--:|
| *Panel A. First group* | | | | | |
| 1 hour | 26 | 12.3 | 4.8 | 22.6 | 3 |
| 6 hours | 25 | 11.7 | 2.2 | 15.3 | 0 |
| 24 hours | 26 | 11.1 | 2.6 | 13.0 | 0 |
| 72 hours | 25 | 10.8 | 1.8 | 12.1 | 0 |
| *Panel B. Second group* | | | | | |
| 1 hour | 22 | 12.4 | 3.5 | 26.1 | 3 |
| 6 hours | 23 | 11.1 | 0.9 | 13.6 | 2 |
| 24 hours | 23 | 10.6 | 0.9 | 12.8 | 0 |
| 72 hours | 23 | 10.6 | 0.9 | 12.7 | 0 |
| *Panel C. All pools* | | | | | |
| 1 hour | 48 | 12.3 | 3.6 | 25.0 | 6 |
| 6 hours | 48 | 11.5 | 1.0 | 14.4 | 2 |
| 24 hours | 49 | 10.9 | 1.0 | 13.2 | 0 |
| 72 hours | 48 | 10.8 | 1.0 | 12.4 | 0 |

![Figure 1](../figures/opening-liquidity.png)

**Figure 1.** Value of a deposit made at the opening of the pool as a share of the initial value, for the November sample. Each point is a pool and the horizontal bars are medians. The vertical axis is logarithmic.

Someone who simply kept half of the money in SOL and half in tokens would have been left with about 51 percent, that is with the SOL and almost nothing else. The provider of liquidity did worse, because the pool sells SOL and buys tokens during the whole fall. The fees did not come close to covering the difference.

The October recording gives the same picture on a larger number of pools (Table 2). From the fifth minute to the end of the first day the SOL balance falls to 6.6 percent of its value in the median later graduate and to 0.2 percent in the median coin completed at birth. It is higher at the end than at the beginning in 4.0 and 7.6 percent of cases.

**Table 2. Share of SOL left in the pool, October recording**

*Notes.* Ratio of the SOL balance of the pool at the second time to the balance at the first, in percent. All pools seen in the recording, including those created by coins completed in the creation block.

| Interval | Pools | Median | Mean | Above 100, % |
|:--|--:|--:|--:|--:|
| *Graduated later* | | | | |
| From 5 minutes after graduation, 1 hour later | 3,051 | 14.9 | 42.5 | 11.7 |
| From 5 minutes after graduation, 24 hours after graduation | 2,847 | 6.6 | 22.8 | 4.0 |
| From 1 hour after graduation, 1 hour later | 3,181 | 98.5 | 91.5 | 17.4 |
| From 1 hour after graduation, 24 hours after graduation | 2,978 | 81.2 | 72.0 | 9.2 |
| *Completed in the creation block* | | | | |
| From 5 minutes after graduation, 1 hour later | 4,739 | 0.4 | 32.9 | 21.8 |
| From 5 minutes after graduation, 24 hours after graduation | 4,478 | 0.2 | 12.9 | 7.6 |
| From 1 hour after graduation, 1 hour later | 5,063 | 100.0 | 92.7 | 18.4 |
| From 1 hour after graduation, 24 hours after graduation | 4,804 | 100.0 | 87.3 | 15.7 |

A provider who waits for one hour avoids most of the fall. In later graduates the median pool then loses only 1.5 percent in the following hour, but the volume and the fees are also much lower, and the share of pools that grow in the rest of the day is 9.2 percent.

## What we conclude

Providing liquidity to a coin that has just graduated is equivalent to buying the coin gradually while it falls. The fees are included in the calculation, and they do not compensate the value that leaves the pool. The absence of outside providers in all the pools that we examined is consistent with this result.

## What we do not know

The November sample is small and covers about a week. The two samples do not contain pools on other exchanges, where the provider can choose a price range and a higher fee. Study 11 looks at those.

## Data

[`10_opening_liquidity.csv`](../data/10_opening_liquidity.csv) contains the November pools, and the balances of the October pools are in [`04_graduates.csv.gz`](../data/04_graduates.csv.gz).
