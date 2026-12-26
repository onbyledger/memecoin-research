# Study 5. Copying profitable wallets

## Question

All trades on the blockchain are public, and many services offer to repeat automatically the trades of successful wallets. Two questions have to be kept apart. The first is whether some wallets are repeatedly profitable. The second is whether a person who copies them earns money.

## Sample

Standard coins with clean windows of one hour. The wallets are chosen on coins created from 2 to 8 October 2026 and observed on coins created from 9 to 16 October. For each coin the creator is excluded. The remaining wallets include those that bought in the creation block, and these may be connected with the creator.

## Method

A wallet is active in a half if it bought at least 10 different coins. It is good if its total result is positive, if more than half of its coins are ahead, and if the total stays positive when its best coin is removed. These conditions were written before the calculation. Unsold tokens are valued as in study 1.

To see how many good wallets would appear by luck, we reassign the outcomes at random among trades of similar size and count again. To see how many would be good twice by luck, we assume that the two halves are independent for wallets with the same level of activity.

The copy buys 0.1 SOL two blocks after the first purchase of the wallet in a coin, which corresponds to about half a second, and sells two blocks after the first sale of the wallet. If the wallet does not sell within the window the copy is closed after one hour. A second version has a delay of 20 blocks, about five seconds. All copies are included, also when several wallets buy the same coin.

## An example

A calculation on the curve shows how a wallet can gain while its followers do not. Suppose that the reserve is 10 SOL and a wallet buys with 1 SOL. Its purchase raises the price by 5.0 percent. A follower then buys with 0.1 SOL at the higher price. Other buyers add 2 SOL. The wallet sells everything, which lowers the price by 5.0 percent, and the follower sells after it. The wallet earns 7.6 percent after fees and the follower 1.9 percent. If the other buyers add 1 SOL instead of 2, the wallet earns 2.8 percent and the follower loses 2.7 percent. The follower pays the price impact of the wallet twice.

A real case is the wallet with code W088734. In the first half it bought 93 coins and gained 9.0 SOL on purchases of 103. In the second half it bought 195 coins and gained 21.1 SOL on 242, or 8.7 percent. The 179 simulated copies of its trades in the second half returned −3.2 percent on average.

## Results

Some wallets are repeatedly profitable. Table 1 shows that 2,550 active wallets were good in the first half, against about 203 expected by chance. Among the 10,158 wallets active in both halves, 717 were good in the first and 279 of these were good again in the second. If the halves were independent the number would be about 50. A wallet that was good in the first half has a probability of 38.9 percent of being good in the second, against 3.5 percent for the others.

**Table 1. Persistence of good results**

*Notes.* Wallets that bought at least 10 different standard coins in a half, with clean windows of one hour, excluding the creators of the coins. A wallet is good in a half if its total result is positive, more than half of its coins are ahead and the total is still positive without the best coin. The number expected by chance is obtained by reassigning the outcomes at random among trades of similar size.

|  | First half | Second half |
|:--|--:|--:|
| Active wallets | 22,434 | 34,863 |
| Good wallets | 2,550 | 1,905 |
| Good wallets expected by chance | 203 | 276 |
| Active in both halves |  | 10,158 |
| Good in the first half, among these | 717 |  |
| Good in both halves |  | 279 |
| Expected in both if the halves were independent |  | 50 |

The 717 good wallets bought 83,530 SOL in the second half and gained 19.0 percent. The other active wallets lost 9.4 percent.

The copies do not share this result. Table 2 and Figure 1 divide the wallets into ten groups by their return in the first half. The return of the wallets themselves in the second half increases steadily from the first group to the last. The return of their copies is negative in every group, and it is not highest for the best wallets.

**Table 2. The wallets and those who copy them**

*Notes.* The 10,158 wallets active in both halves, in ten groups by their return in the first half. The copy buys 0.1 SOL two blocks after each first purchase of the wallet in a coin during the second half and sells two blocks after its first sale, or after one hour. Returns in percent. Standard errors of the copies in parentheses, clustered by wallet.

| Group | Own return, first half | Own return, second half | Wallets ahead, second half | Mean return of copies | Copies |
|:--|--:|--:|--:|--:|--:|
| 1 | −57.9 | −43.4 | 0.9 | −10.7 (1.1) | 47,440 |
| 2 | −45.3 | −32.8 | 2.3 | −8.9 (0.5) | 41,466 |
| 3 | −29.5 | −23.9 | 13.0 | −10.1 (0.5) | 33,217 |
| 4 | −15.3 | −7.9 | 19.0 | −8.0 (0.4) | 36,729 |
| 5 | −8.5 | −4.9 | 23.8 | −6.8 (0.4) | 41,234 |
| 6 | −4.8 | −4.3 | 19.4 | −5.1 (0.3) | 42,740 |
| 7 | −2.3 | −0.2 | 21.7 | −3.6 (0.2) | 67,309 |
| 8 | 0.6 | 0.4 | 42.9 | −3.6 (0.2) | 141,489 |
| 9 | 4.5 | 1.2 | 46.5 | −4.5 (0.3) | 81,364 |
| 10 | 51.7 | 28.8 | 48.8 | −5.5 (0.3) | 43,337 |

![Figure 1](../figures/copying-by-decile.png)

**Figure 1.** Return in the second half of the wallets active in both halves and of the trades that copy them, by group of the return of the wallet in the first half.

Table 3 gives more detail. The 49,746 copies of good wallets have a mean return of −3.77 percent (0.22) and a median of −4.4 percent. The loss is smaller than for copies of all wallets, which is 11.8 percent, but it is far from zero in terms of standard errors. In the pools, where an order of the same size moves the price less, the copies lose 1.8 percent on average (0.5) and the median copy breaks even. A delay of five seconds instead of half a second does not change the mean. Leaving after a fixed hour is much worse, because good wallets keep a coin for a very short time. Their median holding time is 11 seconds, against 44 for the other wallets.

The two results can be compared on the same purchases. In the 41,655 copied purchases of at least 0.1 SOL the good wallets gained 5.3 percent on average and 1.0 percent in the median case. The copies of these purchases lost 3.8 percent on average and 4.6 percent in the median case, and the copy did worse than the wallet in 75 percent of cases. A part of the difference arises at the entry. On the curve the price rises by 5.5 percent in the median case, and by 11.0 percent on average, between the instant before the purchase of the wallet and the execution of the copy two blocks later. The order of the wallet itself accounts for 2.4 and 4.5 percent, and the rest is due to other buyers who arrive in the same half second.

**Table 3. Copying other wallets in the second half**

*Notes.* Purchase of 0.1 SOL two blocks after the first purchase of the wallet in a coin, sale two blocks after its first sale or after one hour, unless otherwise stated. All costs included. Returns in percent, standard errors in parentheses, clustered by hour. In the lower part the wallets are selected in the first half by the average return of a copy, with at least 10 copies.

| Copied wallets | Copies | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| All wallets | 1,692,232 | −11.8 (1.3) | −7.9 | 30.1 |
| Good wallets of the first half | 49,746 | −3.8 (0.2) | −4.4 | 34.1 |
| Good wallets, on the curve only | 41,021 | −4.2 (0.2) | −5.5 | 30.7 |
| Good wallets, in the pool only | 8,725 | −1.8 (0.5) | 0.0 | 49.9 |
| Good wallets, with a delay of 20 blocks | 49,724 | −3.8 (0.2) | −3.2 | 30.5 |
| Good wallets, sold after one hour, whatever the wallet does | 49,746 | −33.8 (2.5) | −48.3 | 7.0 |
| Good wallets, once per coin | 10,272 | −3.4 (0.3) | −4.6 | 29.0 |
| *Wallets chosen for the past return of their copies* | | | | |
| Above 0 | 98,603 | −4.8 (0.6) | −6.9 | 33.8 |
| Above 5 percent | 44,659 | −6.1 (0.9) | −9.8 | 31.8 |
| Above 10 percent | 23,397 | −7.1 (1.2) | −10.3 | 30.4 |
| Above 20 percent | 9,501 | −8.8 (1.4) | −12.8 | 27.3 |
| Best 50 wallets | 429 | −17.2 (3.0) | −25.6 | 23.3 |

A natural objection is that one should choose the wallets by the past result of their copies and not by their own result. We tried this in addition to the declared rules. Wallets whose copies had a positive average in the first half, with at least 10 copies, lose 4.8 percent per copy in the second. The more demanding the selection, the worse the later result, down to −17.2 percent for the 50 wallets with the best past copies. In the first half the copies of good wallets had a mean of 0.8 percent, which is not different from zero even in the period used to choose them.

## What we conclude

There are wallets with a result that chance does not explain, and the same wallets tend to repeat it. Copying them is not profitable. A good wallet earns from a few seconds of price movement, and its own orders are part of that movement. Whoever arrives later buys at a price that already contains the purchase and sells at a price that already contains the sale, and pays the same fees.

## What we do not know

We cannot say why these wallets are profitable. Some may react faster than others, some may use information that is not in the recording, and some may belong to the creators of the coins they buy. In all these cases the source of the gain is not transferred by copying. We did not test copies that enter before the wallet's order is executed, which would require access to pending transactions.

## Data

[`05_wallets_both_halves.csv.gz`](../data/05_wallets_both_halves.csv.gz) contains the wallets active in both halves with random codes, [`05_copies_of_good_wallets.csv.gz`](../data/05_copies_of_good_wallets.csv.gz) the copies of good wallets, and [`05_copies_of_all_wallets_by_hour.csv`](../data/05_copies_of_all_wallets_by_hour.csv) the copies of all wallets added up by hour.
