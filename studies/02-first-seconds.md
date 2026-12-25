# Study 2. The first seconds of a coin and the first place

## Question

A common belief is that a buyer of new coins loses because of being slow, and that a faster program would earn money. We measure what a small purchase returns as a function of the delay between the creation of the coin and the order, and we look at who holds the first place.

## Sample

The returns use all standard coins created between 2 and 16 October 2026 with a clean first hour, which are 60,872. The curve of 1,174 of them was completed inside the creation block, so nobody else could buy on it. A purchase one block after the creation can be simulated in 59,627 coins. The position inside the block was measured on a separate sample of 2,746 coins created on 18 and 19 August 2026, for which we downloaded the complete blocks from a public node.

## Method

For every coin we simulate a purchase of 0.1 SOL executed after the last recorded trade of a given block, from the creation block itself (delay 0) to 250 blocks later, about one minute. The position is sold after one minute, five minutes, thirty minutes or one hour from the creation, with the formula of the [common definitions](00-definitions.md). There is no selection. Coins without buyers, coins that collapsed and coins that graduated are all included with their weight.

We add one case that no outsider could obtain, a purchase at a reserve of zero, before every other wallet. It measures how much the first place is worth. The later trades are kept as they were recorded, which is an assumption, since other traders could have behaved differently after our purchase.

## An example

The coin with code C0056676 in the data file had a reserve of 5.02 SOL one block after its creation. A purchase of 0.1 SOL leaves 0.0988 SOL after the fee and buys 2.585 million tokens, from equation (2) of the definitions. During the hour the reserve rose to 73.4 SOL and then fell. After one hour it was 0.90 SOL. Equation (3) gives a net return of −24.0 percent. The coin multiplied its price by 8.7 after our purchase and still produced a loss for a buyer who kept it for the hour.

## Results

Table 1 gives the results for all delays and all times of sale. No combination has a positive average. A purchase one block after the creation returns −4.0 percent after one minute and −11.8 percent after one hour, and only 2.3 percent of the positions held for an hour are ahead. The median loss after an hour is 8.6 percent.

**Table 1. Return of a purchase in the first seconds**

*Notes.* Net return, in percent, of a simulated purchase of 0.1 SOL in every standard coin with a clean first hour, by number of blocks between the creation and the order (one block is about 0.25 seconds) and by time of sale after the creation. "Before everyone" is a purchase at a reserve of zero, which was not available to an outsider. 59,627 coins at a delay of one block. Standard errors in parentheses, clustered by hour.

| Delay in blocks | 1 minute | 5 minutes | 30 minutes | 1 hour |
|:--|--:|--:|--:|--:|
| *Panel A. Mean return* | | | | |
| Before everyone | 21.7 (0.6) | 16.2 (0.6) | 9.0 (0.9) | 8.2 (1.4) |
| 0 | −2.9 (0.2) | −6.1 (0.3) | −10.9 (0.4) | −10.9 (1.0) |
| 1 | −4.0 (0.2) | −7.2 (0.3) | −11.8 (0.4) | −11.8 (1.0) |
| 2 | −4.0 (0.2) | −7.2 (0.3) | −11.7 (0.4) | −11.8 (1.0) |
| 5 | −3.9 (0.2) | −7.0 (0.3) | −11.5 (0.4) | −11.6 (1.0) |
| 10 | −3.7 (0.2) | −6.8 (0.3) | −11.2 (0.4) | −11.3 (0.9) |
| 25 | −3.5 (0.2) | −6.5 (0.3) | −10.6 (0.4) | −10.5 (1.0) |
| 50 | −3.5 (0.2) | −6.4 (0.2) | −10.2 (0.4) | −10.2 (1.0) |
| 100 | −3.2 (0.1) | −5.9 (0.2) | −9.3 (0.4) | −9.1 (1.1) |
| 250 | −2.3 (0.1) | −5.0 (0.1) | −7.8 (0.3) | −7.8 (0.7) |
| *Panel B. Median return* | | | | |
| Before everyone | −1.2 | −2.5 | −2.5 | −2.5 |
| 0 | −2.5 | −5.0 | −8.0 | −8.3 |
| 1 | −2.5 | −5.6 | −8.6 | −8.6 |
| 10 | −2.5 | −4.3 | −6.7 | −7.1 |
| 250 | −2.5 | −2.5 | −3.0 | −3.1 |
| *Panel C. Trades with a gain, %* | | | | |
| Before everyone | 44.6 | 24.9 | 9.9 | 6.8 |
| 0 | 16.2 | 9.3 | 3.1 | 2.5 |
| 1 | 14.3 | 8.4 | 2.9 | 2.3 |
| 10 | 13.1 | 7.4 | 2.7 | 2.1 |
| 250 | 5.4 | 5.5 | 2.2 | 1.8 |

The mean depends on a small number of coins. After an hour 1,349 positions opened one block after the creation are ahead, and their average gain is 201 percent. The best one gained 458 times the amount invested. The best 59 positions, one in a thousand, provide 67 percent of the sum of all the gains. Without the five best positions the mean would be −13.3 percent.

A longer delay reduces the loss and does not remove it. A purchase made 250 blocks after the creation loses 7.8 percent in an hour, less than a purchase made in the first second. The reason can be seen in the reserves. For coins that were not completed at once, the median coin already has 71 percent of the largest reserve of its first hour at the end of the creation block. After one minute the curve is practically empty, with less than 0.05 SOL, in 39 percent of coins, and after one hour in 85 percent. For many coins, an order that arrives in the first second therefore pays a price close to the highest of the hour.

![Figure 1](../figures/arrival-delay.png)

**Figure 1.** Mean net return of a purchase of 0.1 SOL by the delay of the order, for three times of sale. "First" is a purchase before every other wallet, which was not available to an outsider. Standard coins with a clean first hour. Bars are 95 percent confidence intervals from standard errors clustered by hour.

The first place is different. A purchase before everyone else would have returned 21.7 percent after one minute and 8.2 percent after one hour (Figure 1). Even in that position the median result is slightly negative, because in many coins nobody buys afterwards. The whole advantage disappears within one block, that is within a quarter of a second.

Table 2 divides the coins by the reserve that our order finds. When the curve is still at zero the loss is the cost of trading, because in most of these coins nobody arrives. When the curve already contains between 5 and 10 SOL the average loss is 29.8 percent. Coins with more money on the curve do graduate more often, but the price paid is higher by more than the difference in the odds. Study 13 develops this point.

**Table 2. One-hour return by the reserve found on arrival**

*Notes.* Purchase one block after the creation, sale after one hour, standard coins. The reserve is the SOL already on the curve when the order is executed. Returns in percent, standard errors in parentheses, clustered by hour.

| Reserve found, SOL | Coins | % of coins | Mean | Median | Won, % | Graduated, % |
|:--|--:|--:|--:|--:|--:|--:|
| Zero | 8,670 | 14.5 | −2.4 (0.1) | −2.5 | 1.4 | 0.3 |
| 0 to 0.5 | 15,682 | 26.3 | −2.6 (0.1) | −2.9 | 2.2 | 0.0 |
| 0.5 to 1 | 4,423 | 7.4 | −5.3 (0.6) | −7.4 | 2.4 | 0.1 |
| 1 to 2 | 7,487 | 12.6 | −7.9 (1.0) | −10.5 | 2.1 | 0.1 |
| 2 to 5 | 8,615 | 14.4 | −10.4 (5.6) | −19.3 | 2.5 | 0.6 |
| 5 to 10 | 8,900 | 14.9 | −29.8 (1.0) | −35.8 | 2.0 | 1.2 |
| 10 to 20 | 4,613 | 7.7 | −33.5 (4.7) | −49.6 | 3.2 | 2.9 |
| 20 to 85 | 1,223 | 2.1 | −42.7 (6.0) | −70.8 | 6.4 | 18.2 |

The two halves of the sample agree, as Table 3 shows, with larger losses in the second. In special-mode coins the same purchase has a mean of −8.6 percent (1.6) after one hour and a median of −71.1 percent, over 32,923 coins. For standard coins that can be followed for six hours, which are only 747, the mean is −15.4 percent.

**Table 3. The same purchases in the two halves of the sample**

*Notes.* Mean net return in percent, standard coins, standard errors in parentheses, clustered by hour. First half: coins created from 2 to 8 October. Second half: from 9 to 16 October.

| Delay in blocks | First half, 1 minute | First half, 1 hour | Second half, 1 minute | Second half, 1 hour |
|:--|--:|--:|--:|--:|
| 0 | −2.6 (0.3) | −9.5 (2.2) | −3.2 (0.3) | −12.0 (0.6) |
| 1 | −3.7 (0.3) | −10.3 (2.2) | −4.3 (0.3) | −12.9 (0.6) |
| 10 | −3.3 (0.3) | −9.6 (2.1) | −4.1 (0.3) | −12.5 (0.5) |
| 100 | −3.0 (0.2) | −6.8 (2.4) | −3.4 (0.2) | −10.8 (0.3) |
| 250 | −2.0 (0.1) | −6.1 (1.5) | −2.5 (0.1) | −9.1 (0.3) |

We then looked at who has the first place. In the August sample, 1,211 of the 2,746 coins had at least two transactions in the block of their creation. In 61.9 percent of these the second transaction on the coin comes directly after the creation, with nothing in between (Table 4). These blocks contain 1,760 transactions in the median case. If the second transaction were placed at random after the creation, the two would be adjacent in about 0.27 percent of cases. Adjacent transactions at this rate are what one observes when they are submitted together as a single package, which the network executes in the order chosen by the sender.

**Table 4. Position of the second transaction in the creation block**

*Notes.* 1,211 coins of 18 and 19 August 2026 with at least two transactions in the block of their creation. Places are counted in the order in which the validator executed the transactions of the whole block, which has 1,760 transactions in the median case.

| Second transaction on the coin | Coins | % |
|:--|--:|--:|
| Directly after the creation | 750 | 61.9 |
| 2 to 4 places later | 9 | 0.7 |
| 5 to 20 places later | 22 | 1.8 |
| More than 20 places later | 430 | 35.5 |
| Total | 1,211 | 100.0 |

## What we conclude

There is a real advantage in being first, and it lasts less than one block. In most launches where somebody buys inside the creation block, that place is taken by a transaction executed immediately after the creation, and we interpret it as a purchase prepared together with the creation. An outsider reacts to a creation after it has been published, and the measured return of the first possible reaction is negative at every horizon. A faster connection moves an outsider from a delay of ten blocks to a delay of one block, where the average result is not better.

## What we do not know

The adjacency of two transactions is a fact, and the explanation that they were sent together is an interpretation. We did not check whether the wallets are related. The August sample covers two days, and the platform introduced a fee on the trades of the creation block in December 2026, so the behaviour of these wallets may have changed. The simulation ignores the priority fees that a fast buyer pays to the validators, which would lower all the returns, and the orders that fail, whose effect is not known.

## Data

[`02_coins_standard.csv.gz`](../data/02_coins_standard.csv.gz) and [`02_coins_special_mode.csv.gz`](../data/02_coins_special_mode.csv.gz) contain one row per coin with the reserves and all the returns. [`02_first_place_in_block.csv`](../data/02_first_place_in_block.csv) contains the positions in the creation block.
