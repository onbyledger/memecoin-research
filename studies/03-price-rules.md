# Study 3. Price rules during the launch phase

## Question

Many traders buy a new coin when it reaches a certain size, on the idea that a coin that has attracted money will attract more. We test whether any simple rule of this kind, based on the reserve, the age of the coin and the number of buyers, has a positive average result.

## Sample

Standard coins created between 2 and 16 October 2026, each used as long as its window is clean for the maximum holding time of the rule. The rules generated 272,172 different entry signals and 9,798,192 simulated trades. One coin can appear in many rules, so the rules are not independent of each other.

## Method

A rule buys the first time that the reserve of a coin reaches a level, given the age of the coin at that moment and the number of different wallets that have bought until then. We declared 10 levels, from 1 to 60 SOL, 5 age groups, from less than 10 seconds to between 30 and 60 minutes, and 3 minimum numbers of buyers. The exit is the first of three events: a target gain (25, 50 or 100 percent, or none), a stop loss (20 or 40 percent, or none), and a maximum time (1, 5 or 30 minutes). The combinations are $10\times5\times3\times4\times3\times3=5400$ and were written down before the calculation. A rule is evaluated only if it has at least 100 trades in each half of the sample.

Orders are not executed at the price of the signal. The purchase is filled at the state of the curve two blocks after the signal, about half a second, and the sale two blocks after the exit condition is met. This matters because prices move by tens of percent between blocks, and a stop at −20 percent is often filled much lower. If the curve is completed before our order arrives, the trade does not take place. If the coin graduates while the position is open, the position is closed in the pool at the first price recorded there.

For a rule with $n$ trades, mean $m$ and standard deviation $s$, the t-statistic is $m\sqrt{n}/s$. It treats the trades as independent, and since many of them happen in the same hours the true uncertainty is larger.

## An example

The best rule of the first half buys coins that are between 5 and 30 minutes old when the reserve reaches 45 SOL and that have had at least 100 buyers, with a target of +100 percent, a stop of −20 percent and a maximum of 5 minutes. In the first half it made 152 trades with a mean of 3.32 percent and a standard deviation of 49.2 percent, so that its t-statistic is $0.0332\times\sqrt{ 152 }/0.492=0.83$. In the second half the same rule made 242 trades with a mean of −2.65 percent. It won 27 percent of the trades in the first half and 29 percent in the second. The change is in the size of the gains and losses, which a statistic based on a hundred and fifty trades cannot establish.

## Results

Table 1 summarises the test. Of 2,664 rules with enough trades, 97 have a positive mean in the first half and 31 in the second, and only 12 in both. If the rules had no expected gain or loss, about half of them would be positive in each half. No rule reaches a t-statistic of 2 in either half. In contrast, 1,251 rules have a t-statistic below −3 in both halves. The average rule loses 8.9 percent per trade in the first half and 9.6 percent in the second.

**Table 1. Price rules during the launch phase**

*Notes.* Each rule combines a reserve level, an age of the coin, a minimum number of buyers, a target, a stop and a maximum holding time. Returns are net of fees and price impact. The t-statistics treat trades as independent, which makes them too large in absolute value.

|  | Value |
|:--|--:|
| Rules declared | 5,400 |
| Rules with at least 100 trades in each half | 2,664 |
| Simulated trades in these rules | 9,733,788 |
| Positive mean in the first half | 97 |
| Positive mean in the second half | 31 |
| Positive mean in both halves | 12 |
| t-statistic above 2 in either half | 0 |
| t-statistic below −3 in both halves | 1,251 |
| Average of the means, first half, % | −8.9 |
| Average of the means, second half, % | −9.6 |
| Best mean over the whole period, % | 2.15 |
| Its t-statistic | 1.21 |
| Rank correlation of the means between halves | 0.84 |

![Figure 1](../figures/price-rules.png)

**Figure 1.** Mean net return of each price rule in the first and in the second half of the sample. Each point is one of the 2,664 rules with at least 100 trades in each half. The dashed line marks equal returns. 26 rules with a mean below −45 percent in one of the halves are outside the area shown.

Figure 1 shows that the results of a rule are similar in the two halves, with a rank correlation of 0.84. The rules are therefore not random. They differ in how much they lose, and this difference is stable. The upper limit of the cloud is close to zero.

Table 2 follows the ten best rules of the first half into the second. All ten become negative. The best rule over the whole period buys at 60 SOL in coins between 5 and 30 minutes old with a target of +25 percent and a stop of −40 percent. It has a mean of 2.15 percent over 351 trades and a t-statistic of 1.21, which would not be remarkable for a single rule and is what one expects from the best of several thousand.

**Table 2. The ten best rules of the first half and their result in the second**

*Notes.* The first part of the rule describes the entry: the reserve reached, the age of the coin at that moment and the minimum number of buyers. The second part describes the exit. Mean net return in percent, t-statistic in parentheses.

| Rule | Trades | First half | Trades | Second half |
|:--|--:|--:|--:|--:|
| 45 SOL, 5 to 30 min, 100 buyers; target +100%, stop −20%, 5 min | 152 | 3.3 (0.83) | 242 | −2.6 (−1.04) |
| 45 SOL, 10 to 60 s, any buyers; target +100%, stop −20%, 1 min | 294 | 2.5 (0.84) | 434 | −6.1 (−2.53) |
| 45 SOL, 10 to 60 s, 20 buyers; target +100%, stop −20%, 1 min | 289 | 2.4 (0.80) | 408 | −5.0 (−2.00) |
| 2 SOL, 5 to 30 min, any buyers; target +25%, stop −20%, 5 min | 133 | 2.4 (1.02) | 194 | −0.5 (−0.37) |
| 2 SOL, 5 to 30 min, any buyers; target +25%, no stop, 5 min | 133 | 2.4 (0.98) | 194 | −0.2 (−0.18) |
| 2 SOL, 5 to 30 min, any buyers; target +25%, stop −40%, 5 min | 133 | 2.3 (0.97) | 194 | −0.2 (−0.18) |
| 60 SOL, 10 to 60 s, 20 buyers; target +25%, stop −20%, 5 min | 137 | 2.1 (0.68) | 161 | −1.6 (−0.65) |
| 45 SOL, 5 to 30 min, 100 buyers; target +100%, stop −20%, 30 min | 152 | 2.1 (0.49) | 242 | −4.7 (−1.60) |
| 45 SOL, 10 to 60 s, any buyers; target +50%, stop −20%, 1 min | 294 | 2.1 (0.85) | 434 | −6.3 (−3.03) |
| 45 SOL, 10 to 60 s, 20 buyers; target +50%, stop −20%, 1 min | 289 | 2.0 (0.80) | 408 | −5.7 (−2.72) |

Table 3 shows the simplest version, a purchase at a given level and a sale after five minutes. The losses tend to be larger for coins that reach a level quickly and, up to about 20 SOL, for higher levels. A coin that collects 20 SOL in its first ten seconds loses 23.6 percent on average in the next five minutes.

**Table 3. Return after five minutes by reserve level and age of the coin**

*Notes.* Purchase two blocks after the reserve first reaches the level, sale after five minutes, no target and no stop, any number of buyers, both halves. Mean net return in percent, number of trades in brackets. Entries in coins older than 30 minutes are too few to be reported.

| Reserve reached, SOL | Up to 10 seconds | 10 to 60 seconds | 1 to 5 minutes | 5 to 30 minutes |
|:--|--:|--:|--:|--:|
| 1 | −12.8 [54,275] | −7.4 [2,498] | −3.0 [872] | −0.8 [294] |
| 2 | −15.0 [43,032] | −9.1 [3,090] | −5.0 [1,187] | −2.5 [327] |
| 3 | −16.6 [36,945] | −11.5 [3,180] | −8.8 [1,539] | −3.7 [394] |
| 5 | −18.8 [29,254] | −14.9 [2,848] | −12.0 [1,609] | −9.1 [497] |
| 8 | −21.1 [21,155] | −17.2 [2,513] | −14.4 [1,579] | −13.8 [496] |
| 12 | −22.9 [12,971] | −17.6 [2,595] | −18.4 [1,460] | −13.4 [407] |
| 20 | −23.6 [5,018] | −19.7 [2,398] | −14.4 [1,469] | −13.8 [373] |
| 30 | −19.1 [1,810] | −23.5 [1,665] | −16.3 [1,251] | −10.7 [415] |
| 45 | −18.0 [584] | −22.1 [728] | −18.4 [883] | −10.1 [419] |
| 60 | −19.6 [256] | −22.7 [315] | −22.8 [589] | −14.5 [364] |

Table 4 gives the averages by parameter. The average loss is smaller for short holding times. Tight targets raise the share of winning trades without changing the sign of the mean. A larger number of buyers at the time of entry does not help.

**Table 4. Average result by parameter**

*Notes.* Averages over the rules with at least 100 trades in each half. Mean net return and share of winning trades in percent.

| Parameter | Rules | Mean return | Trades won | Positive in both halves |
|:--|--:|--:|--:|--:|
| *Target* | | | | |
| +25% | 666 | −5.4 | 43.5 | 10 |
| +50% | 666 | −7.3 | 33.6 | 2 |
| +100% | 666 | −9.6 | 26.3 | 0 |
| none | 666 | −14.8 | 20.7 | 0 |
| *Stop* | | | | |
| −20% | 888 | −7.0 | 26.5 | 1 |
| −40% | 888 | −9.4 | 32.3 | 8 |
| none | 888 | −11.4 | 34.3 | 3 |
| *Maximum holding time* | | | | |
| 1 minute | 888 | −5.3 | 36.2 | 1 |
| 5 minutes | 888 | −9.2 | 30.7 | 3 |
| 30 minutes | 888 | −13.4 | 26.2 | 8 |
| *Minimum number of buyers* | | | | |
| any | 1,440 | −9.1 | 28.8 | 8 |
| 20 | 900 | −10.0 | 32.4 | 1 |
| 100 | 324 | −8.1 | 37.2 | 3 |

## What we conclude

Within this family of rules there is no entry based on size, age and number of buyers that produces a reliable positive result after costs. The conclusion does not depend on a borderline statistical test, because most rules lose by a wide margin in both halves. The 12 rules with a positive mean in both have at most a t-statistic of 1.21 over the whole period.

An earlier version of this study, made at the beginning of October 2026 on 5,088 rules, reached the same conclusion. Its data no longer exist and we do not use its numbers. The first two runs of the present version contained errors that made hundreds of rules look very profitable. They are described in the folder on [mistakes](../mistakes/02-fills-that-could-not-happen.md).

## What we do not know

The rules use only quantities computed from trades. They do not use the text or images of a coin, activity on social networks, or the history of the wallets that bought, which studies 5, 6 and 14 consider in part. We tested one position size. A larger position would have a larger price impact, and a smaller one would leave the percentage costs almost unchanged. Two weeks of data can hide regimes in which some rules work, and we can only say that none has a reliable positive result in the two halves of this sample.

## Data

[`03_price_rules.csv.gz`](../data/03_price_rules.csv.gz) contains the 5,400 rules with the number of trades, the mean, the standard deviation and the share of winning trades in each half.
