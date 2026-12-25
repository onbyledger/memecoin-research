# Averages and percentages

## The error

The numbers in this file are correct. The error is in reading them. The returns of new coins have a very asymmetric distribution, with many large losses and a few gains of several hundred percent, and in this situation no single statistic describes a strategy. A high share of winning trades can go together with a negative average, and a positive average can go together with a loss in almost every trade.

## Winning often

Let $w$ be the share of winning trades, $g$ the average gain of the winners and $l$ the average loss of the others. The mean return is

$$
m=w\,g-(1-w)\,l \tag{1}
$$

and it is positive only if $w>l/(g+l)$. When $g$ is 20 percent and $l$ is 90 percent, the necessary share is 82 percent. Table 1 collects the results of this folder in which the share of successes is high and the total is negative or close to zero.

**Table 1. Results that win often and do not earn**

*Notes.* Second sample for the grids. The mean is after costs, except for the liquidity provider, whose result is before our costs.

| Study | Strategy | Unit | Won, % | Mean result |
|:--|:--|:--|:--|:--|
| 7 | Coins completed at birth, target of 20 percent, no stop | trades | 74.5 | −8.1 percent |
| 7 | Later graduates, target of 20 percent, no stop | trades | 70.7 | −7.9 percent |
| 4 | Coins completed at birth, from the first to the sixth minute | trades | 64.1 | −5.4 percent |
| 11 | Liquidity provider with the most wins, period 1 | positions | 93.2 | 0.02 percent of deposits |
| 12 | Grid with constant size, long | days | 54.6 | −64 dollars per day |
| 12 | Grid with doubled size, long | days | 63 | −170 dollars per day |

In all these cases the high share of successes is produced by the exit. A close target closes most trades with a small gain, and the few trades that never reach the target are held until they have lost almost everything. The same holds for a liquidity provider who closes the positions that gain and waits with the others, and for a grid that takes many small profits inside its range. The share of successes can be made as high as one wants by moving the target closer, and the average does not improve.

## A few large gains

The opposite case is a positive average that comes from very few trades. Among the 554 coins of Table 2 that graduated, the mean return is 311.5 percent and the median is −85.3 percent. The ten best coins provide 61 percent of the sum of the returns. Even in this sample, which is chosen for its success, 69 percent of the purchases lose money.

**Table 2. One strategy measured with different errors**

*Notes.* Purchase of 0.1 SOL one block after the creation and sale after one hour, standard coins with a clean window. The two rows with a stop sell as soon as the price is 20 percent below the purchase, or after one hour. Net returns in percent, standard errors in parentheses, clustered by hour.

| Calculation | Coins | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| Correct calculation | 59,627 | −11.8 (1.0) | −8.6 | 2.3 |
| *Error in the choice of the coins* | | | | |
| Only coins that later graduated | 554 | 311.5 (97.0) | −85.3 | 30.9 |
| Only coins still traded after five minutes | 29,023 | −11.5 (2.1) | −13.6 | 4.4 |
| *Error in the price of purchase* | | | | |
| Filled before all the other buyers | 59,627 | 8.2 (1.4) | −2.5 | 6.8 |
| No commissions and no price impact | 59,627 | −9.5 (1.1) | −6.3 | 5.9 |
| *Error in the price of sale* | | | | |
| Sold at the highest price of the hour | 59,627 | 31.8 (1.8) | −2.2 | 37.0 |
| Stop at −20 percent, filled two blocks later | 59,627 | −8.8 (0.8) | −8.5 | 2.6 |
| Stop at −20 percent, filled exactly at −20 | 59,627 | −7.0 (0.9) | −8.6 | 1.8 |
| *Two errors together* | | | | |
| Before all the others, only coins that graduated | 554 | 771.8 (138.2) | −71.4 | 34.7 |
| Highest price, only coins that graduated | 554 | 1,493.0 (139.0) | 862.6 | 100.0 |
| *Special-mode coins* | | | | |
| Correct price | 32,923 | −8.6 (1.6) | −71.1 | 27.7 |
| Price computed with the formula of standard coins | 32,923 | −5.4 (0.3) | −3.1 | 0.5 |

In August 2026 we tested a purchase at the close of a day with a rise of at least 30 percent, sold after three days, on small coins that were still traded at that time. The 151 trades had an average gain of about 22 percent and a median loss of about 17. Without the five best trades the average was about −4 percent. Those data no longer exist and the numbers cannot be checked. The average depended on five trades in coins that were in the list because they had grown, so that this error came together with the one of the [first file](01-conditioning-on-the-outcome.md). The sample of study 8, which has a shorter horizon and includes the coins that disappeared, has 1,213 trades and an average of −17.2 percent.

For this reason every table of the studies reports the median and the share of winning trades next to the mean, and the text gives the mean without the five best trades where the average is positive or where the sample is small.

## One average for two groups

The calls of study 9 have an average return of −56.9 percent. The number describes neither of the two groups that form the sample, since calls on old coins lost 85.7 percent and calls on recent coins gained 5.9 percent, with a standard error of 14.1. The same happens with the coins completed at birth and the coins that graduate later, which study 4 keeps apart because their prices follow different paths.

## Averages by position and by unit of money

An average in which each trade counts the same answers a different question from one in which each unit of money counts the same. In study 11 the good liquidity providers earned 0.42 percent of the deposit per position on a daily average, and 0.20 percent when the same positions are weighted by their size. With all sizes included the result is 0.00 percent. Providers lost more in their large positions than in the small ones, and an average that ignores the size hides it.

## Good predictions and bad trades

The model of study 14 orders the coins by their probability of graduation very well, with an area under the curve of 0.95. The coins that it places in the highest one percent lose 40 percent on average when they are bought. A measure of predictive accuracy does not contain the price, and a trade does.

## How to avoid it

A result should be described by the mean, the median, the share of winning trades, the average gain and loss, and the mean without the best trades. The unit of the average should be stated, and results in money should accompany results in percent. When a strategy wins very often, the first thing to look at is its worst trade.
