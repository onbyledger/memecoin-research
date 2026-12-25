# Study 7. Coins completed in the creation block

## Question

In 5,093 standard coins of the recording the entire curve was bought in the block of the creation. An outsider had no time to take part in the launch, and the wallets of that block had already bought the whole supply of the curve when the pool opened. In the pool the price of these coins usually rises for some minutes. We ask whether a buyer can take part in the rise with a disciplined exit.

## Sample

The 5,090 coins completed in the creation block whose pool appears in the recording, and for comparison the 3,196 coins that graduated later.

The first group is the one in which a coin is most likely to be controlled by a single operator, or by a few wallets that act together. The data show that the purchases were made in one block. They do not show who made them.

## Method

The simulated purchase of 0.1 SOL takes place at the first state of the pool that we recorded, 49 seconds after graduation in the median case. We then apply 60 exit rules, declared before the calculation: a target gain of 20, 50, 100 or 200 percent or none, a stop at −20 or −40 percent or none, and a maximum time of 1, 10, 60 or 360 minutes. A target or a stop is filled at the next recorded state of the pool and not at the threshold itself. For each coin we also measure the largest fall between two consecutive recorded blocks in the first 24 hours.

## An example

Consider the rule with a target of +20 percent, no stop and a maximum of one hour. It closes 74.5 percent of its trades with a gain, the highest share among the 60 rules. The average gain of the winning trades is 20.8 percent and the average loss of the others is 92.2 percent. The mean is therefore $0.745\times20.8-0.255\times92.2=−8.1$ percent per trade. To break even with these two amounts the rule would need to win 81.6 percent of the time.

## Results

None of the 60 rules has a positive average in either group (Table 1). In coins completed at birth the means go from −78.2 percent to −1.9 percent, and the best rule simply leaves after one minute. In later graduates the best mean is −1.7 percent.

**Table 1. Sixty exit rules after graduation**

*Notes.* Purchase of 0.1 SOL at the first state of the pool seen in the recording, sale at the target, at the stop or at the end of the maximum time, each filled at the next recorded state. 5,090 coins completed in the creation block and 3,196 later graduates.

| Rule | 1 minute | 10 minutes | 1 hour | 6 hours |
|:--|--:|--:|--:|--:|
| *Coins completed in the creation block: mean net return, %* | | | | |
| Target +20%, stop −20% | −2.3 | −3.8 | −4.7 | −5.2 |
| Target +20%, stop −40% | −2.5 | −4.2 | −5.2 | −5.8 |
| Target +20%, no stop | −2.7 | −6.0 | −8.1 | −8.2 |
| Target +50%, stop −20% | −2.0 | −7.3 | −8.8 | −9.4 |
| Target +50%, stop −40% | −2.1 | −7.8 | −9.4 | −10.0 |
| Target +50%, no stop | −2.4 | −10.8 | −14.7 | −14.8 |
| Target +100%, stop −20% | −1.9 | −9.4 | −12.8 | −13.4 |
| Target +100%, stop −40% | −2.1 | −9.9 | −13.9 | −14.5 |
| Target +100%, no stop | −2.3 | −13.3 | −21.4 | −21.5 |
| Target +200%, stop −20% | −2.0 | −9.8 | −17.2 | −18.1 |
| Target +200%, stop −40% | −2.1 | −10.4 | −19.2 | −20.2 |
| Target +200%, no stop | −2.4 | −14.3 | −29.0 | −29.6 |
| No target, stop −20% | −2.0 | −8.0 | −28.5 | −56.1 |
| No target, stop −40% | −2.1 | −8.8 | −32.6 | −62.0 |
| No target, no stop | −2.3 | −13.0 | −45.5 | −78.2 |
| *Coins completed in the creation block: trades won, %* | | | | |
| Target +20%, stop −20% | 63.8 | 65.9 | 68.2 | 67.0 |
| Target +20%, stop −40% | 64.8 | 69.4 | 72.0 | 70.8 |
| Target +20%, no stop | 64.9 | 71.0 | 74.5 | 73.5 |
| Target +50%, stop −20% | 62.6 | 53.2 | 51.8 | 50.0 |
| Target +50%, stop −40% | 63.7 | 56.8 | 55.4 | 53.5 |
| Target +50%, no stop | 63.8 | 58.3 | 57.8 | 56.2 |
| Target +100%, stop −20% | 62.4 | 48.4 | 38.8 | 36.6 |
| Target +100%, stop −40% | 63.4 | 51.5 | 41.4 | 39.2 |
| Target +100%, no stop | 63.6 | 53.0 | 43.5 | 41.5 |
| Target +200%, stop −20% | 62.3 | 46.6 | 28.4 | 25.7 |
| Target +200%, stop −40% | 63.4 | 49.5 | 30.1 | 27.3 |
| Target +200%, no stop | 63.5 | 50.8 | 31.5 | 28.8 |
| No target, stop −20% | 62.3 | 46.1 | 20.3 | 11.7 |
| No target, stop −40% | 63.4 | 48.8 | 21.0 | 11.9 |
| No target, no stop | 63.5 | 50.0 | 21.7 | 12.3 |
| *Coins that graduated later: mean net return, %* | | | | |
| Target +20%, stop −20% | −2.5 | −3.5 | −3.6 | −3.7 |
| Target +20%, stop −40% | −2.2 | −3.9 | −4.2 | −4.2 |
| Target +20%, no stop | −2.0 | −5.9 | −7.6 | −7.9 |
| Target +50%, stop −20% | −2.3 | −5.2 | −5.6 | −5.7 |
| Target +50%, stop −40% | −2.0 | −6.3 | −7.0 | −7.2 |
| Target +50%, no stop | −2.0 | −9.4 | −12.4 | −12.9 |
| Target +100%, stop −20% | −2.0 | −6.5 | −7.6 | −7.7 |
| Target +100%, stop −40% | −1.7 | −8.2 | −10.2 | −10.5 |
| Target +100%, no stop | −1.7 | −12.5 | −17.9 | −18.9 |
| Target +200%, stop −20% | −2.2 | −8.7 | −11.5 | −11.6 |
| Target +200%, stop −40% | −2.0 | −11.0 | −16.0 | −16.3 |
| Target +200%, no stop | −2.0 | −15.9 | −25.3 | −27.3 |
| No target, stop −20% | −2.2 | −8.5 | −22.0 | −26.8 |
| No target, stop −40% | −2.1 | −10.8 | −34.0 | −41.8 |
| No target, no stop | −2.1 | −16.1 | −44.3 | −62.6 |
| *Coins that graduated later: trades won, %* | | | | |
| Target +20%, stop −20% | 43.3 | 45.6 | 45.8 | 45.8 |
| Target +20%, stop −40% | 49.7 | 61.0 | 61.5 | 61.6 |
| Target +20%, no stop | 50.5 | 67.4 | 69.9 | 70.7 |
| Target +50%, stop −20% | 37.7 | 30.0 | 29.4 | 29.3 |
| Target +50%, stop −40% | 43.7 | 43.3 | 42.9 | 42.8 |
| Target +50%, no stop | 44.5 | 50.3 | 52.2 | 53.3 |
| Target +100%, stop −20% | 36.7 | 20.8 | 18.6 | 18.4 |
| Target +100%, stop −40% | 42.8 | 31.9 | 28.4 | 28.2 |
| Target +100%, no stop | 43.6 | 38.0 | 36.4 | 37.1 |
| Target +200%, stop −20% | 36.5 | 15.9 | 10.6 | 10.2 |
| Target +200%, stop −40% | 42.5 | 25.3 | 16.6 | 15.8 |
| Target +200%, no stop | 43.2 | 31.2 | 23.1 | 22.4 |
| No target, stop −20% | 36.4 | 14.1 | 4.6 | 2.5 |
| No target, stop −40% | 42.4 | 23.3 | 7.1 | 3.3 |
| No target, no stop | 43.1 | 29.0 | 12.2 | 6.2 |

![Figure 1](../figures/exit-rules.png)

**Figure 1.** Share of winning trades and mean net return of the 60 exit rules, for the two groups of coins.

Figure 1 plots the share of winning trades against the mean. Rules that win often are not better than the others. A close target with a distant stop, or without one, produces many small gains and a few losses that are almost total, and the average stays below zero.

The reason a stop does not help is in Table 2 and Figure 2. In 80.8 percent of the coins completed at birth the price loses at least half of its value from one recorded block to the next, and in 45.4 percent it loses at least nine tenths. The median time of falls larger than one half is 14 minutes after graduation. A stop order can only be executed in a later block, when the price has already moved. Later graduates also have such falls, but less often.

**Table 2. Largest fall between two consecutive recorded blocks in the first day**

*Notes.* Share of coins, in percent, whose price fell by at least the given amount from one recorded block of the pool to the next, within 24 hours of graduation.

| Fall | Completed in creation block | Graduated later | Special mode |
|:--|--:|--:|--:|
| At least 30 percent | 84.9 | 81.9 | 94.7 |
| At least 50 percent | 80.8 | 48.9 | 87.7 |
| At least 80 percent | 66.4 | 26.5 | 47.7 |
| At least 90 percent | 45.4 | 17.4 | 28.0 |
| At least 95 percent | 23.8 | 12.0 | 15.9 |
| Coins | 5,090 | 3,196 | 2,812 |

![Figure 2](../figures/largest-fall.png)

**Figure 2.** Largest fall of the price between two consecutive recorded blocks of the pool during the first day. For each size of fall the curve gives the share of coins that had a fall at least as large.

## What we conclude

The rise of the first minutes in a coin whose supply was bought at birth is not a sign of safety. When a few wallets hold most of the tokens, a large part of the supply can be sold in one block. We think that this concentration explains the size of the falls, but the data do not identify the sellers. The buyer receives a series of small gains with a high frequency and pays for them with rare and nearly complete losses, and the total is negative for all the exits that we tried.

## What we do not know

Two consecutive recorded blocks are not always adjacent, since a pool may have no trades for some seconds, so a fall that we see in one step may have taken a little longer. We do not know the intention behind each sale. We did not look for signs that could distinguish in advance the coins that fall later from those that fall at once.

## Data

[`07_exit_rules.csv`](../data/07_exit_rules.csv) contains the 60 rules for the two groups. The falls are in [`04_graduates.csv.gz`](../data/04_graduates.csv.gz).
