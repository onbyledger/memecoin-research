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

A real case is the wallet with code W263656. In the first half it bought 197 coins and gained 40.5 SOL on purchases of 450. In the second half it bought 349 coins and gained 67.9 SOL on 794, or 8.6 percent. The 347 simulated copies of its trades in the second half returned −4.5 percent on average.

## Results

Some wallets are repeatedly profitable. Table 1 shows that 2,545 active wallets were good in the first half, against about 198 expected by chance. Among the 10,158 wallets active in both halves, 718 were good in the first and 271 of these were good again in the second. If the halves were independent the number would be about 49. A wallet that was good in the first half has a probability of 37.7 percent of being good in the second, against 3.4 percent for the others.

**Table 1. Persistence of good results**

*Notes.* Wallets that bought at least 10 different standard coins in a half, with clean windows of one hour, excluding the creators of the coins. A wallet is good in a half if its total result is positive, more than half of its coins are ahead and the total is still positive without the best coin. The number expected by chance is obtained by reassigning the outcomes at random among trades of similar size.

|  | First half | Second half |
|:--|--:|--:|
| Active wallets | 22,434 | 34,863 |
| Good wallets | 2,545 | 1,835 |
| Good wallets expected by chance | 198 | 259 |
| Active in both halves |  | 10,158 |
| Good in the first half, among these | 718 |  |
| Good in both halves |  | 271 |
| Expected in both if the halves were independent |  | 49 |

The 718 good wallets bought 83,767 SOL in the second half and gained 19.1 percent. The other active wallets lost 9.6 percent.

The copies do not share this result. Table 2 and Figure 1 divide the wallets into ten groups by their return in the first half. The return of the wallets themselves in the second half increases steadily from the first group to the last. The return of their copies is negative in every group, and it is not highest for the best wallets.

**Table 2. The wallets and those who copy them**

*Notes.* The 10,158 wallets active in both halves, in ten groups by their return in the first half. The copy buys 0.1 SOL two blocks after each first purchase of the wallet in a coin during the second half and sells two blocks after its first sale, or after one hour. Returns in percent. Standard errors of the copies in parentheses, clustered by wallet.

| Group | Own return, first half | Own return, second half | Wallets ahead, second half | Mean return of copies | Copies |
|:--|--:|--:|--:|--:|--:|
| 1 | −58.3 | −43.7 | 0.9 | −11.6 (1.2) | 47,625 |
| 2 | −45.8 | −33.2 | 2.2 | −9.5 (0.6) | 41,720 |
| 3 | −29.9 | −24.3 | 12.8 | −11.3 (0.5) | 33,154 |
| 4 | −15.6 | −8.3 | 17.9 | −9.2 (0.4) | 36,406 |
| 5 | −8.7 | −5.4 | 23.8 | −7.8 (0.4) | 40,938 |
| 6 | −5.0 | −4.4 | 18.4 | −5.6 (0.3) | 42,719 |
| 7 | −2.3 | −0.1 | 21.7 | −3.9 (0.2) | 63,652 |
| 8 | 0.6 | 0.4 | 41.9 | −3.8 (0.2) | 143,208 |
| 9 | 4.5 | 1.0 | 44.9 | −4.9 (0.3) | 83,487 |
| 10 | 51.6 | 28.3 | 48.2 | −6.4 (0.3) | 43,416 |

![Figure 1](../figures/copying-by-decile.png)

**Figure 1.** Return in the second half of the wallets active in both halves and of the trades that copy them, by group of the return of the wallet in the first half.

Table 3 gives more detail. The 49,787 copies of good wallets have a mean return of −3.95 percent (0.22) and a median of −4.5 percent. The loss is smaller than for copies of all wallets, which is 12.6 percent, but it is far from zero in terms of standard errors. A delay of five seconds instead of half a second does not change the mean. Leaving after a fixed hour is much worse, because good wallets keep a coin for a very short time. Their median holding time is 11 seconds, against 44 for the other wallets.

The two results can be compared on the same purchases. In the 41,699 copied purchases of at least 0.1 SOL the good wallets gained 5.3 percent on average and 0.95 percent in the median case. The copies of these purchases lost 4.0 percent on average and 4.7 percent in the median case, and the copy did worse than the wallet in 75 percent of cases. A part of the difference arises at the entry. On the curve the price rises by 5.5 percent in the median case, and by 11.0 percent on average, between the instant before the purchase of the wallet and the execution of the copy two blocks later. The order of the wallet itself accounts for 2.4 and 4.5 percent, and the rest is due to other buyers who arrive in the same half second.

**Table 3. Copying other wallets in the second half**

*Notes.* Purchase of 0.1 SOL two blocks after the first purchase of the wallet in a coin, sale two blocks after its first sale or after one hour, unless otherwise stated. All costs included. Returns in percent, standard errors in parentheses, clustered by hour. In the lower part the wallets are selected in the first half by the average return of a copy, with at least 10 copies.

| Copied wallets | Copies | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| All wallets | 1,692,256 | −12.6 (1.4) | −8.2 | 29.3 |
| Good wallets of the first half | 49,787 | −4.0 (0.2) | −4.5 | 33.8 |
| Good wallets, on the curve only | 41,023 | −4.5 (0.2) | −5.6 | 30.5 |
| Good wallets, in the pool only | 8,764 | −1.5 (0.6) | −0.2 | 49.0 |
| Good wallets, with a delay of 20 blocks | 49,765 | −4.0 (0.2) | −3.3 | 30.3 |
| Good wallets, sold after one hour, whatever the wallet does | 49,787 | −36.5 (2.5) | −48.9 | 6.5 |
| Good wallets, once per coin | 10,276 | −3.5 (0.3) | −4.6 | 28.7 |
| *Wallets chosen for the past return of their copies* | | | | |
| Above 0 | 91,232 | −5.4 (0.5) | −6.7 | 33.7 |
| Above 5 percent | 38,392 | −6.6 (0.9) | −8.8 | 32.5 |
| Above 10 percent | 21,010 | −7.8 (1.1) | −9.6 | 30.9 |
| Above 20 percent | 8,276 | −10.1 (1.4) | −12.5 | 27.6 |
| Best 50 wallets | 499 | −16.1 (2.8) | −23.9 | 21.6 |

A natural objection is that one should choose the wallets by the past result of their copies and not by their own result. We tried this in addition to the declared rules. Wallets whose copies had a positive average in the first half, with at least 10 copies, lose 5.4 percent per copy in the second. The more demanding the selection, the worse the later result, down to −16.1 percent for the 50 wallets with the best past copies. In the first half the copies of good wallets had a mean of 0.7 percent, which is not different from zero even in the period used to choose them.

## What we conclude

There are wallets with a result that chance does not explain, and the same wallets tend to repeat it. Copying them is not profitable. A good wallet earns from a few seconds of price movement, and its own orders are part of that movement. Whoever arrives later buys at a price that already contains the purchase and sells at a price that already contains the sale, and pays the same fees.

## What we do not know

We cannot say why these wallets are profitable. Some may react faster than others, some may use information that is not in the recording, and some may belong to the creators of the coins they buy. In all these cases the source of the gain is not transferred by copying. We did not test copies that enter before the wallet's order is executed, which would require access to pending transactions.

## Data

[`05_wallets_both_halves.csv.gz`](../data/05_wallets_both_halves.csv.gz) contains the wallets active in both halves with random codes, [`05_copies_of_good_wallets.csv.gz`](../data/05_copies_of_good_wallets.csv.gz) the copies of good wallets, and [`05_copies_of_all_wallets_by_hour.csv`](../data/05_copies_of_all_wallets_by_hour.csv) the copies of all wallets added up by hour.
