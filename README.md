# Who Profits from Memecoin Launches?

**Trade-level evidence on outside buyers.** onbyledger, December 2026

This repository contains a research paper, the fourteen studies on which it is based, and the anonymous data from which the results can be computed again. The question is whether an ordinary buyer, who has no part in the creation of a coin and no private information, can earn money on newly issued memecoins. We recorded the trades of a large launch platform on Solana for two weeks in October 2026, a total of 558,527 coins, and tested the strategies that are usually proposed to such a buyer. We did not find one with a reliable positive return.

The paper can be read as a [PDF](paper/who-profits-from-memecoin-launches.pdf) or as a [page on this site](paper/who-profits-from-memecoin-launches.md).

## Main results

We first measured the result of every wallet in the first hour of 59,698 coins. Creators gained 38.9 percent of what they spent. The wallets that bought in the block in which the coin was created gained 12.8 percent, or 36.5 percent if we follow the tokens that they moved to other wallets before selling. All the buyers who arrived later spent 1.65 million SOL and lost 133,200, which is 8.1 percent of their purchases. As a group they lost in every one of the 133 hours in which they traded. Of the 414,521 wallets that bought coins created by others, 20.3 percent finished with a gain.

**Figure 1. Result of all wallets by the time of their first purchase**

*Notes.* Result as a percentage of purchases, after the reallocation of transferred tokens. Standard coins not completed at birth. The three series use coins with a clean window of ten minutes, one hour and six hours. Bars are 95 percent confidence intervals from standard errors clustered by hour.

![Figure 1](figures/accounts-by-arrival.png)

We then simulated the strategies of an outside buyer, with fees, delay and the effect of the order on the price. A purchase of every coin one block after its creation, about a quarter of a second, loses 11.2 percent in an hour, with a standard error of 1.0. A purchase made before every other wallet would have a gain, but that place is not available to a person who reacts to the launch.

Several signals contain information, and the price already includes it. Coins that collect 40 SOL graduate to the open market in 26.1 percent of cases, and a buyer at that point needs 38.4 percent to break even. A simple model predicts graduation well, and the coins that it prefers lose more than the others. Some wallets repeat their gains from one week to the next, and those who copy them lose 3.8 percent per trade, because they buy after the wallet has moved the price and sell after it has sold.

The advantages that we can identify belong to the wallets that create coins and to those that appear to know about a launch before it is public. We did not test either position with live operations. We have no evidence that a new participant would obtain the same results, and we do not describe how launches are organised. In the European Union, for example, an offer of tokens to the public is subject to the requirements of [Regulation (EU) 2023/1114](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mica/article-4-offers-public-crypto-assets-other).

During the work we also obtained many results that were positive and wrong. A purchase that loses 11.2 percent on all the coins appears to gain 383.6 percent if it is measured only on the coins that later succeeded. The folder [`mistakes`](mistakes/README.md) describes these errors, their size and the way in which each one was found.

## Studies

Each study has its own file with the question, the sample, the method, the results, an example and the limits. The [common definitions](studies/00-definitions.md) explain how the market works and how the returns are computed.

**Table 1. The studies and their main results**

*Notes.* Returns are net of fees and price impact, in percent of the amount invested. The results of studies 1 and 11 and the first part of study 5 are measured on the operations of other wallets. All the others are simulated on recorded data.

| Study | Sample | Main result |
|:--|:--|:--|
| [1. Accounts of all wallets](studies/01-accounts-of-all-wallets.md) | 59,698 coins, first hour | Creators gained 38.9 percent of their purchases and wallets of the creation block 12.8. Later buyers lost 8.1. |
| [2. The first seconds](studies/02-first-seconds.md) | 59,627 coins | A purchase one block after the creation loses 11.2 percent in an hour. 2.3 percent of these purchases are ahead. |
| [3. Price rules during the launch](studies/03-price-rules.md) | 5,400 rules, 2,664 with enough trades | No rule has a reliable positive result. The best has a mean of 2.77 percent and a t-statistic of 1.01. |
| [4. Buying after graduation](studies/04-buying-after-graduation.md) | 7,790 coins | A purchase after five minutes loses 43.6 percent in an hour in later graduates and 51.3 in coins completed at birth. |
| [5. Copying profitable wallets](studies/05-copying-profitable-wallets.md) | 49,746 copies | Some wallets repeat their gains. Those who copy them lose 3.8 percent per trade. |
| [6. Following wallets that look informed](studies/06-copying-wallets-that-look-informed.md) | 400 coins | 31.1 percent of their coins graduate, and a follower loses 7.2 percent. |
| [7. Coins completed in the creation block](studies/07-coins-completed-at-birth.md) | 5,090 coins, 60 exit rules | All the averages are negative, with a share of winning trades of up to 74.6 percent. |
| [8. Buying after a jump](studies/08-buying-after-a-jump.md) | 1,172 coins, and 37 days of six large coins | New coins lose 17.0 percent in an hour. The large coins gain 41.2 percent in a week, but they were chosen because they are large today. |
| [9. A public channel of calls](studies/09-calls-channel.md) | 31 past calls and 92 live | 24 of the 31 past calls are ahead at the time displayed by the channel. Live, the average call lost 56.8 percent. |
| [10. Liquidity at the opening of the pool](studies/10-opening-liquidity.md) | 54 pools | After a day the median deposit has 12.3 percent of its value, and none is ahead. |
| [11. Providing liquidity to new coins](studies/11-providing-liquidity.md) | 668,520 positions | The best providers of the first period gain 0.20 percent in the second on small deposits and nothing on all their deposits. |
| [12. A grid of orders on large memecoins](studies/12-grid-on-large-coins.md) | Six coins, 1,065 days | The best of 16 versions has a Sharpe ratio of 0.87 in the first sample and −1.20 in the second. |
| [13. The odds of graduation and their price](studies/13-graduation-odds.md) | 2,089 coins at 40 SOL, 565 at 80 | The probability of graduation is below the one needed to break even at every level. At 40 SOL it is 26.1 percent against 38.4. |
| [14. Predicting graduation](studies/14-predicting-graduation.md) | 59,569 coins | A simple model has an area under the ROC curve of 0.95. The tenth of the coins with the best prediction loses 34.1 percent. |

## Contents of the repository

| Folder | Content |
|:--|:--|
| [`paper`](paper/) | The paper, in PDF and in Markdown |
| [`studies`](studies/) | The definitions and the fourteen studies |
| [`mistakes`](mistakes/README.md) | The errors that we made, most of which produced false profits |
| [`data`](data/DICTIONARY.md) | Twenty-five anonymous tables and their dictionary |
| [`figures`](figures/) | The figures of the paper and of the studies |

The dictionary of the data describes every column and explains how to compute the averages and the standard errors. The programs that we used are not included, and the methods are described in words and formulas. Coins and wallets have random codes. We do not publish addresses, names of coins or the name of the channel that we studied, and the data are not meant to identify any person.

## Limits

The main sample covers two weeks on one platform, and other periods can be different. The returns of the strategies are simulated, on the assumption that a purchase of 0.1 SOL would not have changed the behaviour of the others. A wallet is not a person, and some of the wallets that we count as outside buyers may belong to creators. The section on limitations of the paper discusses these points, and every study lists its own. We cannot exclude an advantage that we did not think of.

## Earlier versions

The version published on 25 December 2026 computed the price of a coin on the open market from the SOL balance of its pool. It left out the 17.58 SOL that the platform sets aside for every standard coin and counts in the price, so that the prices after graduation were too low, above all in the pools that were almost empty. The mean return of a purchase one hour after graduation, held for an hour, was −13.9 percent in later graduates and is now −7.5. The conclusions are the same. The file on [data that misled us](mistakes/05-data-that-misled.md) describes the error and gives the main results before and after the correction.

A shorter version of this page was published on 24 December 2026. It reported results from several smaller samples collected since August, and some of those samples no longer exist. The calculations were repeated for the present version, and where the numbers differ the present ones replace them. The largest change concerns the purchase after a sudden rise of the price. That page reported an average gain of 22 percent on 151 trades held for three days, which came from five of them, in a list of coins that were still traded. The new sample includes the coins that disappeared, and its 1,172 trades have an average loss of 17.0 percent after one hour.

## Citation and licence

onbyledger. 2026. *Who Profits from Memecoin Launches? Trade-Level Evidence on Outside Buyers.* Working paper, December 2026.

The text, the figures and the data can be shared and adapted with credit under the [CC BY 4.0](LICENSE) licence. Nothing in this repository is investment advice.

Related repositories: [Why most edges die](https://github.com/onbyledger/why-most-edges-die) and [backtest-lie-detector](https://github.com/onbyledger/backtest-lie-detector).
