# Fills that could not happen

## The error

A simulation contains a fill that could not happen when it buys or sells at a time or at a price that was not available to a real order. The prices of new coins change by large amounts within seconds, so that small differences in the time of execution produce large differences in the result.

## Buying before the others

The first purchase of a coin is often made by its creator, in the same transaction or in the same block as the creation. A program that reads the list of trades and buys at the first price takes the place of the creator. In the experiment of Table 1 an order filled before all the other buyers earns 8.2 percent on average after one hour, and one filled one block later loses 11.8 percent. The difference of 20 points is the value of a place that was not available to an outsider, as study 2 shows.

**Table 1. One strategy measured with different errors**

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

A related case occurs when two events have the same time. Blocks contain many trades, and a data source that gives only the second or the block does not say which came first. In an early version of our rules the purchase and the peak of the price were in the same block, and the program used the first as entry and the second as exit. We now place our order after all the recorded trades of the block in which it is executed, so that it never has priority over the others.

## Selling at a price that nobody received

If the position is sold at the highest price of the hour, the mean of the same purchases is 31.8 percent and 37.0 percent of them win. Nobody knows which price is the highest until the hour is over. The error usually enters in a less visible form, for example when a study reports the maximum multiple reached by each coin after a signal, or when a table of calls shows the peak that followed each call.

A stop order has the same problem on the other side. A stop at −20 percent does not return −20 percent. In the recording the price has often moved much further when the order can be executed, two blocks after the threshold is crossed. In the 18,419 coins where the two calculations differ, the average result of the position is −25.8 percent and not −20. On all coins the mean of the strategy with a stop changes from −7.0 to −8.8 percent when the fill is realistic.

Commissions and the impact of our own order on the price are a further source of false gains. Without them the mean of the example is −9.5 percent instead of −11.8. For a strategy that trades many times at a small average gain, this difference alone would change the sign of the result. The effect of our own order on the reserves is easy to forget at the time of the exit. Gafarov (2026) gives an example from the same platform, in which the mean return was positive when the exit was computed without the simulated purchase in the reserves and negative when the purchase was included. The full reference is in the paper.

## Buying on a curve that was already closed

The largest false gain of this research came from the price rules of study 3. A rule buys when the reserve of a coin passes a given level within a given time from its creation. In 5,093 coins of the recording the whole curve was bought in the creation block, so that the signal of every rule with a short time appeared when nothing was left to buy. The program did not check this and bought from the completed curve at its last price. It then sold in the pool, where the price in the first minutes was often several times higher. The best rule had a mean of 12,770 percent, and 360 rules had a t-statistic above 3 in both halves of the sample (Table 2). All of them bought in the first ten seconds of a coin. After the correction the number of entry signals went from 286,528 to 272,172, and the best rule has a mean of 2.2 percent with a t-statistic of 1.21.

**Table 2. The price rules of study 3, correct and with two errors of ours**

*Notes.* The same 5,400 rules on the same recording. In the second column the program could buy on a curve that was already completed. In the third a missing value was turned into zero and all the coins that never graduated were excluded.

|  | Correct | Purchases on a completed curve | Only coins that graduated |
|:--|--:|--:|--:|
| Rules with at least 100 trades in each half | 2,664 | 2,664 | 684 |
| Rules with a positive mean in both halves | 12 | 372 | 655 |
| Rules with a t-statistic above 3 in both halves | 0 | 360 | 594 |
| Mean return of all rules, first half, % | −8.9 | 609.8 | 44.7 |
| Mean return of all rules, second half, % | −9.6 | 315.8 | 44.3 |
| Best mean over the whole sample, % | 2.2 | 12,770.3 | 244.1 |
| Rank correlation of the means in the two halves | 0.84 | 0.88 | 0.93 |

The error was visible because the best rules were all of the same type and their gains were not credible. We opened single trades and compared the block of the purchase with the block in which the curve had been completed. The 2,124 rules that buy later changed by much smaller amounts, and the median of all the rules was −5.7 percent with the error and −7.4 percent without it. A summary that reported only the median would have looked normal.

## Prices that are not prices

In an analysis of October 2026 on graduated coins we computed the price of each trade as the change of the SOL balance of the wallet divided by the change of its tokens. In pools with only a few SOL left, the balance of the wallet also contains small refunds that the network pays when an account is closed. The refunds were larger than the trade, and coins without value appeared to be sold at ten times their price. One combination of entry and exit had a positive average for this reason alone. The data of that analysis have been replaced by the present recording, in which prices come from the balances of the pool, and the size of the error cannot be computed again.

## How to avoid it

The purchase has to be executed after the signal, with a delay that a real order would have, and against the state of the market at that later moment. The program has to verify that the market is still open. For every rule with a good result, some trades should be reconstructed by hand from the original records. A useful test is to run the simulation on a strategy whose result is known in advance. If a coin has no other trades, buying and selling must return exactly minus the commissions.
