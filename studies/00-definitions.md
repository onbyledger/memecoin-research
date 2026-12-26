# Common definitions

The studies in this folder share one recording, one way of simulating a trade and one way of measuring uncertainty. They are described here once. Each study then states only what is specific to it.

## The recording

The main source is a recording of the trades of the largest memecoin launch platform on Solana, Pump.fun, and of the exchange to which its coins move when they graduate. It runs from 18:59 on 2 October 2026 to 15:56 on 16 October 2026, Coordinated Universal Time, and contains 558,527 coin creations and 44.9 million trades on the launch curve. For each trade we have the block, the second, the coin, the wallet, the side, the amounts exchanged and the balances left on the curve or in the accounts of the pool.

The recording is not complete. It was made by a program that lost its connection from time to time, and four of its 336 hourly files are damaged and were left out. We found 873 interruptions of more than five blocks, with a median length of 218 seconds, for a total of 50.4 hours out of 332.9. A coin that lives through an interruption has missing trades, and missing trades produce wrong balances for wallets and wrong prices for exits. Every study therefore uses only coins whose observation window contains no interruption of more than five blocks. We call this a clean window. 93,795 standard and special-mode coins have a clean first hour. Within clean stretches, the balance after one trade and the balance before the next agree in 99.8 percent of cases, against 66 percent across interruptions.

A block on Solana is produced in a slot, and in this period a slot lasted about a quarter of a second. We use the two words with the same meaning.

## The curve and the types of coin

A new coin is sold along a fixed curve. Let $r$ be the amount of SOL collected so far. The price, in SOL per million tokens, is

$$
p(r)=\frac{(30+r)^2}{30\times 1073} \tag{1}
$$

where 30 is a virtual reserve that exists only in the formula and 1,073 is the matching virtual supply in millions of tokens. The price starts at 27.96 SOL per billion tokens and can never fall below that value. When $r$ reaches 85 SOL the curve is complete. The price is then 14.7 times the first price, and trading moves to a pool of the exchange operated by the platform. The platform calls this step graduation. The pool and its price are described below.

We separate coins by how the curve behaves in the data. In a standard coin the product of the two reserves stays constant. In a special-mode coin an automatic agent, which pays no fee, buys and sells during the first day and shifts the curve, so that equation (1) does not describe the price. The remaining coins are quoted in other currencies, were never traded, or were already trading when we first saw them. Main results refer to standard coins, and special-mode coins are reported apart.

## Fees

During the recording the fee on the curve was 1.25 percent of each purchase and of each sale, divided between the platform (0.95) and the creator (0.30). In the pool the fee depended on the market value of the coin and went from 1.25 percent down to 0.30 percent. We read the rates from the trades themselves and compared them with the fee page of the platform. On 4 December 2026, after the end of our sample, the platform began to charge an additional fee on the purchases and sales made in the creation block by wallets other than the creator. The rate was 1 percent on 7 December, and the platform says that it can change often. Our results describe the period before this fee.

## A simulated trade

We did not trade for any of these studies. Study 1, the first part of study 5 and study 11 use the recorded operations of other wallets. All the other results are simulated on recorded data. The simulated position is 0.1 SOL, fees included, unless a study says otherwise.

Suppose the reserve is $x$ when our order is executed and the recorded reserve is $y$ when we sell. With a fee $f$ of 1.25 percent and a position $q$, the net amount that enters the curve is $n=q/(1+f)$, and it buys

$$
a=\frac{30\times 1073\;n}{(30+x)(30+x+n)} \tag{2}
$$

million tokens. At the time of the sale our own SOL is still in the reserve, which is therefore $y+n$. The net return is

$$
R=\frac{1-f}{q}\cdot\frac{(30+y+n)\,a}{\frac{30\times 1073}{30+y+n}+a}-1 \tag{3}
$$

The formula contains the fee, the effect of our own purchase on the price and the effect of our own sale. If nobody else trades after us, so that $y=x$, the return is −2.47 percent, which is the pure cost of entering and leaving. A purchase in a pool uses the same formulas, with the effective reserve defined below in place of $30+x$ and $30+y$, the recorded tokens of the pool in place of the virtual supply, and the fee of the pool. A position bought on the curve and closed after graduation is sold at the recorded state of the pool.

## The break-even probability

If a position is held to the end, a standard coin has two simple extreme outcomes. Either the coin graduates, at a reserve of 85 SOL, or everybody sells and the reserve returns to zero. For a purchase at reserve $x$ the probability of graduation that makes the average result equal to zero is

$$
\pi(x)=\frac{1-(1-f)^2\left(\frac{30}{30+x}\right)^2}{(1-f)^2\left(\frac{115}{30+x}\right)^2-(1-f)^2\left(\frac{30}{30+x}\right)^2} \tag{4}
$$

A buyer who holds needs a coin whose chance of graduating is above $\pi(x)$. At a reserve of 5 SOL the threshold is 2.9 percent, at 20 SOL it is 13.5 percent and at 60 SOL it is 60.1 percent.

## The pool after graduation

The pool of a standard coin opens with 206.9 million tokens and 67.41 SOL, although the curve has collected 85. The platform keeps a fee of 0.015 SOL and sets aside the other 17.58 SOL, which it spends on purchases of the coin in the new pool, destroying the tokens that it receives. This rule was introduced on 21 July 2026 for the coins that graduated from that day on, and special-mode coins are excluded ([Crypto Briefing](https://cryptobriefing.com/pump-fun-launches-boost-mode-to-recycle-dead-liquidity-through-token-burns/)). In the recording the last of these purchases takes place about 340 seconds after graduation in the median coin.

The amount set aside also enters the price. The exchange does not compute the price from the SOL balance of the pool but from an effective reserve $E$, as its [documentation](https://github.com/pump-fun/pump-public-docs) explains. In a standard coin $E$ is the SOL balance of the pool, plus 17.58 SOL, minus the fees that are still in the account of the pool and wait to be withdrawn. If $M$ is the number of tokens in the pool, in millions, the price in SOL per million tokens is

$$
p=\frac{E}{M} \tag{5}
$$

At the opening $E$ is 84.99 and the price is 0.411, equal to the last price of the curve. In special-mode coins nothing is set aside, and $E$ is the SOL balance minus the fees that wait to be withdrawn.

The rule has a consequence for the coins that fail. If all the tokens came back to the pool, the SOL balance would be close to zero and the effective reserve close to 17.58, so that the price would be about 4 percent of the opening price. The price of a standard coin in the pool therefore cannot fall below this value, even when the pool has almost no SOL left with which to pay a seller.

The recording contains the balances of the accounts and not the effective reserve, which we estimate from the trades. Each trade implies a value of the product $E\cdot M$, and we use the median of the last 31 trades of the same coin, starting from the value at the opening. In a few pools the first trades agree with the SOL balance alone, and there we start from the balance. Among 21.1 million trades of at least 0.05 SOL in the pools of standard coins, the reserve implied by the trade and the one estimated from the earlier trades differ by less than 1.1 percent in 99.2 percent of cases. The first version of this work used the SOL balance alone. The size of that error is described in the folder [`mistakes`](../mistakes/05-data-that-misled.md), and the comparison with the recorded trades is in [`04_pool_price_check.csv`](../data/04_pool_price_check.csv).

## Halves, standard errors and declared rules

The recording is divided by the date of creation of the coin. The first half contains coins created from 2 to 8 October and the second half coins created from 9 to 16 October. When a study has to choose something, for example a group of wallets or a rule, the choice uses the first half and the result is measured on the second.

Coins created in the same hour share the same market conditions and often the same traders, so their results are not independent. Standard errors are obtained by resampling whole hours, with replacement, one thousand times. They are given in parentheses. A result of −4.0 (0.2) is therefore twenty standard errors below zero.

The samples, the rules, the delays and the outcomes of studies 2, 3, 5, 6, 7, 8, 13 and 14 were written in a dated file before the calculations were run. Later changes and additions are mentioned in the text of each study.

## Roles of wallets

Study 1 divides wallets by the time of their first purchase in a coin. The creator is the wallet that created the coin. The creation-block group contains the other wallets whose first purchase is in the same block as the creation. All remaining buyers are called outsiders and are divided by delay. The names describe a position in time. We do not know who is behind a wallet, and a wallet that buys in the creation block is not by that fact alone connected with the creator.
