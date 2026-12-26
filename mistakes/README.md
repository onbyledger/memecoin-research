# Mistakes

During this research we obtained several results that looked very good and were wrong. Each of them came from an error of ours or from data that did not mean what we thought. We describe them here because the same errors are easy to make, and because their size can be measured. In most cases the strategy is the same and only the calculation changes. One error went in the opposite direction, made the losses larger, and was in the first version of this work. It is described in the [fifth file](05-data-that-misled.md) with the results before and after the correction.

Table 1 lists the results that did not survive a correction, with the study in which each one is discussed. The five files of this folder group the errors by type and explain how each was found and how it can be avoided.

**Table 1. Results that disappeared after a correction**

*Notes.* The numbers in the first column refer to the studies. All results are simulated except those of study 11. The first result of study 8 belongs to an older sample that no longer exists and cannot be computed again.

| Study | Error | First result | Result after the correction |
|:--|:--|:--|:--|
| 2 | Order filled before the other buyers of the first block | 9.6 percent | −11.2 percent |
| 3 | Purchases on a curve already completed | best rule 12,942 percent | best rule 2.8 percent, t-statistic 1.01 |
| 5 | Wallets judged on the same period used to choose them | 0.8 percent | −3.8 percent |
| 6 | Only coins that later graduated | 29.2 percent | −7.2 percent |
| 8 | A small sample with five large gains | 22 percent on 151 trades | −17.0 percent on 1,172 trades |
| 9 | Edited messages with their original time | 24 of 31 calls ahead | 9 of 25 calls ahead |
| 11 | Only small deposits of the chosen wallets | 172 SOL | −4 SOL |
| 12 | Best of 16 versions in the first sample | Sharpe ratio 0.87 | Sharpe ratio −1.20 |

| File | Content |
|:--|:--|
| [Conditioning on the outcome](01-conditioning-on-the-outcome.md) | Samples that contain only the coins that succeeded |
| [Fills that could not happen](02-fills-that-could-not-happen.md) | Orders executed at a time or at a price that was not available |
| [Averages and percentages](03-averages-and-percentages.md) | Statistics that are correct and lead to the wrong conclusion |
| [Selection and multiple testing](04-selection-and-multiple-testing.md) | Choosing the best of many results, and filters that hide losses |
| [Data that misled us](05-data-that-misled.md) | Wrong formulas, a reserve missing from the price, missing records, edited messages |

Some errors belong to analyses made between August and October 2026 whose data no longer exist. They are described when they are useful, and the text says that their size cannot be computed again.
