# Data that misled us

## The error

In the cases of this file the calculation was right and the data did not contain what we thought. These errors are harder to see, since nothing in the result says that something is missing.

## The wrong formula for a type of coin

About 32 percent of the coins that could be bought with SOL in our recording belong to a special mode, in which an automatic agent trades during the first day and changes the balances of the curve. The reserve is published in the same way as for the other coins, and the formula of the standard curve gives a price that looks reasonable. For these coins it is wrong. With the standard formula the purchase of Table 1 has a median return of −3.1 percent, and with the true balances the median is −71.1 percent. The two averages are closer, −5.4 against −8.6 percent, and an analysis of the averages alone would not have shown the problem.

**Table 1. One strategy measured with different errors**

*Notes.* Purchase of 0.1 SOL one block after the creation and sale after one hour, standard coins with a clean window. The two rows with a stop sell as soon as the price is 20 percent below the purchase, or after one hour. Net returns in percent, standard errors in parentheses, clustered by hour.

| Calculation | Coins | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| Correct calculation | 59,627 | −11.2 (1.0) | −8.6 | 2.3 |
| *Error in the choice of the coins* | | | | |
| Only coins that later graduated | 554 | 383.6 (100.2) | −33.1 | 35.7 |
| Only coins still traded after five minutes | 29,023 | −10.2 (2.2) | −13.5 | 4.5 |
| *Error in the price of purchase* | | | | |
| Filled before all the other buyers | 59,627 | 9.6 (1.4) | −2.5 | 7.0 |
| No commissions and no price impact | 59,627 | −8.8 (1.1) | −6.3 | 6.0 |
| *Error in the price of sale* | | | | |
| Sold at the highest price of the hour | 59,627 | 33.3 (1.9) | −2.2 | 37.0 |
| Stop at −20 percent, filled two blocks later | 59,627 | −8.3 (0.8) | −8.4 | 2.6 |
| Stop at −20 percent, filled exactly at −20 | 59,627 | −6.6 (0.9) | −8.6 | 1.9 |
| *Two errors together* | | | | |
| Before all the others, only coins that graduated | 554 | 925.8 (143.4) | 10.1 | 55.4 |
| Highest price, only coins that graduated | 554 | 1,655.1 (144.0) | 993.3 | 100.0 |
| *Special-mode coins* | | | | |
| Correct price | 32,923 | −8.6 (1.6) | −71.1 | 27.7 |
| Price computed with the formula of standard coins | 32,923 | −5.4 (0.3) | −3.1 | 0.5 |

We found the difference by comparing the price implied by the formula with the price of each recorded trade. After that we classified all the coins by this comparison, and the main results of this folder refer only to coins whose trades agree with the formula.

## A reserve that was missing from the price

The first version of this work, published on 25 December 2026, computed the price of a coin after graduation as the SOL balance of its pool divided by the tokens. This is the usual rule for a pool of this type. Since July 2026, however, the platform sets aside 17.58 SOL of every standard coin that graduates and continues to count them in the price, as the [common definitions](../studies/00-definitions.md) explain. We did not know this rule, and all our prices were too low in the pools of standard coins.

The error depends on how much SOL is in the pool. A pool that still has 300 SOL uses an effective reserve of 317.58, and the price is 6 percent higher than the one we computed. A pool with 2 SOL has about 898 million tokens. The balance alone gives a price of 0.0022 SOL per million tokens, and the exchange uses 0.0218, almost ten times as much. Table 2 compares the two calculations with the recorded trades. With the balance alone the price agrees with 7.5 percent of the trades of standard coins, and with the effective reserve it agrees with 99.2 percent.

**Table 2. The price of the pool computed in two ways and the recorded trades**

*Notes.* Trades of at least 0.05 SOL in the pools of the October recording. The reserve implied by the amounts of each trade is compared with the SOL balance of the pool before the trade and with the effective reserve estimated from the earlier trades of the same coin. The median differences are in percent of the computed reserve and are equal to the differences between the prices. The columns "Within 1.1" give the percentage of the trades whose difference is smaller than 1.1 percent in absolute value.

| SOL in the pool | Trades | Balance only, purchases | Balance only, sales | Within 1.1 | Effective reserve, purchases | Effective reserve, sales | Within 1.1 |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Standard coins* | | | | | | | |
| Under 1 | 3,324 | 4,423.9 | 3,263.5 | 0.0 | 0.00 | 0.00 | 86.6 |
| 1 to 5 | 48,398 | 530.7 | 484.0 | 0.0 | 0.00 | 0.00 | 96.1 |
| 5 to 20 | 626,921 | 116.6 | 135.9 | 0.0 | 0.00 | 0.00 | 99.0 |
| 20 to 60 | 2,596,735 | 38.8 | 43.6 | 0.0 | 0.00 | 0.00 | 99.1 |
| 60 to 150 | 7,656,312 | 17.5 | 17.1 | 0.2 | 0.01 | 0.01 | 99.0 |
| Over 150 | 10,159,655 | 4.8 | 4.8 | 15.5 | 0.00 | 0.00 | 99.5 |
| All | 21,091,345 |  |  | 7.5 |  |  | 99.2 |
| *Panel B. Special-mode coins* | | | | | | | |
| Under 1 | 25,928 | −0.9 | −1.0 | 51.1 | 0.01 | 0.03 | 87.5 |
| 1 to 5 | 24,742 | −0.5 | −0.9 | 54.6 | 0.01 | 0.01 | 82.8 |
| 5 to 20 | 10,960 | −2.6 | −2.3 | 42.0 | 0.01 | 0.01 | 75.3 |
| 20 to 60 | 5,000 | −2.4 | −2.2 | 38.9 | 0.00 | 0.00 | 73.6 |
| 60 to 150 | 2,787 | −3.6 | −4.1 | 29.0 | 0.00 | 0.00 | 86.9 |
| Over 150 | 2,933 | −0.7 | −1.6 | 49.3 | 0.00 | 0.00 | 98.2 |
| All | 72,350 |  |  | 49.1 |  |  | 83.5 |

Table 3 shows what changed in the results. The largest changes concern purchases made when most of the money had already left the pool. The mean return of a purchase made one hour after graduation and held for an hour was −13.9 percent in later graduates and −31.1 percent in coins completed at birth, and is now −7.5 and −8.2. No average in the table changed its sign. In the other tables of the publication four averages near zero did, together with two medians in samples that contain only coins that later graduated. The largest of the four is the result of the wallets of the creation block in the coins that graduated within the hour, which went from −5.8 to 6.2 percent, with a standard error of 7.5. The conclusions of the studies are the same.

**Table 3. Main results in the first version and after the correction**

*Notes.* In percent, except for the number of rules. The two columns are computed with the same formulas from the data files of the two versions. The first version was published on 25 December 2026, and its files are in the history of the repository. Averages are net returns after fees and price impact.

| Result | First version | Corrected |
|:--|--:|--:|
| *Panel A. Studies 1 to 3* | | |
| Outside buyers in the first hour, result as a percentage of purchases | −8.4 | −8.1 |
| Wallets that buy only in the pool, first hour | −17.3 | −16.8 |
| Purchase one block after the creation, one hour, mean | −11.8 | −11.2 |
| Price rules with a positive mean in both halves, number | 12 | 19 |
| Best price rule over the whole sample, mean | 2.2 | 2.8 |
| *Panel B. Studies 4, 7 and 8* | | |
| Purchase five minutes after graduation, one hour, mean, later graduates | −45.5 | −43.6 |
| The same, coins completed at birth | −51.1 | −51.3 |
| Purchase one hour after graduation, one hour, mean, later graduates | −13.9 | −7.5 |
| The same, coins completed at birth | −31.1 | −8.2 |
| The same, special-mode coins | −80.7 | −5.5 |
| Median price one hour after graduation, percentage of the opening price, later graduates | 1.9 | 7.5 |
| The same, coins completed at birth | 0.1 | 4.5 |
| Coins that lose half of their price in one block, later graduates | 48.9 | 37.5 |
| The same, coins completed at birth | 80.8 | 75.8 |
| Best of 60 exit rules, mean, coins completed at birth | −1.9 | −1.6 |
| Purchase after a rise of 30 percent, one hour, mean | −17.2 | −17.0 |
| *Panel C. Studies 5, 6 and 10* | | |
| Copies of wallets with a good record, mean | −4.0 | −3.8 |
| Purchases after a wallet that looks informed, mean | −10.5 | −7.2 |
| Deposit at the opening of the pool, median value after one day, percentage of the initial value | 10.9 | 12.3 |

While correcting the formula we found a second error in the same program. A sale in the pool was computed as if the SOL of our own purchase had already left it, while on the curve the purchase correctly remained inside. In a pool with much money the difference is negligible. In special-mode coins, whose pools contain 0.09 SOL in the median case when we first see them, a position of 0.1 SOL appeared to lose 80.7 percent in an hour, and the correct average is a loss of 5.5 percent.

We found the first error while reading study 10 again. The pools of that study opened with 67.41 SOL, and the curve had collected 85. The missing amount led us to the documentation of the exchange and then to the recorded trades. The other errors of this folder created gains that we did not believe, and we looked for their cause. This one created larger losses, which agreed with the other results, and we did not question it. The comparison between the computed prices and the recorded trades had been made for the curve and never for the pools.

After the correction we repeated the comparison on the original recording, without our own tables, in six random hours of each day. The amount set aside is present in the two groups of standard coins, on every day and in pools of every size, and it is absent in special-mode coins. In 739,560 trades of at least 1 SOL we also compared the amount that the wallet paid or received with the one predicted by the formula. The difference is smaller than 2 percent in 99.7 percent of the trades of coins completed at birth, in 96.8 percent of those of later graduates and in 90.5 percent of those of special-mode coins.

## Interruptions in the recording

Our recording has 873 interruptions of more than five blocks. The files of an interrupted period look normal, because they contain trades before and after it. We measured the problem on a part of the recording by checking that the balance left by each trade is the starting balance of the next. Inside the stretches that we call clean the check succeeds in 99.8 percent of cases, and across an interruption in 65.5 percent. If coins with an interruption are included, and their last recorded price is used as the final price, the mean return of coins that did not graduate changes from −14.9 to −15.7 percent. In this case the effect is small. For the accounts of single wallets it is not, because a missing sale turns a gain into a loss.

## Tokens that move outside the market

A list of trades does not contain transfers. A wallet that buys in the creation block and moves its tokens to a second wallet appears to have bought and never sold, and the second appears to have sold tokens from nowhere. In study 1 the wallets of the creation block have a result of 12.8 percent if we look only at their own trades and of 36.5 percent when the tokens they passed on are followed.

In correcting this error we made another one. We gave the proceeds of the transferred tokens back to the original buyers and forgot to remove them from the wallets that had received the tokens, so that they were counted twice. The total of all wallets became positive, 0.74 percent of the purchases. A market in which every trade pays a commission cannot give a gain to all its participants together, and this contradiction revealed the error. In the corrected version the total loss is 44,760 SOL, of which 43,013 are commissions.

## Messages edited after their publication

The history of the channel in study 9 showed the time of the first version of each message and the text of the last. In 24 of 31 calls the message had been edited. With the displayed time 24 calls were ahead, and with the time at which the address was certainly readable 9 of 25. The public page of the channel marks the messages that have been edited, and in our first count we did not read the mark.

## Errors of earlier analyses

The following errors come from analyses made between August and October 2026. The data no longer exist and the numbers come from our notes, so they cannot be checked.

A public interface that gives the highest market value reached by each coin returned, for some coins that had certainly graduated, a value lower than the one at their creation. A filter based on that field would have excluded some of the successful coins.

A program that counted new pools on another network reported zero for a whole day. The servers had refused the request, and the program treated the absence of an answer as an answer equal to zero. We discovered it by repeating the same request on past days in which there certainly were new pools, and it returned zero as well.

A simulation that ran for some days did not save the size of each position. When it closed positions of 0.25 or 0.50 SOL it compared the proceeds with a default size of 0.10, and reported gains of 140 and 400 percent that did not exist. The proceeds had been recorded separately, so the correct results could be computed again.

A count of failed transactions on the platform gave a rate of about 80 percent, and we first concluded that our own orders would fail as often. We then looked at a small number of these failures. Most of them came from programs that compete for the first place in a coin and cancel their own order when they arrive late, a situation different from ours. The number was correct and answered a different question.

## How to avoid it

Data should be checked against a relation that must hold whatever the result. In this research the most useful checks were three. The price given by the formula has to agree with the price of the trades, in every market in which the formula is used. The balance after a trade has to be the balance before the next one. The results of all the wallets have to add up to a loss that is explained by the commissions. A missing answer should be recorded as missing, and the original quantities should be saved together with the results computed from them.
