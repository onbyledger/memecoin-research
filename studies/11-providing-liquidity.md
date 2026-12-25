# Study 11. Providing liquidity to new coins

## Question

A trader who loses pays someone else. Part of what buyers pay goes to the wallets that provide liquidity to the pools and receive a fee on every trade. We study the accounts of these providers on Meteora, an exchange on Solana where they can choose a price range and where the fee rises when the price moves quickly. We ask what they earn as a group, whether the good ones repeat their results, and how to read the record of a provider who almost always wins.

## Sample

A program recorded all the pools with SOL as their currency created on this exchange from 14 November to 19 December 2026, from their first hours to their fourth day of life, including those of coins that died. For each pool it collected the wallets that had provided liquidity and the result of each of their positions, as reported by the public interface of the exchange. The sample has 668,520 positions of 8,756 wallets in 1,818 pools. These positions are real and belong to others. We did not provide any liquidity.

Pools created up to 3 December form period 1, and the later ones period 2. Positions smaller than 0.5 SOL or larger than 500 SOL are left out, together with positions whose reported result is larger than three times the deposit, which we treat as errors of the source. 478,127 positions remain. Wallets that opened and closed a position between two visits of the program and never came back are missing.

## Method

The result of a position is what the provider withdrew, plus the fees, minus what was deposited, all measured in SOL. We subtract 0.1 percent of the deposit and 0.0005 SOL for the costs of the transactions. For positions still open at the last observation we also subtract 10 percent of the part not yet withdrawn, as an allowance for the sale of the tokens.

To see whether good providers repeat their results we use a rule written before the second period was read. It considers only deposits of SOL alone, between 0.5 and 50 SOL. A wallet is active if in period 1 it has at least 10 such positions in at least five pools, and it is good if the t-statistic of its average return by pool is in the highest fifth. We then measure the same wallets in period 2, first with the same restriction on the positions and then with all their positions.

## Results

As a group, providers earn approximately nothing. Table 1 shows that 44.3 percent of the positions are ahead and that the total is −0.21 percent of the deposits in the first period and −0.18 in the second. Large deposits have worse results than small ones in both periods.

**Table 1. Results of liquidity providers by size of the deposit**

*Notes.* Positions of 0.5 to 500 SOL in pools created from 14 November to 3 December 2026 (period 1) and from 4 to 19 December 2026 (period 2). Net result as a percentage of the deposits, in SOL, after the costs described in the text.

| Deposit, SOL | Positions, 1 | Ahead, %, 1 | Net, %, 1 | Positions, 2 | Ahead, %, 2 | Net, %, 2 |
|:--|--:|--:|--:|--:|--:|--:|
| 0.5 to 2 | 138,658 | 43.2 | −0.20 | 81,057 | 42.6 | 0.07 |
| 2 to 5 | 76,830 | 45.9 | −0.06 | 53,818 | 45.9 | 0.04 |
| 5 to 10 | 36,447 | 45.4 | −0.13 | 23,580 | 47.0 | −0.09 |
| 10 to 50 | 35,678 | 44.6 | −0.17 | 22,999 | 44.0 | −0.15 |
| 50 to 100 | 3,581 | 42.1 | −0.32 | 1,899 | 39.2 | −0.32 |
| 100 to 500 | 2,331 | 40.9 | −0.37 | 1,249 | 43.9 | −0.54 |
| All | 293,525 | 44.3 | −0.21 | 184,602 | 44.3 | −0.18 |

The first answer to the question about repetition was positive. In Table 2, Panel A, the 274 good wallets that were still present in period 2 earned 0.20 percent of their deposits (0.08) while the others lost 0.02 percent (0.04), and 73.4 percent of the good wallets were ahead. If every position has the same weight and we average by day, the difference is even clearer, with a t-statistic of 4.2.

**Table 2. Do good liquidity providers repeat their results?**

*Notes.* Results in period 2 of wallets chosen in period 1. The return is the net result divided by the deposits, in percent, with standard errors in parentheses clustered by wallet. The second return assumes an additional cost of 3 percent on the value of the tokens that remain when a position is closed.

|  | Wallets | Positions | Deposits, SOL | Net, SOL | Return | Return with cost on tokens | Wallets ahead, % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Only deposits of SOL alone, from 0.5 to 50 SOL* | | | | | | | |
| Good wallets of period 1 | 274 | 15,497 | 84,600 | 172 | 0.20 (0.08) | 0.08 (0.07) | 73.4 |
| Other active wallets | 1,067 | 95,941 | 452,741 | −108 | −0.02 (0.04) | −0.17 (0.04) | 57.4 |
| *Panel B. All deposits of the same wallets, from 0.5 to 500 SOL* | | | | | | | |
| Good wallets of period 1 | 276 | 19,551 | 153,558 | −4 | 0.00 (0.07) | −0.67 (0.19) | 56.9 |
| Other active wallets | 1,080 | 107,921 | 610,559 | −468 | −0.08 (0.03) | −0.49 (0.07) | 51.6 |

Panel B counts all the positions of the same wallets. The good wallets made 19,551 positions instead of 15,497, and their total becomes −3.9 SOL on deposits of 153,558. The positions that the rule had left out are 21 percent of the number and 45 percent of the money, and they lost 176 SOL. The restriction had seemed harmless, because it only excluded sizes that we would not have used. In fact it removed the operations in which these wallets lost. If the tokens left at the end are sold with an additional cost of 3 percent, the return of the good wallets is −0.67 percent (0.19).

## An example

Among the wallets with at least 200 positions in at least 20 pools we looked at the one with the highest share of positions ahead. It opened 512 positions and gained in 95.3 percent of them, or 92.6 percent after our costs (Table 3).

**Table 3. The wallet with the highest share of winning positions**

*Notes.* The wallet is the one with the highest share of positions ahead among those with at least 200 positions in at least 20 pools over both periods. Amounts in SOL. The last column is the total as a percentage of the deposits.

|  | Positions | Ahead, % | Mean gain | Mean loss | Largest loss | Total | Return, % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Before our costs* | | | | | | | |
| Period 1 | 250 | 93.2 | 0.44 | −6.01 | −13.85 | 1.4 | 0.02 |
| Period 2 | 262 | 97.3 | 0.34 | −2.44 | −16.54 | 70.1 | 1.92 |
| Both | 512 | 95.3 | 0.39 | −4.97 | −16.54 | 71.5 | 0.72 |
| *Panel B. After our costs* | | | | | | | |
| Period 1 | 250 | 90.4 | 0.43 | −4.52 | −13.90 | −11.2 | −0.18 |
| Period 2 | 262 | 94.7 | 0.33 | −1.78 | −16.59 | 57.1 | 1.56 |
| Both | 512 | 92.6 | 0.38 | −3.51 | −16.59 | 45.9 | 0.46 |

In period 1 the average gain of its winning positions was 0.44 SOL and the average loss of the others was 6.01 SOL. With 93.2 percent of positions ahead, the total was 1.4 SOL on 6,230 deposited, before our costs, and −11.2 SOL after them. One loss of 13.9 SOL cancelled about 32 average gains. In period 2 the same wallet had fewer losses and ended with 57.1 SOL after costs. Figure 1 shows the path of the total. It rises in small steps and falls in large ones, and its final value depends on how many large falls happen to be in the sample.

![Figure 1](../figures/liquidity-most-wins.png)

**Figure 1.** Cumulated result of the wallet with the highest share of winning positions, before and after our assumptions on costs. Positions are in the order in which they were closed. The vertical line separates the two periods.

A provider who closes a position as soon as it shows a small gain, and waits when it shows a loss, produces this kind of record. We chose 52 other wallets with a similar style in period 1, with at least 20 positions in five pools, a median duration of the positions between 30 minutes and 10 hours and at least 85 percent of the positions ahead. The 43 that were present in period 2 had a total of −0.09 percent of their deposits.

## What we conclude

The share of positions that end with a gain says little about a provider. On this exchange it can be close to 100 percent while the total is close to zero. Some wallets have better results than others in both periods, but the advantage is small, it is present only in a part of their operations, and it disappears when all their operations are counted. The fees paid by buyers of new coins compensate the providers for the falls of the price and leave almost nothing more.

## What we do not know

The results come from the public interface of the exchange, and we did not recompute them from the blockchain. The cost of selling the tokens that remain after a position is an assumption, and the results of the good wallets are sensitive to it. Two periods of about two and three weeks are not enough to exclude that a few providers have a durable ability. We do not know whether some of them are connected with the creators of the coins.

## Data

[`11_liquidity_by_size.csv`](../data/11_liquidity_by_size.csv) contains the totals by size, [`11_liquidity_wallets.csv`](../data/11_liquidity_wallets.csv) one row for each wallet that was active in period 1 and present in period 2, and [`11_wallet_with_most_wins.csv`](../data/11_wallet_with_most_wins.csv) the positions of the wallet of the example, without dates.
