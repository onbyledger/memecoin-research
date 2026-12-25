# Study 4. Buying after graduation

## Question

Only a few new coins complete the curve and move to an open pool. A buyer who waits for this event avoids all the coins that die on the curve. We measure what happens to a purchase made at different times after graduation.

## Sample

The recording contains the pools of 3,196 standard coins that graduated after the block of their creation and of 5,090 that were completed inside that block. The second group is larger than the first. In these coins the whole curve is bought in the block of the creation, and the public can trade only in the pool. We keep the two groups apart, because they behave differently, and leave special-mode coins to the data file. All coins with a pool seen in the recording are included, whatever happened to them later.

## Method

We simulate a purchase of 0.1 SOL at 1, 5, 10, 30 and 60 minutes after graduation and a sale 5 minutes, 1 hour or 6 hours later, or 24 hours after graduation. Prices are computed from the balances of the pool. If the pool holds $s$ SOL and $b$ tokens, a net amount $n$ buys $bn/(s+n)$ tokens, and the sale of $a$ tokens in a pool with balances $s'$ and $b'$ returns $s'a/(b'+a)$ before the fee. The fee depends on the market value of the coin and is between 1.25 and 0.30 percent on each side. When a coin is no longer traded, the last balance recorded is still valid, because the pool does not change without trades.

## An example

The coin with code G0044414 graduated and appeared in the recording 31 seconds later with 70.3 SOL in its pool. Five minutes after graduation its price was 0.77 times the opening price. One hour after graduation it was 0.043 times the opening price. A purchase at five minutes, sold one hour later, returned −93.7 percent. The largest fall between two consecutive blocks was 70 percent and happened 13 minutes after graduation. This coin is close to the median of its group.

## Results

Table 1 shows that every combination of entry and exit has a negative average in both groups. A purchase five minutes after graduation, kept for one hour, has a mean return of −45.5 percent (4.8) for later graduates and −51.1 percent (3.0) for coins completed in the creation block. The medians are −94.1 and −99.9 percent. About one purchase in nine is ahead in the first group and one in five in the second.

**Table 1. Buying after graduation**

*Notes.* Net return, in percent, of a purchase of 0.1 SOL at the given time after graduation, sold after 5 minutes, 1 hour or 6 hours, or 24 hours after graduation. Fees and price impact included. 3,051 and 4,739 coins for a purchase after 5 minutes held for one hour. Standard errors in parentheses, clustered by hour.

| Purchase after | 5 minutes | 1 hour | 6 hours | 24 hours |
|:--|--:|--:|--:|--:|
| *Panel A. Coins that graduated after the creation block, mean return* | | | | |
| 1 minute | −3.5 (1.9) | −34.2 (8.6) | −57.9 (5.4) | −70.0 (6.9) |
| 5 minutes | −21.6 (1.8) | −45.5 (4.8) | −61.9 (4.4) | −72.1 (4.0) |
| 10 minutes | −14.7 (0.9) | −29.2 (3.1) | −43.6 (4.1) | −52.7 (3.6) |
| 30 minutes | −8.5 (0.5) | −16.6 (1.8) | −31.3 (2.4) | −39.3 (2.0) |
| 1 hour | −8.7 (0.4) | −13.9 (1.1) | −26.2 (1.3) | −33.0 (1.9) |
| *Coins that graduated after the creation block, median return* | | | | |
| 1 minute | −14.0 | −96.4 | −98.0 | −98.6 |
| 5 minutes | −35.0 | −94.1 | −97.0 | −98.1 |
| 10 minutes | −14.8 | −52.4 | −76.3 | −87.6 |
| 30 minutes | −10.6 | −19.1 | −30.8 | −42.3 |
| 1 hour | −9.7 | −15.3 | −20.6 | −29.4 |
| *Panel B. Coins completed in the creation block, mean return* | | | | |
| 1 minute | −5.4 (1.4) | −44.7 (3.3) | −78.4 (2.3) | −77.4 (5.3) |
| 5 minutes | −16.8 (1.9) | −51.1 (3.0) | −78.9 (1.4) | −80.1 (3.1) |
| 10 minutes | −18.8 (0.7) | −43.2 (1.4) | −61.1 (1.2) | −60.9 (2.9) |
| 30 minutes | −20.7 (1.0) | −34.2 (0.7) | −40.5 (1.2) | −40.0 (2.8) |
| 1 hour | −25.7 (0.3) | −31.1 (0.5) | −33.5 (0.9) | −33.6 (1.9) |
| *Coins completed in the creation block, median return* | | | | |
| 1 minute | 10.3 | −100.0 | −100.0 | −100.0 |
| 5 minutes | −0.9 | −99.9 | −100.0 | −100.0 |
| 10 minutes | −2.4 | −81.1 | −99.9 | −100.0 |
| 30 minutes | −22.5 | −38.5 | −41.4 | −43.4 |
| 1 hour | −32.0 | −36.4 | −38.4 | −40.2 |

The means are higher than the medians because a small number of coins keep rising. These coins do not compensate for the others. Waiting longer reduces the average loss, since the coins that will collapse have in part collapsed already, but the return remains negative after one hour of waiting.

Table 2 and Figure 1 describe the path of the price. For later graduates the median price is already below the opening price after one minute, and it is 1.9 percent of the opening price after one hour. For coins completed in the creation block the price first rises. After five minutes the median is 8.6 times the opening price. After fifteen minutes it is 2.3 times, and after one hour it is close to zero.

**Table 2. Price after graduation relative to the opening of the pool**

*Notes.* The opening price is the one at which the platform creates the pool, 84.99 SOL against 206.9 million tokens. 3,196 coins that graduated after the creation block and 5,090 completed in the creation block, whose pool was seen in the recording.

| Time after graduation | Later graduates, median | Above opening, % | Same block, median | Above opening, % |
|:--|--:|--:|--:|--:|
| 1 minute | 0.815 | 27.0 | 7.700 | 90.1 |
| 5 minutes | 0.747 | 32.2 | 8.579 | 88.3 |
| 10 minutes | 0.291 | 27.0 | 8.499 | 69.7 |
| 15 minutes | 0.107 | 20.4 | 2.319 | 55.8 |
| 1 hour | 0.019 | 10.6 | 0.001 | 24.4 |
| 6 hours | 0.012 | 5.5 | 0.001 | 13.3 |
| 24 hours | 0.009 | 3.7 | 0.001 | 8.6 |

![Figure 1](../figures/after-graduation.png)

**Figure 1.** Median price after graduation, as a multiple of the price at which the platform opens the pool. Both axes are logarithmic.

## What we conclude

Graduation is a good result for the wallets that bought on the curve and a poor starting point for new buyers. The opening price of the pool is 14.7 times the first price of the curve, and all the tokens sold on the curve are held by wallets that paid less. In this sample their sales exceed the new demand within minutes in most coins. The rise that is visible in the first minutes in the second group would be profitable only for a buyer able to leave before the fall, and study 7 shows that the fall usually arrives in one block.

## What we do not know

The first seconds of each pool are missing from the recording, for a median of 31 seconds among later graduates, so we cannot measure a purchase made at the opening. The sample covers two weeks. A coin with a long and successful life contributes one observation here, and its later years are outside the window of 24 hours. The question of how many coins survive for months is not addressed.

## Data

[`04_graduates.csv.gz`](../data/04_graduates.csv.gz) contains one row for each graduated coin, with prices relative to the opening and all the simulated returns.
