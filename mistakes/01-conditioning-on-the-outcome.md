# Conditioning on the outcome

## The error

A sample is conditioned on the outcome when a coin enters it because of something that happened after the simulated purchase. With new coins this is easy to do without noticing. Lists of tokens, price pages and most public data sets contain the coins that reached the open market, and a new coin reaches it in about one case out of a hundred. Let $R$ be the return of a purchase and $G$ the event that the coin later graduates. Then

$$
E[R]=\Pr(G)\,E[R\mid G]+(1-\Pr(G))\,E[R\mid \text{not }G] \tag{1}
$$

A sample of graduated coins measures $E[R\mid G]$. If the probability of $G$ is one percent, this number has almost no relation with $E[R]$, which is what a buyer receives.

## How large it is

Table 1 applies several errors to the same strategy, a purchase of 0.1 SOL one block after the creation of each coin and a sale after one hour. The correct mean is −11.8 percent. If we keep only the 554 coins that graduated within the hour, the mean becomes 311.5 percent. Nothing else has changed, and every single return in this smaller sample is computed correctly.

**Table 1. One strategy measured with different errors**

*Notes.* Purchase of 0.1 SOL one block after the creation and sale after one hour, standard coins with a clean window. The two rows with a stop sell as soon as the price is 20 percent below the purchase, or after one hour. Net returns in percent, standard errors in parentheses, clustered by hour.

| Calculation | Coins | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| Correct calculation | 59,627 | −11.8 (1.0) | −8.6 | 2.3 |
| *Error in the choice of the coins* | | | | |
| Only coins that later graduated | 554 | 311.5 (97.0) | −85.3 | 30.9 |
| Only coins still traded after five minutes | 29,023 | −11.5 (2.1) | −13.6 | 4.4 |
| *Error in the price of purchase* | | | | |
| Filled before all the other buyers | 59,627 | 8.2 (1.4) | −2.5 | 6.8 |
| No commissions and no price impact | 59,627 | −9.5 (1.1) | −6.3 | 5.9 |
| *Error in the price of sale* | | | | |
| Sold at the highest price of the hour | 59,627 | 31.8 (1.8) | −2.2 | 37.0 |
| Stop at −20 percent, filled two blocks later | 59,627 | −8.8 (0.8) | −8.5 | 2.6 |
| Stop at −20 percent, filled exactly at −20 | 59,627 | −7.0 (0.9) | −8.6 | 1.8 |
| *Two errors together* | | | | |
| Before all the others, only coins that graduated | 554 | 771.8 (138.2) | −71.4 | 34.7 |
| Highest price, only coins that graduated | 554 | 1,493.0 (139.0) | 862.6 | 100.0 |
| *Special-mode coins* | | | | |
| Correct price | 32,923 | −8.6 (1.6) | −71.1 | 27.7 |
| Price computed with the formula of standard coins | 32,923 | −5.4 (0.3) | −3.1 | 0.5 |

The size of the bias depends on how strongly the condition is related to the return. If we remove the coins that had no trades after the fifth minute, which is also information from the future, the mean hardly changes, since the coins that remain are active but not successful. A condition of this kind can therefore pass unnoticed in one study and create a large false gain in another.

## Where we met it

Our first study of wallets that look informed used a table of graduated coins that had been prepared for another purpose. The result was very good. When we repeated it on all coins the average return of following these wallets was −10.5 percent instead of 17.0 (study 6). We found the problem by checking how the list of coins had been built. It did not contain a single coin that had failed.

The second case was a programming error. In the calculation of the price rules of study 3, coins that never graduated had no block of graduation, and the missing value was replaced by a very large number. The number did not fit in the space reserved for it and became zero. The program then considered these coins as already graduated at birth and skipped them. Only the coins that would graduate in the future were left. In this version 594 of 684 rules had a t-statistic above 3 in both halves of the sample, and the best had a mean of 244 percent (Table 2). We noticed the error because the number of rules with enough trades had fallen from 2,664 to 684, and the number of signals from 286,528 to 14,838.

**Table 2. The price rules of study 3, correct and with two errors of ours**

*Notes.* The same 5,400 rules on the same recording. In the second column the program could buy on a curve that was already completed. In the third a missing value was turned into zero and all the coins that never graduated were excluded.

|  | Correct | Purchases on a completed curve | Only coins that graduated |
|:--|--:|--:|--:|
| Rules with at least 100 trades in each half | 2,664 | 2,664 | 684 |
| Rules with a positive mean in both halves | 12 | 372 | 655 |
| Rules with a t-statistic above 3 in both halves | 0 | 360 | 594 |
| Mean return of all rules, first half, % | −8.9 | 609.8 | 44.7 |
| Mean return of all rules, second half, % | −9.6 | 315.8 | 44.3 |
| Best mean over the whole sample, % | 2.2 | 12,770.3 | 244.1 |
| Rank correlation of the means in the two halves | 0.84 | 0.88 | 0.93 |

This case has a further lesson. The division of the sample in two halves did not help, because the same error was present in both. A result that repeats in a second sample is protected against luck and has no protection against a systematic mistake.

A weaker form of the error concerns the classification of coins and not their selection. In an older analysis we called a creator new if only one coin in the whole sample came from that wallet. At the moment of the purchase nobody knows whether the same wallet will create another coin the day after. In the present recording the effect is small. Coins that are the first of their creator up to that moment graduate in 1.41 percent of cases, and those of creators with a single coin in the whole recording in 1.34 percent. The second group cannot be formed in real time.

## How to avoid it

The sample has to start from the list of all the coins created in a period, including those that nobody bought. The number of coins should be written after every step of the calculation, and every decrease should have a reason that was known at the time of the purchase. A quick check is to compare the share of graduated coins in the sample with the share in the population. If the first is much higher, the sample already knows the result.
