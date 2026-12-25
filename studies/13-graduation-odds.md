# Study 13. The odds of graduation and their price

## Question

The easiest signal on a launch platform is the progress of the curve. A coin that has collected 40 SOL is much closer to graduation than one that has collected 5, and the platform shows this progress to everyone. We ask whether the higher chance of graduation is worth the higher price.

The question is studied by Marino et al. (2026) on coins created in September 2025. They compute the probability of graduation for each level of the reserve and find that it is below the level needed to break even, in a calculation without fees that gives no value to the coins that fail. We repeat the comparison on our sample with the fees, the effect of our own order and the delay of the execution. The full reference is in the paper.

## Sample

Standard coins with a clean window of one hour that were not completed in the creation block. For each level of the reserve from 1 to 80 SOL we take all the coins that reach it within the hour. A coin that goes far is counted at every level that it crosses.

## Method

When a coin crosses a level for the first time we simulate a purchase two blocks later, about half a second, at the reserve found there. Coins whose curve is completed before our order arrives are left out and counted apart, because nobody could buy them. We then compare the share of coins that graduate within one hour with the break-even probability of equation (4) of the [common definitions](00-definitions.md), computed for each coin at the price actually paid and averaged. The comparison supposes that a coin that does not graduate returns to a reserve of zero. In practice a buyer can sell before, and study 3 measures what the different exits return.

## An example

At a reserve of 40 SOL the price is 5.4 times the first price of the curve. If the coin graduates, the price is 2.7 times the price paid. If it fails completely, the price is 18 percent of the price paid. A purchase that costs 1 becomes about 2.63 or 0.18 after fees. To have an average of 1 the first outcome must happen in 33.5 percent of cases. In the recording 26.1 percent of the coins that reach 40 SOL graduate, and the average reserve at which our order is executed is 43.6 SOL and not 40, which raises the necessary share to 38.4 percent.

## Results

Table 1 and Figure 1 give the results for each level. The share of coins that graduate rises from 1.6 percent for coins that reach 1 SOL to 82.3 percent for coins that reach 80. The break-even share rises too, and it is higher at every level that we examined. The smallest relative distance is at the end of the curve, where a coin at 80 SOL graduates 82 times out of 100 and should graduate 94 times.

**Table 1. Probability of graduation and break-even probability**

*Notes.* Standard coins with a clean window of one hour that reach each level of the reserve, without those whose curve was completed before the purchase could be executed. The purchase takes place two blocks after the level is reached. Probabilities in percent, standard errors in parentheses, clustered by hour.

| Reserve reached, SOL | Coins | Mean reserve paid, SOL | Graduated within one hour | Graduated during the recording | Break-even |
|:--|--:|--:|--:|--:|--:|
| 1 | 35,340 | 6.1 | 1.56 (0.07) | 1.79 | 3.96 |
| 3 | 25,644 | 8.2 | 2.14 (0.10) | 2.45 | 5.34 |
| 5 | 20,909 | 9.8 | 2.63 (0.13) | 2.98 | 6.40 |
| 12 | 10,735 | 16.1 | 5.11 (0.23) | 5.77 | 11.02 |
| 20 | 5,782 | 24.0 | 9.48 (0.40) | 10.64 | 17.66 |
| 30 | 3,260 | 33.9 | 16.78 (0.62) | 18.71 | 27.33 |
| 40 | 2,089 | 43.6 | 26.09 (0.92) | 28.91 | 38.39 |
| 50 | 1,411 | 53.4 | 38.34 (1.27) | 42.31 | 51.00 |
| 60 | 1,015 | 62.8 | 53.00 (1.52) | 57.04 | 64.68 |
| 70 | 804 | 71.4 | 66.17 (1.75) | 69.78 | 78.48 |
| 80 | 565 | 80.1 | 82.30 (1.76) | 84.25 | 93.66 |

Some coins graduate later than one hour after creation. In the recording 87 percent of the graduations that follow the creation block take place in the first hour and 94 percent in the first six hours. The table therefore also counts the coins that graduate at any time before the end of the recording. The shares rise by a few points, to 28.9 percent for coins that reach 40 SOL and to 84.2 for coins that reach 80, and remain below the break-even share at every level.

![Figure 1](../figures/graduation-odds.png)

**Figure 1.** Share of coins that graduate within one hour after they reach each level of the reserve, and share needed to break even at the price paid. Bars are 95 percent confidence intervals from standard errors clustered by hour.

At 80 SOL the possible gain is small, since the curve ends at 85, and the possible loss is almost the whole position. A share of successes of 82 percent looks very high, but a buyer at that level gains about 6.4 percent when the coin graduates and loses up to 93 percent when it does not.

## What we conclude

The progress of the curve predicts graduation well, and the price of the coin already contains more than this information. The price follows the reserve through a fixed formula, and the probability of graduation does not rise enough to pay for the higher price. This holds at all the levels that we examined.

## What we do not know

The levels are not independent of each other, because the same coins appear in several rows. The calculation concerns the average coin at each level. Study 14 adds other information about each coin.

## Data

[`13_levels.csv.gz`](../data/13_levels.csv.gz) contains one row for each coin and level, with the reserve at which the simulated order is executed.
