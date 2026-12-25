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

The value $\bar p$ given to unsold tokens matters, because many wallets still hold tokens and the last price is not available to all of them. We use the average price that all holders would receive if they sold together. On the curve this is the reserve divided by the tokens in circulation, and in the pool it is the SOL balance divided by the total supply. With this choice the results of all wallets of a coin add up to minus the fees and minus the loss on liquidation, and no wallet is credited with money that is not there.

Wallets are divided by the time of their first purchase in the coin, as explained in the [common definitions](00-definitions.md). One difficulty is that tokens can be moved between wallets outside the market. The recording shows trades and not transfers. A wallet that sells tokens it never bought must have received them, and the wallet that bought them appears to have paid for nothing. In our accounts the first wallet has a negative balance of tokens, valued at the same price $\bar p$, so that the sums do not change. We show two versions. In the first, each trade is attributed to the wallet that made it. In the second, the proceeds of wallets that never bought are given back to the buyers in the same coin. When the amount of tokens sold equals the balance missing from one buyer, to one part in one hundred thousand, the sale is assigned to that buyer. Otherwise it is divided in proportion to the missing balances. Exact matches account for 30,571 of the 62,124 SOL involved.

The pool of a graduated coin appears in the recording after a delay, with a median of 31 seconds for coins that graduated after the creation block. For those seconds we know only the net change of the pool, which is reported as unattributed.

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

Table 2 gives the accounts for the first hour. All wallets together bought 1,973,544 SOL and lost 49,365 SOL, or 2.50 percent of what they bought. Fees explain 45,771 SOL of this amount and the liquidation of unsold tokens the rest.

**Table 2. Accounts of all wallets in the first hour**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only". The sample has 59,698 coins with a clean first hour, without those completed in the creation block, in 134 hours.

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Creator | 53,918 | 43.0 | 79,497 | 30,808 | 38.8 (1.4) | 31,629 | 39.8 (1.3) |
| Creation block | 92,267 | 42.7 | 127,673 | 14,709 | 11.5 (1.4) | 45,771 | 35.8 (2.8) |
| Within 5 seconds | 278,859 | 34.0 | 185,847 | 70 | 0.0 (0.5) | 4,638 | 2.5 (0.5) |
| 5 to 60 seconds | 631,110 | 30.8 | 397,792 | −9,579 | −2.4 (0.6) | −1,284 | −0.3 (0.5) |
| 1 to 10 minutes | 745,977 | 28.6 | 471,346 | −34,250 | −7.3 (0.6) | −27,038 | −5.7 (0.5) |
| After 10 minutes | 195,885 | 26.1 | 116,942 | −12,809 | −11.0 (0.7) | −10,885 | −9.3 (0.7) |
| Pool only | 425,122 | 28.5 | 478,201 | −82,621 | −17.3 (0.9) | −77,405 | −16.2 (0.9) |
| All outsiders | 2,276,953 | 29.6 | 1,650,128 | −139,191 | −8.4 (0.3) | −111,975 | −6.8 (0.3) |
| Tokens received | 63,126 | 96.9 | 0 | 62,124 |  | 0 |  |
| Unattributed | 625 | 32.6 | 116,246 | −17,815 | −15.3 (1.5) | −14,854 | −12.8 (1.4) |
| Total | 2,486,889 | 32.1 | 1,973,544 | −49,365 | −2.5 (0.0) | −49,365 | −2.5 (0.0) |

The loss is not shared equally. Creators gained 30,808 SOL on purchases of 79,497, which is 38.8 percent with a standard error of 1.4. Wallets that bought in the creation block gained 11.5 percent from their own trades, and 35.8 percent once the tokens they passed to other wallets are taken into account. After the first block the result decreases with the delay. It is close to zero for purchases within five seconds, −2.4 percent for purchases between five and sixty seconds, −7.3 percent between one and ten minutes, and −17.3 percent for wallets that buy only in the pool. Outsiders as a whole bought 1,650,128 SOL and lost 139,191, or 111,975 with the reallocation of transfers. The sign is stable over time. Creators as a group were ahead in 132 of 134 hours. Outsiders lost in all the 133 hours in which they traded, and in 131 of them after the reallocation of transfers. In Table 2 the total of the fees and the gain of the creation block with transfers happen to be the same number after rounding.

![Figure 1](../figures/accounts-by-arrival.png)

**Figure 1.** Result of all wallets as a percentage of their purchases, by the time of the first purchase in the coin, after the reallocation of transferred tokens. Standard coins not completed in the creation block. The three series use coins with a clean window of ten minutes, one hour and six hours. Bars are 95 percent confidence intervals from standard errors clustered by hour.

Figure 1 compares the three horizons. The order of the groups does not change, and Table 3 gives the values. The ten-minute sample is the largest, with 5,721,285 wallet and coin pairs from 307 hours. The six-hour sample comes from 21 hours only and its standard errors are wide.

**Table 3. Accounts over ten minutes and six hours**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only". The six-hour sample tolerates recording gaps of up to one minute.

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. First ten minutes* | | | | | | | |
| Creator | 150,814 | 44.8 | 225,824 | 84,195 | 37.3 (0.7) | 85,689 | 37.9 (0.7) |
| Creation block | 268,504 | 43.1 | 376,628 | 56,624 | 15.0 (0.7) | 125,473 | 33.3 (1.2) |
| Within 5 seconds | 802,355 | 33.6 | 528,277 | −7,687 | −1.5 (0.3) | 4,197 | 0.8 (0.2) |
| 5 to 60 seconds | 1,829,545 | 29.8 | 1,048,202 | −67,161 | −6.4 (0.4) | −46,900 | −4.5 (0.3) |
| 1 to 10 minutes | 2,053,207 | 23.9 | 1,030,743 | −164,628 | −16.0 (0.3) | −149,970 | −14.5 (0.2) |
| Pool only | 474,187 | 23.0 | 432,766 | −130,779 | −30.2 (0.8) | −120,613 | −27.9 (0.8) |
| All outsiders | 5,159,294 | 27.4 | 3,039,989 | −370,254 | −12.2 (0.2) | −313,286 | −10.3 (0.2) |
| Tokens received | 141,386 | 95.9 | 0 | 132,345 |  | 0 |  |
| Unattributed | 1,287 | 45.5 | 73,893 | −7,741 | −10.5 (2.2) | −2,854 | −3.9 (2.3) |
| Total | 5,721,285 | 30.3 | 3,716,333 | −104,832 | −2.8 (0.0) | −104,832 | −2.8 (0.0) |
| *Panel B. First six hours* | | | | | | | |
| Creator | 11,852 | 41.8 | 17,896 | 6,683 | 37.3 (2.2) | 7,033 | 39.3 (2.2) |
| Creation block | 20,943 | 41.3 | 28,912 | 3,550 | 12.3 (3.2) | 11,852 | 41.0 (7.2) |
| Within 5 seconds | 65,330 | 32.5 | 43,224 | 93 | 0.2 (1.4) | 1,205 | 2.8 (1.2) |
| 5 to 60 seconds | 144,799 | 29.0 | 91,195 | −2,780 | −3.0 (1.0) | −138 | −0.2 (0.9) |
| 1 to 10 minutes | 179,378 | 27.8 | 127,781 | −7,628 | −6.0 (1.1) | −5,044 | −3.9 (0.9) |
| After 10 minutes | 53,684 | 27.7 | 36,005 | −2,120 | −5.9 (1.6) | −1,546 | −4.3 (1.6) |
| Pool only | 151,929 | 29.3 | 196,815 | −21,596 | −11.0 (1.4) | −19,618 | −10.0 (1.5) |
| All outsiders | 595,120 | 29.0 | 495,019 | −34,032 | −6.9 (0.8) | −25,140 | −5.1 (0.7) |
| Tokens received | 18,544 | 97.6 | 0 | 18,419 |  | 0 |  |
| Unattributed | 182 | 34.6 | 58,620 | −8,119 | −13.9 (1.6) | −7,251 | −12.4 (1.6) |
| Total | 646,641 | 31.6 | 600,448 | −13,499 | −2.2 (0.1) | −13,499 | −2.2 (0.1) |

Table 4 separates coins by what happened later. This division uses information that a buyer does not have, and it is useful only to understand where the averages come from. In coins that did not graduate, which are 99.0 percent of the sample, outsiders lost 9.4 percent. In the few coins that graduated, early outsiders gained between 24 and 40 percent, and the wallets that bought in the pool after graduation lost 82,621 SOL. Their losses are larger than the gains of all the earlier outsiders in the same coins, which are 28,642 SOL.

**Table 4. Accounts in the first hour, by later outcome**

*Notes.* Standard coins. A pair is one wallet in one coin. Amounts are in SOL. The result is sales minus purchases minus fees plus the value of tokens still held, and the percentage is relative to purchases. In the last two columns, tokens sold by wallets that never bought them are credited to the buyers they came from. Standard errors in parentheses, clustered by hour. Outsiders are the five groups from "Within 5 seconds" to "Pool only".

| First purchase | Pairs | Ahead, % | Bought | Result | % | With transfers | % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Coins that did not graduate within the hour* | | | | | | | |
| Creator | 53,349 | 42.7 | 75,942 | 24,155 | 31.8 (0.7) | 24,499 | 32.3 (0.7) |
| Creation block | 89,381 | 42.0 | 113,623 | 15,525 | 13.7 (1.0) | 19,163 | 16.9 (1.1) |
| Within 5 seconds | 265,949 | 32.6 | 169,256 | −6,506 | −3.8 (0.4) | −2,970 | −1.8 (0.4) |
| 5 to 60 seconds | 570,923 | 28.4 | 326,640 | −26,685 | −8.2 (0.4) | −21,243 | −6.5 (0.4) |
| 1 to 10 minutes | 609,522 | 25.2 | 327,617 | −39,444 | −12.0 (0.3) | −35,547 | −10.9 (0.3) |
| After 10 minutes | 155,482 | 22.2 | 86,641 | −12,576 | −14.5 (0.3) | −11,579 | −13.4 (0.3) |
| All outsiders | 1,601,876 | 27.3 | 910,153 | −85,211 | −9.4 (0.3) | −71,340 | −7.8 (0.2) |
| Tokens received | 33,742 | 95.0 | 0 | 17,918 |  | 0 |  |
| Total | 1,778,348 | 29.7 | 1,099,718 | −27,613 | −2.5 (0.0) | −27,613 | −2.5 (0.0) |
| *Panel B. Coins that graduated within the hour, after the creation block* | | | | | | | |
| Creator | 569 | 74.7 | 3,555 | 6,653 | 187.2 (30.3) | 7,130 | 200.6 (29.4) |
| Creation block | 2,886 | 63.1 | 14,050 | −816 | −5.8 (7.8) | 26,607 | 189.4 (17.2) |
| Within 5 seconds | 12,910 | 64.5 | 16,591 | 6,576 | 39.6 (4.1) | 7,607 | 45.9 (4.2) |
| 5 to 60 seconds | 60,187 | 53.2 | 71,152 | 17,105 | 24.0 (3.7) | 19,959 | 28.1 (3.9) |
| 1 to 10 minutes | 136,455 | 43.7 | 143,729 | 5,194 | 3.6 (1.7) | 8,509 | 5.9 (2.0) |
| After 10 minutes | 40,403 | 41.0 | 30,301 | −234 | −0.8 (2.6) | 694 | 2.3 (2.6) |
| Pool only | 425,122 | 28.5 | 478,201 | −82,621 | −17.3 (0.9) | −77,405 | −16.2 (0.9) |
| All outsiders | 675,077 | 35.2 | 739,975 | −53,980 | −7.3 (0.6) | −40,635 | −5.5 (0.6) |
| Tokens received | 29,384 | 99.1 | 0 | 44,206 |  | 0 |  |
| Unattributed | 625 | 32.6 | 116,246 | −17,815 | −15.3 (1.4) | −14,854 | −12.8 (1.3) |
| Total | 708,541 | 38.0 | 873,826 | −21,752 | −2.5 (0.1) | −21,752 | −2.5 (0.1) |

The picture for single wallets is similar. In Table 5 we add the results of each wallet over all the coins it bought in the sample, leaving out the coins it created. Of 414,521 wallets, 20.1 percent are ahead. The median result is −0.074 SOL. Wallets that bought one coin lost 14.1 percent, and the loss becomes smaller with activity. The 107 wallets with more than one thousand coins are at break-even as a group, and 63.6 percent of them are ahead. Gains are concentrated. The best one percent of wallets by result take 57.4 percent of all gains.

**Table 5. Wallets by number of coins bought**

*Notes.* First hour of standard coins. The creator of a coin is excluded from that coin, and wallets that only sold tokens received from others are excluded. Amounts in SOL, without the reallocation of transferred tokens.

| Coins bought | Wallets | Ahead, % | Bought | Result | Result, % |
|:--|--:|--:|--:|--:|--:|
| 1 | 206,250 | 20.3 | 200,006 | −28,202 | −14.1 |
| 2 to 5 | 142,652 | 18.2 | 262,695 | −38,709 | −14.7 |
| 6 to 20 | 47,784 | 22.1 | 325,569 | −34,237 | −10.5 |
| 21 to 100 | 15,871 | 25.4 | 485,608 | −18,747 | −3.9 |
| 101 to 1,000 | 1,857 | 40.7 | 334,614 | −4,569 | −1.4 |
| More than 1,000 | 107 | 63.6 | 169,309 | −17 | 0.0 |
| All | 414,521 | 20.1 | 1,777,801 | −124,482 | −7.0 |

## What we conclude

In the first hour of a standard coin, money moves from wallets that arrive later to wallets that were present when the coin was created. Measured over all coins, the average outsider loses more than the fees, and the loss grows with the delay. The average is negative for every group of outsiders except those who buy within five seconds, who are close to zero.

The accounts of the creator group are measured on trades. They do not include the fees that creators receive from the platform, the costs of preparing a launch, or payments outside the market. They show the position of these wallets in the flow of money. They do not show that creating coins is a profitable activity for whoever tries it, and we have no evidence from live operations of that kind.

## What we do not know

We cannot link wallets that belong to the same person. If a creator buys with ten wallets, one is counted as creator and nine as buyers of the creation block or as outsiders. The gains of outsiders who buy within a few seconds may therefore include wallets of the creator, and in that case the true result of independent buyers would be lower than the one in the table. The division of transferred tokens in proportion to balances is an assumption, and we show both versions for this reason. The sample covers two weeks of October 2026 on one platform, and 21.6 percent of the coins created in those days have a clean first hour. The hours without interruptions may differ from the others. As a partial check, the result of outsiders after the reallocation of transfers lies between −6.3 and −10.6 percent in the four quarters of the day.

## Data

[`01_accounts_by_role.csv.gz`](../data/01_accounts_by_role.csv.gz) contains the accounts by window, type of coin, outcome, role and hour. [`01_wallets_by_result.csv`](../data/01_wallets_by_result.csv) contains the distribution of the results of single wallets. The columns are described in the [dictionary](../data/DICTIONARY.md).
