# Study 6. Following wallets that look informed

## Question

In some launches a few wallets seem to buy the right coin in its first seconds too often to be lucky. If they know something in advance, following them could give an outsider the benefit of their knowledge. We test this idea, and we use it to show how much the answer depends on which coins are counted.

## Sample and definitions

Standard coins created during the recording. A winner is a coin that was not completed in the creation block and that later graduated. Only 1.6 percent of the coins with an early buyer in the first half are winners. Since winners have many more buyers, the share of winners among all early purchases is higher, 10.0 percent.

A suspect is a wallet that in the first half bought at least three winners within 60 seconds of their creation, that was not their creator, and whose share of winners among its early purchases is at least five times the average. The word is a label for this pattern. It is not evidence of inside information and we make no claim about the persons behind the wallets.

The rule selects 240 wallets. If winners were distributed at random among early purchases, about 80 would satisfy it. In the coins that they bought early, 66.5 percent became winners.

## Method

In the second half we take all the coins in which some wallet other than the creator bought within 60 seconds. When a suspect is among the buyers, we buy 0.1 SOL two blocks after its first purchase, and sell two blocks after its first sale. In the other coins we do the same with the first buyer. The comparison is made on all coins, and then separately on the coins that later graduated and on those that never did. The last division uses the future and cannot be used by anyone who trades.

## Results

The coins of the suspects keep graduating more often than the others. In the second half they bought 424 coins early, and 31.1 percent of these graduated, against 1.1 percent of the other coins. The pattern is therefore not an accident of the first half.

Following them does not pay. Table 1 shows that the 400 trades on all their coins have a mean return of −7.2 percent (2.9) and that 33.5 percent are ahead. Following the first buyer in the other coins returns −6.0 percent (0.3), and the difference between the two is smaller than its standard error.

**Table 1. Following wallets that look informed**

*Notes.* Standard coins created in the second half in which some wallet other than the creator bought within 60 seconds. Purchase of 0.1 SOL two blocks after the first suspect wallet, or after the first buyer in the other coins, and sale two blocks after its first sale. The reserve is the median amount on the curve when our order is executed, in SOL. The last column sells after one hour instead. Net returns in percent, standard errors in parentheses, clustered by hour.

|  | Trades | Reserve paid | Mean | Median | Won, % | Mean, sold after one hour |
|:--|--:|--:|--:|--:|--:|--:|
| *Coins bought early by a suspect wallet* | | | | | | |
| All coins | 400 | 30.3 | −7.2 (2.9) | −12.8 | 33.5 | −31.2 (7.4) |
| Only coins that graduated later | 110 | 61.2 | 29.2 (9.0) | 2.2 | 51.8 | 44.2 (26.5) |
| Only coins that never graduated | 290 | 24.3 | −21.0 (3.6) | −18.1 | 26.6 | −59.7 (2.6) |
| *Coins bought early by other wallets only* | | | | | | |
| All coins | 25,005 | 2.6 | −6.0 (0.3) | −4.4 | 14.1 | −16.4 (0.7) |
| Only coins that graduated later | 250 | 11.1 | 80.2 (21.7) | 8.4 | 56.0 | 339.4 (47.5) |
| Only coins that never graduated | 24,755 | 2.6 | −6.9 (0.2) | −4.4 | 13.7 | −20.0 (0.4) |

The reason is the price. A suspect buys 18 seconds after the creation in the median case, when the coin has already collected a large amount. Whoever follows it finds a reserve of 30.3 SOL in the median case, against 2.6 after the first buyers of the other coins. At the prices paid after a suspect, a buyer who holds to the end needs a probability of graduation of 34.0 percent on average, from equation (4) of the [definitions](00-definitions.md), and 27.5 percent of these coins graduate.

We can also ask whether the suspects know more than the reserve says. For each of their coins we take the share of graduations among all the coins bought at the same reserve, by interpolation between the levels of [study 13](13-graduation-odds.md). The average is 27.7 percent, almost equal to the 27.5 percent observed. The coins of the suspects graduate as often as the other coins that have collected the same amount of money. This calculation and the reserve paid were added after the declared test. The order of the suspect has a small effect on the price, which rises by 1.4 percent in the median case from the instant before its purchase to our execution.

![Figure 1](../figures/suspect-wallets.png)

**Figure 1.** Mean net return of a purchase made two blocks after a suspect wallet, or after the first buyer in the other coins, for all coins and for the two groups defined by what happened later. Bars are 95 percent confidence intervals from standard errors clustered by hour.

If the same calculation is limited to the coins that graduated, the average becomes 29.2 percent, as Figure 1 shows. Our first study of this idea was made by mistake on a list of graduated coins only, and its result looked excellent. In coins without any suspect the same mistake produces an even larger gain, 80.2 percent. The gain comes from the knowledge that the coin will graduate, and the suspects have nothing to do with it.

## An example

Consider 100 coins bought by following a suspect, with the averages of Table 1. About 28 of them graduate and return 29.2 percent each, for a total of 8.0 units if one unit is invested in each coin. The other 72 do not graduate and return −21.0 percent each, for a total of −15.2. The sum is −7.2 units on 100. A report that showed only the first group would contain correct numbers and a wrong conclusion.

## What we conclude

There are wallets whose early purchases predict graduation much better than chance. Their choice adds nothing to what the reserve already tells. They enter coins that have collected much money, which graduate often and are expensive, and at the same reserve their coins do not graduate more often than the others. A person who follows them pays for good odds that are not good enough. Some of these wallets may have private information, but it is not visible in the outcome of their coins once the price is taken into account.

## What we do not know

The selection rule is one of many possible rules, and we tested only this one. We cannot distinguish wallets that receive information from wallets that take part in the launch, or from traders who recognise good launches from their first trades. We also cannot see wallets that change their address after a few operations, which is what a person who wants to hide would do.

## Data

[`06_suspect_wallets.csv.gz`](../data/06_suspect_wallets.csv.gz) contains one row for each coin of the second half with an early buyer. The codes of the coins are different from those of the other files, so that the suspects cannot be traced through them.
