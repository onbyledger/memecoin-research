# Study 8. Buying after a jump

## Question

A sharp rise attracts attention, and lists of the coins with the largest daily gains are among the pages that traders visit most. We ask what a buyer earns who enters after the rise.

## Samples

The first sample contains pools of the October recording that hold at least 20 SOL and are at least one hour old. We take the first time that the price exceeds the lowest price of the previous hour by 30 percent, which happens in 1,178 coins. Prices follow the rule of the pool given in the [common definitions](00-definitions.md).

The second sample contains six large memecoins with a long price history on a centralised exchange, from January 2021, or from the first listing, to November 2026. The event is a day with a closing price at least 30 percent above the previous one. There are 37 such days. These six coins were selected because they are large today. A coin that had the same jumps and later disappeared is not in the sample, and the results are therefore biased upwards by an amount that we cannot measure.

## Method

In the first sample we buy 0.1 SOL at the first state of the pool one minute after the signal and sell after one hour, after six hours, or 24 hours after graduation, with the usual costs. In the second we buy at the close of the day of the jump and sell after one, three or seven days, with a cost of 0.1 percent on each side. We also report the mean without the five best trades, because in both samples a few large gains have a strong influence on the average.

## An example

In the second sample one event is a day with a gain of 392 percent, the largest of all. A purchase at that closing price returned 25.5 percent after one day, 1.2 percent after three days and 44.7 percent after seven. Another event is a day with a gain of 100 percent, and the same purchase returned −31.8 percent after seven days. Two events of similar appearance had opposite outcomes, which is why the averages have large standard errors.

## Results

In the recent coins the purchase after a jump loses on average 17.0 percent (2.2) in one hour and 38.0 percent in six (Table 1). The median loss after one hour is 25.3 percent, and 26.8 percent of the trades are ahead. Without the best five the mean falls to −19.9 percent.

**Table 1. Buying after a jump of 30 percent**

*Notes.* Pools with at least 20 SOL and at least one hour after graduation. Purchase one minute after the price first exceeds the lowest price of the last hour by 30 percent. One trade per coin. Net returns in percent, standard errors in parentheses, clustered by hour.

| Sale after | Trades | Mean | Median | Won, % | Mean without the best five |
|:--|--:|--:|--:|--:|--:|
| *All coins* | | | | | |
| 1 hour | 1,172 | −17.0 (2.2) | −25.3 | 26.8 | −19.9 |
| 6 hours | 1,150 | −38.0 (2.7) | −61.7 | 16.2 | −42.1 |
| To 24 hours after graduation | 1,095 | −42.3 (5.6) | −78.8 | 12.0 | −53.3 |
| *Graduated later* | | | | | |
| 1 hour | 964 | −12.7 (2.3) | −23.8 | 26.5 | −15.6 |
| 6 hours | 950 | −35.1 (2.9) | −56.1 | 15.9 | −39.3 |
| To 24 hours after graduation | 897 | −44.2 (4.3) | −73.2 | 12.8 | −51.5 |
| *Completed in the creation block* | | | | | |
| 1 hour | 207 | −36.9 (6.2) | −82.4 | 28.5 | −46.7 |
| 6 hours | 199 | −51.8 (8.4) | −98.7 | 17.6 | −65.7 |
| To 24 hours after graduation | 197 | −33.6 (23.8) | −98.8 | 8.1 | −81.0 |

![Figure 1](../figures/after-a-jump.png)

**Figure 1.** Distribution of the net return one hour after a jump of 30 percent, for coins of the October recording with at least 20 SOL in the pool.

Figure 1 shows the distribution. Many coins lose almost everything within the hour, while a small group doubles or more. An analysis that we made in August 2026 had given a different result. It used the daily prices of small coins that were still traded at that time, bought at the close of a day with a rise of at least 30 percent and sold after three days. Its 151 trades had a positive average of about 22 percent, which came entirely from the five best. Coins that had disappeared were not in the list, and this omission raises the average. The data are no longer available, so these numbers are taken from our notes and cannot be recomputed. The present sample has a shorter horizon, is eight times larger and includes the coins that disappeared.

In the six large memecoins the average after a jump is positive (Table 2). It is 24.4 percent after three days and 41.2 percent after seven, while on an ordinary day the same coins returned 1.2 percent over the following seven days. The median is 14.7 percent. The jumps are concentrated in a few periods. The 37 events fall in 19 different weeks, and 12 of them are in March 2024. When we resample by week instead of by event, the standard error of the seven-day mean rises from 12.2 to 19.0 percent. Without the best five events the mean is 18.0 percent.

**Table 2. Six large memecoins after a day of +30 percent**

*Notes.* Daily closing prices, purchase at the close of a day with a gain of at least 30 percent, sale after 1, 3 or 7 days, cost of 0.1 percent per side. The six coins were chosen because they are large today. Returns in percent, simple standard errors in parentheses, which do not account for the fact that jumps occur on the same days in several coins.

| Sale after | Events | Mean | Median | Won, % | Mean without the best five |
|:--|--:|--:|--:|--:|--:|
| *2021 to 2026* | | | | | |
| 1 day | 37 | 5.4 (4.0) | −1.0 | 43.2 | −1.9 |
| 3 days | 37 | 24.4 (9.1) | 4.8 | 64.9 | 8.8 |
| 7 days | 37 | 41.2 (12.2) | 14.7 | 59.5 | 18.0 |
| *2021* | | | | | |
| 1 day | 12 | 7.7 (9.9) | −6.5 | 41.7 | −13.0 |
| 3 days | 12 | 36.7 (24.6) | 0.8 | 58.3 | −7.2 |
| 7 days | 12 | 41.4 (23.1) | 17.7 | 58.3 | −9.0 |
| *2022 to 2026* | | | | | |
| 1 day | 25 | 4.4 (3.6) | −0.6 | 44.0 | −3.0 |
| 3 days | 25 | 18.5 (6.9) | 16.5 | 68.0 | 5.1 |
| 7 days | 25 | 41.1 (14.6) | 14.7 | 60.0 | 10.3 |

## What we conclude

Among recent coins, a jump gives no advantage to the buyer. For later graduates the average loss in one hour is 12.7 percent after a jump, against 7.5 percent for a purchase made in every coin one hour after graduation (study 4). The comparison is not exact, because the second group contains many pools in which nobody trades any more and the loss is only the cost of trading. The result is negative for the three holding times that we tried. Among six coins that are known to have survived and grown, the days that follow a large jump have a positive average with a large uncertainty. Among our tests of purchases open to anyone, this is the only one with a mean more than two standard errors above zero. It rests on a small number of episodes in coins chosen with hindsight, and we do not consider it as evidence of a usable strategy. A fair test would need the list of all coins that were large at each date in the past, including those that later failed.

## What we do not know

We do not have that list. We also do not know how the result for the large coins depends on the general rise of the crypto market during the episodes in which the jumps are concentrated.

## Data

[`08_jumps.csv`](../data/08_jumps.csv) contains the trades in recent coins and [`08_large_coin_jumps.csv`](../data/08_large_coin_jumps.csv) the 37 events in the large ones, without the name of the coin.
