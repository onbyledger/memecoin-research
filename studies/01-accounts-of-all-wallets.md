# Study 1. The accounts of all wallets

## Question

Trading in a new coin only moves money between the wallets that take part, minus the fees. We ask which wallets receive the money and which pay it, using all wallets and all trades of every coin in the sample.

## Sample

The main sample contains the standard coins with a clean first hour that were not completed in the block of their creation. There are 59,698 such coins, created in 134 different hours between 2 and 16 October 2026. Of these, 625 graduated within the hour. Coins completed in the creation block, whose curve was filled at once, are treated in study 7. We repeat the calculation for the first ten minutes, where clean windows are more frequent, and for the first six hours, where they are rare.

## Method

For a wallet in a coin let $B$ be the SOL spent on purchases, $S$ the SOL received from sales, both before fees, $F$ the fees paid, and $Q$ the tokens still held at the end of the window. The result is

$$
\Pi=S-B-F+Q\,\bar p \tag{1}
$$

The value $\bar p$ given to unsold tokens matters, because many wallets still hold tokens and the last price is not available to all of them. We use the average price that all holders would receive if they sold together. On the curve this is the reserve divided by the tokens in circulation, and in the pool of a standard coin it is the effective reserve divided by the supply that has not been destroyed. With this choice the results of all wallets of a coin add up to minus the fees and minus the SOL that would remain in the pool after such a sale, and no wallet is credited with money that is not there.

Wallets are divided by the time of their first purchase in the coin, as explained in the [common definitions](00-definitions.md). One difficulty is that tokens can be moved between wallets outside the market. The recording shows trades and not transfers. A wallet that sells tokens it never bought must have received them, and the wallet that bought them appears to have paid for nothing. In our accounts the first wallet has a negative balance of tokens, valued at the same price $\bar p$, so that the sums do not change. We show two versions. In the first, each trade is attributed to the wallet that made it. In the second, the proceeds of wallets that never bought are given back to the buyers in the same coin. When the amount of tokens sold equals the balance missing from one buyer, to one part in one hundred thousand, the sale is assigned to that buyer. Otherwise it is divided in proportion to the missing balances. Exact matches account for 29,262 of the 59,288 SOL involved.

Two rows of the tables do not describe traders. At graduation the platform sets aside 17.58 SOL of each standard coin, spends them on purchases of the coin in its pool and destroys the tokens, as described in the common definitions. In the row of the platform this amount is a receipt and the recorded purchases are payments. The difference is the part that was spent before the first recorded state of the pool, or that had not been spent at the end of the window.

The other row collects what we cannot attribute. The pool of a graduated coin appears in the recording after a delay, with a median of 31 seconds for coins that graduated after the creation block. All standard pools open in the same state, so that for those seconds we know the net change of the pool but not who caused it. The order that completes a curve can also be larger than what is left on it. In that case the exchange fills the rest from the new pool, and this part falls in the same row because the recording of the curve does not contain it.

## An example

Table 1 shows all the wallets of one coin. Eight wallets bought 12.30 SOL and sold the same amount. The creator bought for 3.06 SOL in the creation and sold later for 4.17, with fees of 0.09, and gained 1.02 SOL. One wallet that bought in the same block gained 0.14. The other six lost, one of them almost nothing. The sum of the results is −0.31 SOL and equals the fees, which left the market for the platform and for the creator's fee account.

**Table 1. One coin and its eight wallets**

*Notes.* A standard coin of the sample that did not graduate, chosen because it has few wallets and no tokens left at the end of the hour. Amounts in SOL.

| Wallet | Bought | Sold | Fees | Result |
|:--|--:|--:|--:|--:|
| Creator | 3.06 | 4.17 | 0.09 | 1.02 |
| Creation block, wallet 1 | 1.63 | 1.81 | 0.04 | 0.14 |
| Creation block, wallet 2 | 1.53 | 1.42 | 0.04 | −0.15 |
| Creation block, wallet 3 | 1.40 | 1.11 | 0.03 | −0.32 |
| Within 5 seconds, wallet 1 | 1.85 | 1.42 | 0.04 | −0.47 |
| Within 5 seconds, wallet 2 | 1.34 | 0.88 | 0.03 | −0.49 |
| 5 to 60 seconds | 1.48 | 1.48 | 0.04 | −0.04 |
| 1 to 10 minutes | 0.01 | 0.01 | 0.00 | 0.00 |
| Total | 12.30 | 12.30 | 0.31 | −0.31 |

## Results

Table 2 gives the accounts for the first hour. All wallets together bought 1,975,461 SOL and lost 44,760 SOL, or 2.27 percent of what they bought. Fees explain 43,013 SOL of this amount. The rest is the part of the fee that stays in the pools and the SOL that would remain there after the sale of all the unsold tokens.

**Table 2. Accounts of all wallets in the first hour**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only". The platform receives the 17.58 SOL that are set aside at graduation and spends them on purchases of the coin, whose tokens are destroyed. Unattributed trades are those that took place in a pool before its first recorded state. The sample has 59,698 coins with a clean first hour, without those completed in the creation block, in 134 hours.

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Creator | 53,918 | 43.1 | 79,497 | 30,916 | 38.9 (1.3) | 31,711 | 39.9 (1.3) |
| Creation block | 92,267 | 42.7 | 127,673 | 16,393 | 12.8 (1.3) | 46,553 | 36.5 (2.8) |
| Within 5 seconds | 278,859 | 34.1 | 185,847 | 379 | 0.2 (0.5) | 4,823 | 2.6 (0.5) |
| 5 to 60 seconds | 631,110 | 30.8 | 397,792 | −8,574 | −2.2 (0.5) | −488 | −0.1 (0.5) |
| 1 to 10 minutes | 745,977 | 28.6 | 471,346 | −32,738 | −6.9 (0.6) | −25,705 | −5.5 (0.5) |
| After 10 minutes | 195,885 | 26.2 | 116,942 | −12,126 | −10.4 (0.7) | −10,264 | −8.8 (0.7) |
| Pool only | 425,122 | 28.9 | 478,201 | −80,142 | −16.8 (0.9) | −75,144 | −15.7 (0.8) |
| All outsiders | 2,276,953 | 29.7 | 1,650,128 | −133,200 | −8.1 (0.3) | −106,777 | −6.5 (0.3) |
| Tokens received | 63,092 | 96.1 | 0 | 59,288 |  | 0 |  |
| Platform | 625 |  | 9,916 | 1,092 | 11.0 (1.9) | 1,092 | 11.0 (1.9) |
| Unattributed | 625 |  | 108,248 | −19,248 | −17.8 (1.4) | −17,402 | −16.1 (1.4) |
| Total | 2,487,480 | 32.2 | 1,975,461 | −44,760 | −2.3 (0.0) | −44,760 | −2.3 (0.0) |

The loss is not shared equally. Creators gained 30,916 SOL on purchases of 79,497, which is 38.9 percent with a standard error of 1.3. Wallets that bought in the creation block gained 12.8 percent from their own trades, and 36.5 percent once the tokens they passed to other wallets are taken into account. After the first block the result decreases with the delay. It is close to zero for purchases within five seconds, −2.2 percent for purchases between five and sixty seconds, −6.9 percent between one and ten minutes, and −16.8 percent for wallets that buy only in the pool. Outsiders as a whole bought 1,650,128 SOL and lost 133,200, or 106,777 with the reallocation of transfers. The sign is stable over time. Creators as a group were ahead in 132 of 134 hours. Outsiders lost in all the 133 hours in which they traded, and in 131 of them after the reallocation of transfers.

![Figure 1](../figures/accounts-by-arrival.png)

**Figure 1.** Result of all wallets as a percentage of their purchases, by the time of the first purchase in the coin, after the reallocation of transferred tokens. Standard coins not completed in the creation block. The three series use coins with a clean window of ten minutes, one hour and six hours. Bars are 95 percent confidence intervals from standard errors clustered by hour.

Figure 1 compares the three horizons. The pattern is the same, apart from small inversions between neighbouring groups in the six-hour sample that are within the standard errors, and Table 3 gives the values. The ten-minute sample is the largest, with 5,722,561 wallet and coin pairs from 307 hours. The six-hour sample comes from 21 hours only and its standard errors are wide.

**Table 3. Accounts over ten minutes and six hours**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only". The platform receives the 17.58 SOL that are set aside at graduation and spends them on purchases of the coin, whose tokens are destroyed. Unattributed trades are those that took place in a pool before its first recorded state. The six-hour sample tolerates recording gaps of up to one minute.

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. First ten minutes* | | | | | | | |
| Creator | 150,814 | 44.8 | 225,824 | 84,600 | 37.5 (0.7) | 86,033 | 38.1 (0.6) |
| Creation block | 268,504 | 43.2 | 376,628 | 61,213 | 16.3 (0.7) | 127,927 | 34.0 (1.2) |
| Within 5 seconds | 802,355 | 33.6 | 528,277 | −6,565 | −1.2 (0.3) | 5,078 | 1.0 (0.2) |
| 5 to 60 seconds | 1,829,545 | 29.9 | 1,048,202 | −63,617 | −6.1 (0.4) | −43,730 | −4.2 (0.3) |
| 1 to 10 minutes | 2,053,207 | 24.0 | 1,030,743 | −160,239 | −15.5 (0.3) | −145,841 | −14.1 (0.2) |
| Pool only | 474,187 | 23.2 | 432,766 | −126,266 | −29.2 (0.8) | −116,290 | −26.9 (0.8) |
| All outsiders | 5,159,294 | 27.5 | 3,039,989 | −356,687 | −11.7 (0.2) | −300,784 | −9.9 (0.2) |
| Tokens received | 141,375 | 95.3 | 0 | 126,848 |  | 0 |  |
| Platform | 1,287 |  | 16,076 | 6,606 | 41.1 (2.4) | 6,606 | 41.1 (2.4) |
| Unattributed | 1,287 |  | 63,126 | −15,846 | −25.1 (2.0) | −13,195 | −20.9 (2.0) |
| Total | 5,722,561 | 30.4 | 3,721,642 | −93,266 | −2.5 (0.0) | −93,266 | −2.5 (0.0) |
| *Panel B. First six hours* | | | | | | | |
| Creator | 11,852 | 41.9 | 17,896 | 6,717 | 37.5 (2.1) | 7,059 | 39.4 (2.2) |
| Creation block | 20,943 | 41.3 | 28,912 | 3,921 | 13.6 (3.1) | 11,991 | 41.5 (7.3) |
| Within 5 seconds | 65,330 | 32.6 | 43,224 | 198 | 0.5 (1.3) | 1,274 | 2.9 (1.2) |
| 5 to 60 seconds | 144,799 | 29.1 | 91,195 | −2,523 | −2.8 (0.9) | 69 | 0.1 (0.9) |
| 1 to 10 minutes | 179,378 | 27.8 | 127,781 | −7,215 | −5.6 (1.1) | −4,700 | −3.7 (0.9) |
| After 10 minutes | 53,684 | 27.8 | 36,005 | −1,905 | −5.3 (1.6) | −1,369 | −3.8 (1.6) |
| Pool only | 151,929 | 29.6 | 196,815 | −20,939 | −10.6 (1.4) | −19,040 | −9.7 (1.4) |
| All outsiders | 595,120 | 29.1 | 495,019 | −32,383 | −6.5 (0.7) | −23,767 | −4.8 (0.7) |
| Tokens received | 18,527 | 97.3 | 0 | 17,610 |  | 0 |  |
| Platform | 182 |  | 3,071 | 136 | 4.4 (1.4) | 136 | 4.4 (1.4) |
| Unattributed | 182 |  | 55,925 | −8,494 | −15.2 (1.5) | −7,923 | −14.2 (1.5) |
| Total | 646,806 | 31.7 | 600,824 | −12,494 | −2.1 (0.0) | −12,494 | −2.1 (0.0) |

Table 4 separates coins by what happened later. This division uses information that a buyer does not have, and it is useful only to understand where the averages come from. In coins that did not graduate, which are 99.0 percent of the sample, outsiders lost 9.4 percent. In the few coins that graduated, early outsiders gained between 25 and 42 percent, and the wallets that bought in the pool after graduation lost 80,142 SOL. Their losses are larger than the gains of all the earlier outsiders in the same coins, which are 32,153 SOL.

**Table 4. Accounts in the first hour, by later outcome**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only". The platform receives the 17.58 SOL that are set aside at graduation and spends them on purchases of the coin, whose tokens are destroyed. Unattributed trades are those that took place in a pool before its first recorded state.

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Coins that did not graduate within the hour* | | | | | | | |
| Creator | 53,349 | 42.7 | 75,942 | 24,155 | 31.8 (0.7) | 24,500 | 32.3 (0.7) |
| Creation block | 89,381 | 42.0 | 113,623 | 15,525 | 13.7 (1.0) | 19,163 | 16.9 (1.1) |
| Within 5 seconds | 265,949 | 32.6 | 169,256 | −6,506 | −3.8 (0.4) | −2,971 | −1.8 (0.4) |
| 5 to 60 seconds | 570,923 | 28.4 | 326,640 | −26,685 | −8.2 (0.4) | −21,238 | −6.5 (0.4) |
| 1 to 10 minutes | 609,522 | 25.2 | 327,617 | −39,444 | −12.0 (0.3) | −35,550 | −10.9 (0.3) |
| After 10 minutes | 155,482 | 22.2 | 86,641 | −12,576 | −14.5 (0.3) | −11,579 | −13.4 (0.3) |
| All outsiders | 1,601,876 | 27.3 | 910,153 | −85,211 | −9.4 (0.3) | −71,339 | −7.8 (0.2) |
| Tokens received | 33,742 | 95.0 | 0 | 17,918 |  | 0 |  |
| Total | 1,778,348 | 29.7 | 1,099,718 | −27,613 | −2.5 (0.0) | −27,613 | −2.5 (0.0) |
| *Panel B. Coins that graduated within the hour, after the creation block* | | | | | | | |
| Creator | 569 | 79.4 | 3,555 | 6,761 | 190.2 (29.2) | 7,211 | 202.9 (28.5) |
| Creation block | 2,886 | 64.0 | 14,050 | 867 | 6.2 (7.5) | 27,390 | 194.9 (17.3) |
| Within 5 seconds | 12,910 | 64.9 | 16,591 | 6,885 | 41.5 (4.1) | 7,795 | 47.0 (4.3) |
| 5 to 60 seconds | 60,187 | 53.7 | 71,152 | 18,111 | 25.5 (3.8) | 20,751 | 29.2 (4.0) |
| 1 to 10 minutes | 136,455 | 44.1 | 143,729 | 6,706 | 4.7 (1.8) | 9,845 | 6.8 (2.1) |
| After 10 minutes | 40,403 | 41.5 | 30,301 | 450 | 1.5 (2.6) | 1,316 | 4.3 (2.6) |
| Pool only | 425,122 | 28.9 | 478,201 | −80,142 | −16.8 (0.9) | −75,144 | −15.7 (0.8) |
| All outsiders | 675,077 | 35.6 | 739,975 | −47,989 | −6.5 (0.6) | −35,439 | −4.8 (0.5) |
| Tokens received | 29,350 | 97.4 | 0 | 41,370 |  | 0 |  |
| Platform | 625 |  | 9,916 | 1,092 | 11.0 (1.9) | 1,092 | 11.0 (1.9) |
| Unattributed | 625 |  | 108,248 | −19,248 | −17.8 (1.3) | −17,402 | −16.1 (1.3) |
| Total | 709,132 | 38.3 | 875,743 | −17,147 | −2.0 (0.0) | −17,147 | −2.0 (0.0) |

The picture for single wallets is similar. In Table 5 we add the results of each wallet over all the coins it bought in the sample, leaving out the coins it created. Of 414,521 wallets, 20.3 percent are ahead. The median result is −0.072 SOL. Wallets that bought one coin lost 12.9 percent and those that bought two to five lost 14.1. Beyond five coins the loss becomes smaller with activity. The 107 wallets with more than one thousand coins are at break-even as a group, and 64.5 percent of them are ahead. Gains are concentrated. The best one percent of wallets by result take 57.1 percent of all gains.

**Table 5. Wallets by number of coins bought**

*Notes.* First hour of standard coins. The creator of a coin is excluded from that coin, and wallets that only sold tokens received from others are excluded. Amounts in SOL, without the reallocation of transferred tokens.

| Coins bought | Wallets | Ahead, % | Bought | Result | Result, % |
|:--|--:|--:|--:|--:|--:|
| 1 | 206,250 | 20.4 | 200,006 | −25,859 | −12.9 |
| 2 to 5 | 142,652 | 18.4 | 262,695 | −36,921 | −14.1 |
| 6 to 20 | 47,784 | 22.5 | 325,569 | −32,596 | −10.0 |
| 21 to 100 | 15,871 | 26.0 | 485,608 | −17,349 | −3.6 |
| 101 to 1,000 | 1,857 | 41.1 | 334,614 | −4,188 | −1.3 |
| More than 1,000 | 107 | 64.5 | 169,309 | 104 | 0.1 |
| All | 414,521 | 20.3 | 1,777,801 | −116,807 | −6.6 |

## What we conclude

In the first hour of a standard coin, money moves from wallets that arrive later to wallets that were present when the coin was created. Measured over all coins, the average outsider loses more than the fees, and the loss grows with the delay. On their own trades, the outsiders who buy within five seconds are at zero and every other group has a negative average. With the reallocation of transfers the first of these groups gains 2.6 percent, the purchases between five and sixty seconds are at zero and the later ones remain negative.

The accounts of the creator group are measured on trades. They do not include the fees that creators receive from the platform, the costs of preparing a launch, or payments outside the market. They show the position of these wallets in the flow of money. They do not show that creating coins is a profitable activity for whoever tries it, and we have no evidence from live operations of that kind.

## What we do not know

We cannot link wallets that belong to the same person. If a creator buys with ten wallets, one is counted as creator and nine as buyers of the creation block or as outsiders. The gains of outsiders who buy within a few seconds may therefore include wallets of the creator, and in that case the true result of independent buyers would be lower than the one in the table. The division of transferred tokens in proportion to balances is an assumption, and we show both versions for this reason. The sample covers two weeks of October 2026 on one platform, and 21.6 percent of the coins created in those days have a clean first hour. The hours without interruptions may differ from the others. As a partial check, the result of outsiders after the reallocation of transfers lies between −6.0 and −10.2 percent in the four quarters of the day.

## Data

[`01_accounts_by_role.csv.gz`](../data/01_accounts_by_role.csv.gz) contains the accounts by window, type of coin, outcome, role and hour. [`01_wallets_by_result.csv`](../data/01_wallets_by_result.csv) contains the distribution of the results of single wallets. The columns are described in the [dictionary](../data/DICTIONARY.md).
