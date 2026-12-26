# Study 4. Buying after graduation

## Question

Only a few new coins complete the curve and move to an open pool. A buyer who waits for this event avoids all the coins that die on the curve. We measure what happens to a purchase made at different times after graduation.

## Sample

The recording contains the pools of 3,196 standard coins that graduated after the block of their creation and of 5,090 that were completed inside that block. The second group is larger than the first. In these coins the whole curve is bought in the block of the creation, and the public can trade only in the pool. We keep the two groups apart, because they behave differently. All coins with a pool seen in the recording are included, whatever happened to them later. Special-mode coins are left to the data file. When their pools appear in the recording they contain 0.09 SOL in the median case, less than the purchase that we simulate.

## Method

We simulate a purchase of 0.1 SOL at 1, 5, 10, 30 and 60 minutes after graduation and a sale 5 minutes, 1 hour or 6 hours later, or 24 hours after graduation. Prices follow the rule of the pool described in the [common definitions](00-definitions.md), with the effective reserve in place of the SOL balance, and the results include the effect of our own trades on the price. The fee depends on the market value of the coin and is between 1.25 and 0.30 percent on each side. When a coin is no longer traded, the last balance recorded is still valid, because the pool does not change without trades.

## An example

The coin with code G0044414 graduated and appeared in the recording 31 seconds later with 70.3 SOL in its pool. Five minutes after graduation its price was 0.97 times the opening price. One hour after graduation it was 0.112 times the opening price. A purchase at five minutes, sold one hour later, returned −87.7 percent. The largest fall between two consecutive blocks was 65 percent and happened 13 minutes after graduation. This coin is close to the median of its group.

## Results

Table 1 shows that every combination of entry and exit has a negative average in both groups. A purchase five minutes after graduation, kept for one hour, has a mean return of −43.6 percent (3.6) for later graduates and −51.3 percent (2.4) for coins completed in the creation block. The medians are −82.9 and −98.1 percent. About one purchase in nine is ahead in the first group and one in five in the second.

**Table 1. Buying after graduation**

*Notes.* Net return, in percent, of a purchase of 0.1 SOL at the given time after graduation, sold after 5 minutes, 1 hour or 6 hours, or 24 hours after graduation. Fees and price impact included. 3,051 and 4,739 coins for a purchase after 5 minutes held for one hour. Standard errors in parentheses, clustered by hour.

| Purchase after | 5 minutes | 1 hour | 6 hours | 24 hours |
|:--|--:|--:|--:|--:|
| *Panel A. Coins that graduated after the creation block, mean return* | | | | |
| 1 minute | −5.7 (1.6) | −37.1 (6.6) | −58.2 (4.2) | −68.4 (5.5) |
| 5 minutes | −20.6 (1.5) | −43.6 (3.6) | −58.8 (3.3) | −67.2 (3.3) |
| 10 minutes | −9.8 (0.8) | −22.9 (2.4) | −36.2 (2.6) | −43.2 (2.8) |
| 30 minutes | −3.5 (0.4) | −10.3 (1.3) | −22.2 (1.7) | −28.1 (1.6) |
| 1 hour | −3.3 (0.3) | −7.5 (0.8) | −16.8 (1.0) | −21.8 (1.4) |
| *Coins that graduated after the creation block, median return* | | | | |
| 1 minute | −12.6 | −89.6 | −92.3 | −93.5 |
| 5 minutes | −28.5 | −82.9 | −88.8 | −91.7 |
| 10 minutes | −3.6 | −32.4 | −57.3 | −68.5 |
| 30 minutes | −2.5 | −4.2 | −10.8 | −16.5 |
| 1 hour | −2.5 | −2.9 | −5.0 | −8.4 |
| *Panel B. Coins completed in the creation block, mean return* | | | | |
| 1 minute | −5.9 (1.2) | −45.7 (3.0) | −77.6 (2.1) | −77.2 (4.7) |
| 5 minutes | −17.4 (1.5) | −51.3 (2.4) | −77.2 (1.3) | −78.8 (2.8) |
| 10 minutes | −11.3 (0.7) | −35.4 (1.3) | −52.6 (1.2) | −53.0 (2.7) |
| 30 minutes | −3.1 (0.3) | −15.3 (0.7) | −21.3 (1.1) | −21.9 (2.5) |
| 1 hour | −3.0 (0.2) | −8.2 (0.5) | −10.4 (0.9) | −11.8 (1.8) |
| *Coins completed in the creation block, median return* | | | | |
| 1 minute | 9.7 | −99.4 | −99.4 | −99.5 |
| 5 minutes | −0.1 | −98.1 | −99.4 | −99.5 |
| 10 minutes | −1.8 | −33.9 | −97.9 | −98.3 |
| 30 minutes | −2.5 | −2.5 | −2.5 | −2.5 |
| 1 hour | −2.5 | −2.5 | −2.5 | −2.5 |

For purchases in the first five minutes that are held for an hour or more, the mean is higher than the median because a small number of coins keep rising. These coins do not compensate for the others. The only positive median belongs to coins completed in the creation block that are bought after one minute and sold five minutes later. In this case 69 percent of the trades are ahead, the median is 9.7 percent and the mean is −5.9 percent.

Waiting longer reduces the average loss, since most of the coins that will collapse have collapsed already, but the return remains negative after one hour of waiting. For coins completed in the creation block the median return of a purchase made after thirty minutes is −2.5 percent. This is the cost of entering and leaving a pool in which nobody trades any more.

Table 2 and Figure 1 describe the path of the price. For later graduates the median price stays close to the opening price for five minutes. It is 41 percent of the opening price after ten minutes and 7.5 percent after one hour. The purchases of the platform end about 344 seconds after graduation in the median coin of this group, shortly before the fall. We cannot say how much of the fall depends on their end. In the coins completed in the creation block the purchases of the first second do not stop at the end of the curve. Among the 882 of these coins whose pool appears in the recording within one second, the pool already contains 227 SOL in the median case and the price is 8.2 times the opening price. An outsider therefore cannot take part in most of the rise. After five minutes the median of the whole group is 9.2 times the opening price. After fifteen minutes it is 2.7 times, and after one hour it is 4.5 percent of the opening price, a value that a pool of this type reaches when almost all the tokens have been sold back to it.

**Table 2. Price after graduation relative to the opening of the pool**

*Notes.* The opening price is the one at which the platform creates the pool, an effective reserve of 84.99 SOL against 206.9 million tokens. 3,196 coins that graduated after the creation block and 5,090 completed in the creation block, whose pool was seen in the recording.

| Time after graduation | Later graduates, median | Above opening, % | Same block, median | Above opening, % |
|:--|--:|--:|--:|--:|
| 1 minute | 1.022 | 52.7 | 8.290 | 95.6 |
| 5 minutes | 0.940 | 46.1 | 9.204 | 91.6 |
| 10 minutes | 0.409 | 31.8 | 9.123 | 70.3 |
| 15 minutes | 0.194 | 24.8 | 2.654 | 56.3 |
| 1 hour | 0.075 | 12.6 | 0.045 | 24.6 |
| 6 hours | 0.063 | 6.4 | 0.044 | 13.5 |
| 24 hours | 0.059 | 4.1 | 0.044 | 8.8 |

![Figure 1](../figures/after-graduation.png)

**Figure 1.** Median price after graduation, as a multiple of the price at which the platform opens the pool. Both axes are logarithmic.

## What we conclude

Graduation is a good result for the wallets that bought on the curve and a poor starting point for new buyers. The opening price of the pool is 14.7 times the first price of the curve, and all the tokens sold on the curve are held by wallets that paid less. In this sample their sales exceed the new demand within minutes in most coins. The rise that is visible in the first minutes in the second group would be profitable only for a buyer able to leave before the fall, and study 7 shows that the fall usually arrives in one block.

## What we do not know

The first seconds of each pool are missing from the recording, for a median of 31 seconds among later graduates, so we cannot measure a purchase made at the opening. The sample covers two weeks. A coin with a long and successful life contributes one observation here, and its later years are outside the window of 24 hours. The question of how many coins survive for months is not addressed.

## Data

[`04_graduates.csv.gz`](../data/04_graduates.csv.gz) contains one row for each graduated coin, with prices relative to the opening and all the simulated returns.
