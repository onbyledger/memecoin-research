# Study 7. Coins completed in the creation block

## Question

In 5,093 standard coins of the recording the entire curve was bought in the block of the creation. An outsider had no time to take part in the launch, and the wallets of that block had already bought the whole supply of the curve when the pool opened. In the pool the price of most of these coins keeps rising for some minutes. We ask whether a buyer can take part in the rise with a disciplined exit.

## Sample

The 5,090 coins completed in the creation block whose pool appears in the recording, and for comparison the 3,196 coins that graduated later.

The first group is the one in which a coin is most likely to be controlled by a single operator, or by a few wallets that act together. The data show that the purchases were made in one block. They do not show who made them.

## Method

The simulated purchase of 0.1 SOL takes place at the first state of the pool that we recorded, 49 seconds after graduation in the median case. We then apply 60 exit rules, declared before the calculation: a target gain of 20, 50, 100 or 200 percent or none, a stop at −20 or −40 percent or none, and a maximum time of 1, 10, 60 or 360 minutes. A target or a stop is filled at the next recorded state of the pool and not at the threshold itself. For each coin we also measure the largest fall between two consecutive recorded blocks in the first 24 hours.

## An example

Consider the rule with a target of +20 percent, no stop and a maximum of one hour. It closes 74.6 percent of its trades with a gain, the highest share among the 60 rules. The average gain of the winning trades is 20.2 percent and the average loss of the others is 92.7 percent. The mean is therefore $0.7464\times20.18-0.2536\times92.66=−8.44$ percent per trade. To break even with these two amounts the rule would need to win 82.1 percent of the time.

## Results

None of the 60 rules has a positive average in either group (Table 1). In coins completed at birth the means go from −77.1 percent to −1.6 percent, and the best rule leaves after one minute at the latest. In later graduates the best mean is −1.9 percent.

**Table 1. Sixty exit rules after graduation**

*Notes.* Purchase of 0.1 SOL at the first state of the pool seen in the recording, sale at the target, at the stop or at the end of the maximum time, each filled at the next recorded state. 5,090 coins completed in the creation block and 3,196 later graduates.

| Rule | 1 minute | 10 minutes | 1 hour | 6 hours |
|:--|--:|--:|--:|--:|
| *Coins completed in the creation block: mean net return, %* | | | | |
| Target +20%, stop −20% | −1.9 | −3.9 | −4.8 | −5.3 |
| Target +20%, stop −40% | −2.0 | −4.2 | −5.2 | −5.8 |
| Target +20%, no stop | −2.2 | −6.3 | −8.4 | −8.6 |
| Target +50%, stop −20% | −1.6 | −7.5 | −9.1 | −9.7 |
| Target +50%, stop −40% | −1.8 | −7.9 | −9.6 | −10.3 |
| Target +50%, no stop | −1.9 | −11.3 | −15.5 | −15.7 |
| Target +100%, stop −20% | −1.6 | −9.9 | −13.8 | −14.4 |
| Target +100%, stop −40% | −1.8 | −10.5 | −15.1 | −15.8 |
| Target +100%, no stop | −1.9 | −14.4 | −23.5 | −23.6 |
| Target +200%, stop −20% | −1.6 | −10.1 | −18.4 | −19.3 |
| Target +200%, stop −40% | −1.8 | −10.8 | −20.3 | −21.4 |
| Target +200%, no stop | −1.9 | −15.3 | −31.4 | −32.2 |
| No target, stop −20% | −1.6 | −9.0 | −29.2 | −55.2 |
| No target, stop −40% | −1.7 | −9.8 | −32.6 | −60.5 |
| No target, no stop | −1.9 | −14.3 | −46.2 | −77.1 |
| *Coins completed in the creation block: trades won, %* | | | | |
| Target +20%, stop −20% | 67.9 | 70.0 | 69.0 | 67.2 |
| Target +20%, stop −40% | 68.7 | 73.0 | 72.4 | 70.7 |
| Target +20%, no stop | 68.8 | 74.4 | 74.6 | 73.1 |
| Target +50%, stop −20% | 66.9 | 57.4 | 52.4 | 49.9 |
| Target +50%, stop −40% | 67.7 | 60.4 | 55.5 | 53.0 |
| Target +50%, no stop | 67.7 | 61.8 | 57.6 | 55.4 |
| Target +100%, stop −20% | 66.7 | 52.4 | 38.8 | 36.0 |
| Target +100%, stop −40% | 67.5 | 55.0 | 41.0 | 38.1 |
| Target +100%, no stop | 67.5 | 56.4 | 42.9 | 40.2 |
| Target +200%, stop −20% | 66.6 | 50.9 | 28.6 | 25.2 |
| Target +200%, stop −40% | 67.5 | 53.4 | 30.1 | 26.5 |
| Target +200%, no stop | 67.5 | 54.6 | 31.2 | 27.7 |
| No target, stop −20% | 66.6 | 50.5 | 21.1 | 11.9 |
| No target, stop −40% | 67.5 | 52.9 | 21.9 | 12.0 |
| No target, no stop | 67.5 | 54.0 | 22.5 | 12.3 |
| *Coins that graduated later: mean net return, %* | | | | |
| Target +20%, stop −20% | −2.3 | −3.9 | −4.1 | −4.1 |
| Target +20%, stop −40% | −2.0 | −4.5 | −4.7 | −4.8 |
| Target +20%, no stop | −2.0 | −7.0 | −8.8 | −9.2 |
| Target +50%, stop −20% | −2.1 | −5.7 | −6.1 | −6.2 |
| Target +50%, stop −40% | −1.9 | −7.5 | −8.5 | −8.7 |
| Target +50%, no stop | −2.1 | −11.3 | −14.9 | −15.6 |
| Target +100%, stop −20% | −2.0 | −8.0 | −9.2 | −9.4 |
| Target +100%, stop −40% | −1.9 | −10.8 | −13.1 | −13.5 |
| Target +100%, no stop | −2.0 | −15.6 | −21.4 | −23.1 |
| Target +200%, stop −20% | −2.1 | −9.6 | −13.2 | −13.4 |
| Target +200%, stop −40% | −2.1 | −12.9 | −19.1 | −19.4 |
| Target +200%, no stop | −2.3 | −18.2 | −28.6 | −30.6 |
| No target, stop −20% | −2.1 | −9.7 | −23.0 | −26.1 |
| No target, stop −40% | −2.2 | −13.4 | −33.8 | −40.9 |
| No target, no stop | −2.4 | −18.7 | −44.6 | −61.4 |
| *Coins that graduated later: trades won, %* | | | | |
| Target +20%, stop −20% | 44.1 | 46.4 | 46.4 | 46.4 |
| Target +20%, stop −40% | 49.0 | 60.2 | 61.0 | 61.1 |
| Target +20%, no stop | 49.5 | 65.3 | 67.8 | 68.7 |
| Target +50%, stop −20% | 39.1 | 30.1 | 29.3 | 29.1 |
| Target +50%, stop −40% | 43.6 | 41.8 | 41.2 | 41.0 |
| Target +50%, no stop | 44.0 | 47.1 | 48.5 | 49.6 |
| Target +100%, stop −20% | 38.6 | 20.7 | 17.9 | 17.6 |
| Target +100%, stop −40% | 43.0 | 30.5 | 26.3 | 25.9 |
| Target +100%, no stop | 43.5 | 35.5 | 32.9 | 33.2 |
| Target +200%, stop −20% | 38.3 | 16.6 | 10.1 | 9.5 |
| Target +200%, stop −40% | 42.7 | 25.5 | 15.3 | 14.2 |
| Target +200%, no stop | 43.2 | 30.2 | 20.9 | 19.9 |
| No target, stop −20% | 38.3 | 15.4 | 4.9 | 2.5 |
| No target, stop −40% | 42.7 | 24.1 | 7.8 | 3.5 |
| No target, no stop | 43.1 | 28.7 | 12.2 | 6.2 |

![Figure 1](../figures/exit-rules.png)

**Figure 1.** Share of winning trades and mean net return of the 60 exit rules, for the two groups of coins.

Figure 1 plots the share of winning trades against the mean. Rules that win often are not better than the others. A close target with a distant stop, or without one, produces many small gains and a few losses that are almost total, and the average stays below zero.

The reason a stop does not help is in Table 2 and Figure 2. In 75.8 percent of the coins completed at birth the price loses at least half of its value from one recorded block to the next, and in 37.4 percent it loses at least nine tenths. The median time of falls larger than one half is 14 minutes after graduation. A stop order can only be executed in a later block, when the price has already moved. Later graduates also have such falls, but less often.

**Table 2. Largest fall between two consecutive recorded blocks in the first day**

*Notes.* Share of coins, in percent, whose price fell by at least the given amount from one recorded block of the pool to the next, within 24 hours of graduation.

| Fall | Completed in creation block | Graduated later | Special mode |
|:--|--:|--:|--:|
| At least 30 percent | 82.3 | 65.4 | 94.6 |
| At least 50 percent | 75.8 | 37.5 | 88.0 |
| At least 80 percent | 59.4 | 17.5 | 49.1 |
| At least 90 percent | 37.4 | 9.8 | 29.2 |
| At least 95 percent | 17.9 | 3.9 | 16.7 |
| Coins | 5,090 | 3,196 | 2,812 |

![Figure 2](../figures/largest-fall.png)

**Figure 2.** Largest fall of the price between two consecutive recorded blocks of the pool during the first day. For each size of fall the curve gives the share of coins that had a fall at least as large.

## What we conclude

The rise of the first minutes in a coin whose supply was bought at birth is not a sign of safety. When a few wallets hold most of the tokens, a large part of the supply can be sold in one block. We think that this concentration explains the size of the falls, but the data do not identify the sellers. The buyer receives a series of small gains with a high frequency and pays for them with rare and nearly complete losses, and the total is negative for all the exits that we tried.

## What we do not know

Two consecutive recorded blocks are not always adjacent, since a pool may have no trades for some seconds, so a fall that we see in one step may have taken a little longer. We do not know the intention behind each sale. We did not look for signs that could distinguish in advance the coins that fall later from those that fall at once.

## Data

[`07_exit_rules.csv`](../data/07_exit_rules.csv) contains the 60 rules for the two groups. The falls are in [`04_graduates.csv.gz`](../data/04_graduates.csv.gz).
