# Selection and multiple testing

## The error

When many strategies are tried, the best result is good in part because it is the best of many. The same happens when we choose wallets, coins or parameters by their past performance. The chosen object has had both skill and luck, and only the first can be expected to continue. The literature on this subject is large, and the paper of this repository cites the main references.

## The best of many rules

In study 3 we tried 5,400 rules and 2,664 of them had enough trades in both halves. The rule with the highest mean in the first half gained 3.3 percent per trade on 152 trades. In the second half the same rule had a mean of −2.6 percent on 242. A reader who saw only the first number, without the number of rules that had been tried, could not know that it was the best of thousands.

A simple calculation gives an idea of what luck alone can produce. If 2,664 rules had no value and independent results, about 61 of them would have a t-statistic above 2 in a given half, and one or two would have it in both. The rules are not independent, because they trade the same coins, but the order of magnitude shows why a single good result has little meaning. In our case no rule reached a t-statistic of 2 in either half, since commissions and falling prices pull most of the averages below zero.

The same reasoning has a limit that we have seen in the previous files. The two wrong versions of the test had 360 and 594 rules with a t-statistic above 3 in both halves. Statistical tests are designed to recognise luck and cannot recognise an error in the calculation. In our experience a very large t-statistic was more often the sign of an error than of a discovery.

## The best of a few versions

The number of attempts does not need to be large. In study 12 we compared 16 versions of a grid on the years from 2021 to 2023. The best had a Sharpe ratio of 0.87. On the following 1,065 days its Sharpe ratio was −1.20. We ran six versions on the second sample, and the one with the least negative Sharpe ratio there had lost money in the first.

## Choosing people

The selection of wallets follows the same rule. In study 5 we chose wallets by the average return of a simulated copy in the first half. By construction all of them had a positive average in that half. In the second half their copies lost 5.4 percent on average, and the stricter the selection was, the worse was the result. Copies of wallets whose past copies had earned more than 20 percent lost 10.1 percent, and those of the best 50 lost 16.1. The highest past averages belong to wallets with few copies and one or two extraordinary gains.

## A filter that removes the losses

Selection can also enter through a condition that seems technical. In study 11 the rule for choosing good liquidity providers considered only deposits between 0.5 and 50 SOL, because larger sizes were not of interest to us. In the second period the chosen wallets had gained 172 SOL. With all their deposits the result was −4 SOL. The wallets had made their large losses on large deposits, and the filter had removed them. We discovered it when we studied the best of these wallets in detail and its total did not match the sum of its operations.

## Choosing coins that still exist

The six large coins of studies 8 and 12 were chosen because they are large today. For the grid this choice favours the strategy, and the result is negative in any case. For purchases after a jump it produces a positive average that we cannot trust, because a coin that jumped and then disappeared is not in the list. The correct sample would contain all the coins that were large at each date in the past, and we do not have it.

## Trades that are not independent

The standard error of an average is correct only if the observations are independent. Many copies of study 5 concern the same coins in the same minutes. Treating them as independent gives a standard error of 0.14 percent, and resampling whole hours gives 0.22. For the purchases after a jump in large coins, which are concentrated in a few weeks, the standard error at seven days rises from 12.2 to 19.0 percent, and the t-statistic falls from 3.4 to 2.2.

## How to avoid it

Every result should be accompanied by the number of attempts that were made. The rule and the sample should be written down, with a date, before the calculation, and the part of the data used to choose should be separate from the part used to judge. Changes made later should be declared. In this research the declared rules are those of studies 2, 3, 5, 6, 7, 8, 13 and 14, and each text says where we departed from them. When a group is chosen by past results, all its later operations have to be counted, including those outside the filter that was used to choose it.
