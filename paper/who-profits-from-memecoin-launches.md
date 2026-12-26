# Who Profits from Memecoin Launches? Trade-Level Evidence on Outside Buyers

onbyledger[^star]

First version: 25 December 2026. This version: 26 December 2026

**Abstract**

We use a recording of 44.9 million trades on the largest memecoin launch platform to measure who gains and who loses when new coins are issued, and whether a buyer with no role in the launch can earn a positive return. In 59,698 coins followed for their first hour, creators gained 38.9 percent of the amount they spent and wallets that bought in the block of the creation gained 12.8 percent, while all later buyers lost 8.1 percent. We then simulate the strategies open to an outside buyer with fees, price impact and realistic delays. Buying every coin one block after its creation loses 11.2 percent in an hour. We declared 5,400 price rules in advance, and none of the 2,664 with enough trades has a positive return that is statistically different from zero. Purchases made five minutes after a coin reaches the open market lose about half of the position in an hour, and copies of wallets with a good record lose 3.8 percent per trade, although the wallets themselves repeat their gains. The first thirty seconds of a coin predict its success well, but at every stage of the launch the probability of success is below the one required by the price. We also document the errors that made some of these strategies look profitable. One of them turned an average loss of 11.2 percent into an average gain of 383.6 percent by leaving the coins that failed out of the sample.

*Keywords:* memecoins, token launches, bonding curve, retail investors, copy trading, survivorship bias, data snooping

*JEL classification:* G11, G12, G14, G41

[^star]: The data behind the tables and figures are in the folder `data` of the repository that contains this paper, and each result is described at greater length in the folder `studies`. The strategies in this paper were evaluated on recorded data. Section 8 describes the few real orders that were placed during the project, which are not part of any result. The first version of the paper contained an error in the prices of coins after graduation, which is described and measured in Section 6.4. Nothing in this paper is investment advice.

## 1. Introduction

A memecoin is a digital token that has no cash flows and gives no rights to its holder. It is issued around a joke, an image or an event of the day, and it is worth what other people are willing to pay for it. Launch platforms allow anyone to issue one in a few seconds and at almost no cost, and the number of issues has become very large. Szwajcok et al. (2026) count 15.2 million coins created on a single platform in about two years. In the two weeks that we study, 558,527 coins were created on the same platform. Most of them have a very short life. Among the coins with a standard launch that we can follow without interruptions, 83.5 percent have no money left on the launch curve one hour after their creation.

These launches make it possible to observe who gains and who loses in a speculative market with a precision that is rare elsewhere. Every purchase and every sale is recorded on a public blockchain together with the wallet that made it. A coin starts with no holders, so each wallet can be followed from its first trade. During the launch phase all trades take place against a pricing formula that keeps the money of the buyers and returns it to the sellers. Apart from fees, the gains of some wallets are the losses of others, and both can be measured without a model of the value of the coin.

We use a recording of 44.9 million trades to answer two questions. The first is who gains and who loses in the launch of a coin, considering every wallet that takes part. The second is whether a person with no role in the launch can earn a positive return. We call this person an outside buyer. We test methods that are commonly proposed to outside buyers. They include purchases in the first seconds of a coin, rules based on its size and age, purchases after the coin has moved to an open market, copies of wallets with a good record, purchases that follow wallets that seem informed, and the calls of a public channel. We also examine two activities that are paid by the trades of others. One is the provision of liquidity to new coins and the other is a grid of orders on the few memecoins that have become large.

The accounts of the first hour show a transfer from the wallets that arrive late to those that are present from the start. In 59,698 coins, creators gained 38.9 percent of the amount they spent. Wallets that bought in the block of the creation gained 12.8 percent, or 36.5 percent when we include the tokens that they passed to other wallets. All later buyers together spent 1,650,128 SOL and lost 133,200, which is 8.1 percent of their purchases. As a term of comparison, a purchase followed by a sale costs 2.5 percent if nobody else trades. Outside buyers as a group lost money in all the 133 hours of the sample in which they traded. The result gets worse with the delay of the first purchase. It is close to zero for the wallets that buy within five seconds, and those that buy only after the coin has reached the open market lose 16.8 percent.

None of the strategies for outside buyers has a positive average return that is statistically different from zero and that could have been obtained without knowledge of the future. A purchase of every coin one block after its creation, about a quarter of a second, loses 11.2 percent on average when it is sold after an hour. We declared 5,400 price rules before the calculation. Of the 2,664 with enough trades, 19 have a positive mean in both halves of the sample, and none reaches a t-statistic of two in either half. Purchases made five minutes after a coin reaches the open market lose about half of their value in an hour on average, and more than 80 percent in the median case. Copies of wallets that had done well in the first week lose 3.8 percent per trade in the second.

The results have a common explanation. What makes a coin likely to succeed is above all the money that it has already collected. This quantity is public, and on the launch curve it determines the price. A simple model estimated on the first week ranks the coins of the second week very well, with an area under the ROC curve of 0.95, and the coins to which it gives the highest probability of success have the lowest returns for a buyer. The behaviour of other traders gives a similar result. Some wallets repeat their gains from one week to the next far more often than chance would allow. Their gains come from a few seconds of price movement, and their own orders are part of that movement, so that a follower buys at a price that already includes them. Other wallets seem to know in advance which coins will succeed. They buy coins that have already collected much money, and these coins succeed as often as any other coin at the same price.

A second aim of the paper is methodological. At several points of this research we obtained results that were large, positive and stable across subsamples, and that later proved to be mistakes. We describe them together with the size of the false gain that each of them produced. When the purchase described above is evaluated only on the coins that later reached the open market, its average return changes from −11.2 to 383.6 percent. A programming error that allowed purchases on a curve that was already closed produced 360 rules with a t-statistic above three in both halves of the sample. We think that errors of this kind are easy to commit with data on new coins, and that their size justifies a separate section.

Our measures have limits that matter for their interpretation. The advantages that we can identify belong to the wallets that create coins and to those that appear to know about a launch before it is public. We measure the result of the first group from its trades, and we have no evidence from live operations, so the accounts do not show that issuing coins is profitable for whoever tries it. We do not describe how launches are organised. The sample covers two weeks on one platform, and the strategies were simulated on recorded data.

Section 2 reviews the literature. Section 3 describes the market and Section 4 the data and the measures. Section 5 presents the results and Section 6 the errors that we made in measuring them. Section 7 discusses the findings, Section 8 their limits, and Section 9 concludes.

## 2. Related literature

The paper is related to the work on the trading performance of individual investors. Barber and Odean (2000) show that the households that trade most earn 11.4 percent a year when the market returns 17.9 percent. Barber, Lee, Liu and Odean (2009) use the complete trading history of the Taiwanese stock market and find that the aggregate portfolio of individuals loses 3.8 percentage points a year, almost entirely through aggressive orders. In the same market, less than one percent of day traders earn reliable profits after costs (Barber, Lee, Liu and Odean, 2014). Chague, De-Losso and Giovannetti (2019) follow people who began to day trade Brazilian equity futures and persisted for at least 300 days, and find that 97 percent of them lost money. For crypto-assets, Auer et al. (2022) estimate that around three quarters of the users of exchange applications in 95 countries have lost money on Bitcoin. We compute accounts of the same kind for new coins. The horizon is an hour instead of a year, and we observe all the wallets that trade a coin, including those on the winning side.

A second group of papers explains why people buy assets with a negative expected return. Kumar (2009) shows that individual investors prefer stocks that resemble lotteries and that these stocks underperform. In the model of Barberis and Huang (2008), investors who overweight small probabilities are willing to pay a high price for a security with positive skewness, which can then earn a negative average excess return. Skewness is also a property of ordinary stocks. Bessembinder (2018) finds that most US stocks have lifetime returns below those of Treasury bills and that the best four percent of companies account for the whole net gain of the market. The returns of new coins have the same shape in a more extreme form. The decline that follows the arrival of a coin on the open market has an older parallel in Ritter (1991), who finds that companies that went public between 1975 and 1984 underperformed similar firms in the following three years. In our data the decline is larger and takes place within minutes.

A third group concerns manipulation. Allen and Gale (1992) show in a model that a trader without information can profit by buying and then selling if others believe that the trader may be informed. Aggarwal and Wu (2006) study enforcement actions of the US Securities and Exchange Commission and find that manipulators are typically insiders, brokers and other parties likely to be informed, and that prices rise during the manipulation and fall after it. In cryptocurrency markets a large literature describes pump-and-dump schemes, which are often organised through messaging services (Kamps and Kleinberg, 2018; Xu and Livshits, 2019; Hamrick et al., 2021; La Morgia et al., 2023). Li, Shin and Wang (2025) find that prices rise before the public signal, which suggests a transfer of wealth from outsiders to insiders. Dhawan and Putniņš (2023) observe that participants have negative expected returns and explain their participation with overconfidence and gambling preferences. Cong et al. (2023) estimate that wash trading accounts on average for more than 70 percent of the volume reported by unregulated exchanges. On decentralised exchanges, Xia et al. (2021) develop a method to detect scam tokens, and Cernera et al. (2023) find that about 60 percent of the tokens on two blockchains are active for less than one day.

Launch platforms are the subject of several recent papers. Marino et al. (2026) observe 655,770 coins created in September 2025 on the platform that we study, of which about 0.63 percent completed the launch phase. They estimate the probability of completion given the money collected, define a break-even probability for a buyer who holds until completion, and show that the average probability is below it. Section 5.4 extends this comparison with fees, the price impact and the delay of the order, and the money that a buyer recovers when a coin fails. Szwajcok et al. (2026) analyse large samples of the 15.2 million coins of the platform and estimate that at least 17 percent of the transactions are wash trades. Coins with such trades complete the launch in 2.0 percent of cases, against 0.90 percent for the others. Ding, Luo and Xu (2025) study 6,000 coins and find that creators earn 104 dollars per coin on average, and more when they accumulate tokens with concealed purchases, while the other participants lose on average. Hu et al. (2026) find that in coins that completed the launch 36.5 percent of the supply is held on average by coordinated accounts. Mongardini and Mei (2025) report signs of artificial growth in 82.8 percent of the coins with high returns on four blockchains. Chen et al. (2026) and Li et al. (2026) classify a large majority of the tokens recently issued on Solana as frauds or as coins with the characteristics of a fraud.

The paper closest to ours is Gafarov (2026), which records the same platform for 88.3 hours and identifies groups of wallets that act together. A buyer who follows these groups loses money in all the 32 configurations that are tested, and so does a buyer who enters at random. We reach a similar conclusion with a longer recording and with wallets selected by their past profits. Luo et al. (2026) report instead an average return of 3 percent per coin for the followers of wallets selected by a system based on language models. We have not replicated their method. In our data, wallets selected by their past performance do not give a positive return to those who copy them.

Finally, the paper uses results on inference with many trials and with selected samples. When many strategies are tested on the same data the best of them can look good by chance (White, 2000; Sullivan, Timmermann and White, 1999; Bailey et al., 2017), and Harvey, Liu and Zhu (2016) argue that a new factor should have a t-statistic above 3.0. Brown et al. (1992) show how samples of survivors distort the measurement of performance. Carhart (1997) finds that common factors and expenses explain almost all the persistence in the returns of mutual funds. With new coins the problem of selection is larger than with funds, because only about one coin in a hundred survives the launch phase and the return of the survivors is many times the average. Section 6 measures its effect.

## 3. The market

### 3.1. The launch curve

The platform is Pump.fun, the largest of its kind (Hu et al., 2026). It runs on the Solana blockchain, where a new block was produced about every quarter of a second in the period that we study. A coin is created with one transaction, which can include a purchase by the creator. Its supply is one billion tokens. Of these, 793.1 million are sold along a fixed curve and 206.9 million are kept for the open market.

The curve is a constant-product formula with virtual reserves. Let $r$ be the amount of SOL, the currency of the blockchain, that the curve has collected from buyers and has not returned to sellers. The price, in SOL per million tokens, is

$$
p(r)=\frac{(30+r)^2}{30\times 1073} \tag{1}
$$

The numbers 30 and 1,073 are the virtual reserves of SOL and of millions of tokens, which exist only in the formula. A purchase raises $r$ and the price, and a sale lowers both. If all the buyers sell, the price returns to its starting value and the curve has paid back all the money that it received. Without costs, a position opened when the reserve is $x$ and closed when it is $y$ has a return of

$$
\left(\frac{30+y}{30+x}\right)^2-1 \tag{2}
$$

The return depends on how much money other people add after the purchase, compared with the amount that was already on the curve. A coin with a large reserve has attracted more interest than one with a small reserve, and for the same reason it needs more new money to give the same return.

### 3.2. Graduation

When the reserve reaches 85 SOL the curve is closed. The price is then 14.7 times the first price, as Figure 1 shows. The platform moves the money and the 206.9 million remaining tokens to a trading pool. We call this step graduation, which is the name used by the platform. The claim to the initial liquidity is destroyed, so that nobody can withdraw it.

The pool does not compute the price from the SOL that it holds. For the standard coins that graduated from 21 July 2026 on, the platform sets aside 17.58 of the 85 SOL, and the pool opens with the other 67.41. The amount set aside is spent on purchases of the coin in its own pool, and the tokens bought in this way are destroyed (Gomez, 2026; Wu and Samsoedin, 2026). In our recording the last of these purchases takes place about 340 seconds after graduation in the median coin. The amount stays in the pricing formula after it has been spent. The documentation of the platform defines the reserve used for the price as the balance of the pool plus this amount, minus the fees that wait to be paid out (Pump.fun, 2026), and we still find the same amount in the trades recorded between three and six hours after graduation. If $M$ is the number of tokens in the pool, in millions, the price in SOL per million tokens is

$$
p=\frac{E}{M} \tag{3}
$$

where $E$, the effective reserve, is the SOL balance of the pool plus 17.58 and minus the fees that wait in its account to be withdrawn. At the opening $E$ is 84.99, and the price is equal to the last price of the curve. If all the tokens came back to the pool, the balance would be close to zero and $E$ close to 17.58. The price of a standard coin in the pool therefore does not fall below about 4 percent of the opening price, even when almost no SOL is left to pay a seller.

The recording contains the balances and not the effective reserve, which we estimate for each trade from the trades that came before it. In the pools of standard coins the reserve implied by the amounts of a trade differs from this estimate by less than 1.1 percent in 99.2 percent of 21.1 million trades. The first version of this paper used the SOL balance alone. Section 6.4 describes that error and its size.

**Figure 1. The launch curve**

*Notes.* Panel (a) gives the price of a standard coin as a function of the SOL collected, as a multiple of the first price. Panel (b) gives the share of coins whose reserve reached at least a given level during the first hour, on a logarithmic scale, for standard coins with a clean window that were not completed in the block of their creation.

![Figure 1](../figures/bonding-curve.png)

In some coins the whole curve is bought in the block of the creation. An outside buyer can trade these coins only in the pool. In our recording they are 5,093 of the 8,291 standard coins that graduated. We say that these coins were completed at birth and keep them apart from the others, which we call later graduates. The share of all standard coins that graduated is 2.8 percent, and 1.1 percent without the coins completed at birth. The second number is close to the 1.02 percent that Szwajcok et al. (2026) find in their sample.

### 3.3. Fees and special-mode coins

During our recording the fee on the curve was 1.25 percent of each purchase and of each sale, of which 0.95 went to the platform and 0.30 to the creator. In the pool the fee depended on the market value of the coin and went from 1.25 down to 0.30 percent. The rates come from the trades themselves and agree with the fee page of the platform. On 4 December 2026, after the end of our sample, the platform introduced an additional fee on the trades made in the block of the creation by wallets other than the creator. The rate was 1 percent on 7 December. Our results describe the period before this change.

A part of the coins follows different rules. In a special-mode coin an automatic agent that pays no fees buys and sells during the first day, and its trades change the balances of the curve. Equation (1) does not give the price of these coins, which has to be computed from the balances after each trade. When these coins graduate nothing is set aside, and the effective reserve is the SOL balance minus the fees that wait to be withdrawn. We report them separately. Other coins are quoted in a currency different from SOL, and we use them only to describe the sample.

## 4. Data and measurement

### 4.1. The recording

Our main source is a recording of the trades on the launch platform and on the exchange where its coins move after graduation. It runs from 18:59 on 2 October 2026 to 15:56 on 16 October 2026, Coordinated Universal Time, and contains 44.9 million trades on the launch curve. For each trade we observe the block, the second, the coin, the wallet, the direction, the amounts exchanged and the balances left on the curve or in the pool.

The program that made the recording lost its connection from time to time. We find 873 interruptions of more than five blocks, with a median length of 218 seconds and a total length of 50.4 hours out of 332.9. An interruption hides trades, and a hidden trade gives a wrong balance to a wallet and a wrong price to an exit. We therefore use a coin only if the whole period over which it is observed contains no interruption of more than five blocks. We call this period a clean window. In a part of the recording that we checked trade by trade, the balance after one trade and the balance before the next agree in 99.8 percent of cases inside clean windows and in 66 percent across interruptions.

The requirement has a cost. Only 21.6 percent of the coins created have a clean first hour, and clean windows of six hours are so rare that we use them only as a check. The interruptions depend on the connection of our program and we have no reason to think that they are related to the fate of single coins, but they could be more frequent when the network is busy. For this reason we compare hours and halves of the sample wherever the numbers allow it. The recording is not a selection made by a filter. It includes every coin whose creation was seen, whether or not somebody bought it. This matters because Kamat (2026) finds that two programs that follow the same platform with different filters record almost entirely different sets of coins.

Table 1 describes the coins. About half of them are standard. A large group was never traded, and a further group is quoted in other currencies. In the median standard coin the reserve never exceeds 2.1 SOL, against the 85 that are needed for graduation, and in 20.8 percent of the standard coins with a clean first hour nobody buys except the creator.

**Table 1. Coins created during the recording**

*Notes.* All coins whose creation was recorded between 2 and 16 October 2026. A coin is standard if its price follows the fixed curve of equation (1), and in special mode if an automatic agent, exempt from fees, trades it and moves the curve. Partly seen coins have a first recorded trade that is not their first trade. Reserves are in SOL and exclude the virtual 30 SOL.

|  | Standard | Special mode | Other currency | Never traded | Partly seen |
|:--|--:|--:|--:|--:|--:|
| Coins created | 291,802 | 138,265 | 54,611 | 68,855 | 4,994 |
| Graduated, % | 2.8 | 2.0 | 1.4 | 0.0 | 2.4 |
| Completed in the creation block | 5,093 | 0 | 2 | 0 | 0 |
| Median trades on the curve | 10 | 41 | 10 | 0 | 28 |
| 90th percentile of trades | 178 | 239 | 159 | 0 | 446 |
| Median largest reserve | 2.08 | 0.59 |  |  | 5.26 |
| 90th percentile of largest reserve | 23.3 | 3.1 |  |  | 29.5 |
| Coins with a clean first hour | 60,872 | 32,923 | 11,041 | 15,398 | 607 |
| *Coins with a clean first hour only* | | | | | |
| Median buyers in the first hour | 4 | 4 |  |  |  |
| No buyer except the creator, % | 20.8 | 0.8 |  |  |  |
| Curve empty after one hour, % | 83.5 | 97.4 |  |  |  |

### 4.2. Other samples

Some questions cannot be answered with the main recording, and for these we use smaller samples collected at other times. They are listed in Table 2. The positions inside the creation block come from complete blocks downloaded from a public node. The results of liquidity providers come from the public interface of Meteora, an exchange on the same blockchain. The messages of the channel were read from its public page, first as a history and then as they were published. The prices of large memecoins come from a centralised exchange.

**Table 2. Samples**

*Notes.* The launch recording is the main source. The other samples were collected to answer questions that it cannot answer. The last column gives the sections in which each sample is used.

| Sample | Period | Content | Section |
|:--|:--|:--|:--|
| Launch recording | 2 to 16 October 2026 | 558,527 coins, 44.9 million trades on the curve, and the pools of graduated coins | 5.1–5.6 |
| Creation blocks | 18 and 19 August 2026 | 2,746 coins, all the transactions of the block | 5.2 |
| Openings of pools | 4 to 10 November 2026 | 54 pools, balances after 1, 6, 24 and 72 hours | 5.8 |
| Liquidity providers | 14 November to 19 December 2026 | 668,520 positions of 8,756 wallets in 1,818 pools | 5.8 |
| Channel, past messages | 31 August to 27 October 2026 | 31 calls | 5.7 |
| Channel, live | 7 November to 23 December 2026 | 92 calls | 5.7 |
| Large memecoins, daily | January 2021 to November 2026 | 6 coins, 37 days with a rise of 30 percent or more | 5.5 |
| Large memecoins, minutes | June 2021 to November 2026 | 6 coins | 5.9 |

### 4.3. The accounts of a wallet

Let $B$ be the amount that a wallet spends on a coin during the window and $S$ the amount that it receives from sales, both before fees. Let $F$ be the fees and $Q$ the number of tokens still held at the end. The result of the wallet is

$$
\Pi=S-B-F+Q\,\bar p \tag{4}
$$

The value $\bar p$ of unsold tokens needs a choice. The last price is not appropriate, because it is the price of a small trade and the holders cannot all sell at that price. We use the average price that they would receive if they sold together, which is the reserve divided by the tokens in circulation on the curve, and the effective reserve divided by the supply that has not been destroyed in the pool. With this choice the results of all the wallets of a coin add up to minus the fees and minus the SOL that would remain in the pool after such a sale, and no wallet is credited with money that does not exist.

We divide wallets by the time of their first purchase in the coin. The creator is the wallet that created it. The creation-block group contains the other wallets whose first purchase is in the same block. All later buyers are called outside buyers and are divided by delay. The names describe a position in time. We do not know who controls a wallet, and a purchase in the creation block does not prove a connection with the creator.

Tokens can also move between wallets without a trade, and the recording does not show these transfers. A wallet that sells tokens that it never bought must have received them, while the wallet that bought them seems still to hold them. The balance of the first wallet is negative and is valued at the same price $\bar p$, so that the sums are not affected. We report two versions of the accounts. In the first each trade belongs to the wallet that made it. In the second the proceeds of wallets that never bought are given back to the buyers of the same coin. When the amount sold is equal to the balance missing from one buyer the sale is assigned to that buyer, and otherwise it is divided in proportion to the missing balances. For the coins that graduate, the trades of the first seconds of the pool are missing from the recording, for a median of 31 seconds in later graduates. All the pools of standard coins open in the same state, so that we know the net change of the pool in that interval but not who caused it, and we report it as unattributed. The purchases that the platform makes with the SOL set aside at graduation have a row of their own.

### 4.4. Simulated trades

All the strategies are evaluated with the same calculation. A position of $q$ SOL, fees included, is opened when the reserve is $x$ and closed when the recorded reserve is $y$. With a fee $f$ the amount that enters the curve is $n=q/(1+f)$ and buys

$$
a=\frac{30\times 1073\;n}{(30+x)(30+x+n)} \tag{5}
$$

million tokens. When the position is closed our own SOL is still on the curve, so the reserve is $y+n$, and the net return is

$$
R=\frac{1-f}{q}\cdot\frac{(30+y+n)\,a}{\frac{30\times 1073}{30+y+n}+a}-1 \tag{6}
$$

This expression contains the fees and the effect of our two orders on the price. If no other trade takes place, $y=x$ and the return is −2.47 percent. In a pool the same calculation uses the effective reserve and the tokens of the pool, with the fee that corresponds to the market value of the coin. If nobody trades between the purchase and the sale, a round trip costs the fees and nothing else, on the curve and in the pool. The position is 0.1 SOL unless otherwise stated, which is small compared with the reserves.

An order is executed after the last trade recorded in its block. It never has priority over the others, which is a realistic assumption for a buyer who reacts to information published in an earlier block. A rule that depends on a price or on the action of another wallet is executed two blocks after the event, or about half a second. If the curve closes before the order arrives, the trade does not take place. All the other trades are kept as recorded, which amounts to assuming that our small order would not have changed them.

### 4.5. The break-even probability

A buyer on the curve who holds until the end faces two extreme outcomes. Either the coin graduates, at a reserve of 85 SOL, or everybody sells and the reserve returns to zero. For a small purchase at a reserve $x$, the probability of graduation that gives an average result of zero is

$$
\pi(x)=\frac{1-(1-f)^2\left(\frac{30}{30+x}\right)^2}{(1-f)^2\left(\frac{115}{30+x}\right)^2-(1-f)^2\left(\frac{30}{30+x}\right)^2} \tag{7}
$$

It is 2.9 percent at a reserve of 5 SOL, 13.5 percent at 20 and 60.1 percent at 60. Marino et al. (2026) use a similar expression without fees, in which a coin that fails is worth nothing. The term with 30 in the numerator is the value that the buyer recovers when the coin fails.

### 4.6. Design and inference

The recording is divided by the date of creation of the coin. The first half contains the coins created from 2 to 8 October and the second those created from 9 to 16 October. When something has to be chosen, such as a group of wallets, a rule or the coefficients of a model, we choose it on the first half and measure the result on the second. The definitions of almost all the strategies in Sections 5.2 to 5.6, with their delays, thresholds and exits, were written in a dated file before the calculations. The exceptions and the departures from that file are listed in Appendix B.

Coins created in the same hour share market conditions and often the same traders, so their returns are not independent. We compute standard errors with a bootstrap that resamples whole hours, following the logic of the cluster bootstrap described by Cameron, Gelbach and Miller (2008), with 1,000 repetitions. When the unit of interest is a wallet we resample wallets. Standard errors are given in parentheses. For the strategy that produces a daily series we report the annualised Sharpe ratio, whose sampling error is discussed by Lo (2002).

Returns in this market have a very asymmetric distribution. A mean can depend on a few trades, and a median or a share of winning trades can hide the size of the losses. We report all three.

## 5. Results

### 5.1. Who gains and who loses

Table 3 gives the accounts of the first hour. The 59,698 coins of the sample were created in 134 different hours. All wallets together spent 1,975,461 SOL and lost 44,760, or 2.27 percent. Fees account for 43,013 SOL of this loss and the liquidation of unsold tokens for the rest. The total loss is small compared with the amounts that pass from one group to another.

**Table 3. Accounts of all wallets in the first hour**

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

Creators spent 79,497 SOL and gained 30,916, which is 38.9 percent with a standard error of 1.3. They were ahead as a group in 132 of the 134 hours. The wallets of the creation block gained 16,393 SOL from their own trades. A part of the tokens bought in this block is sold by wallets that never bought any, and when these sales are credited to the buyers the gain becomes 46,553 SOL, or 36.5 percent of their purchases.

After the first block the result decreases with the delay, as Figure 2 shows. Wallets that first buy within five seconds are close to zero. Those that buy between five and sixty seconds lose 2.2 percent and those that buy between one and ten minutes 6.9 percent. The largest losses belong to the wallets that buy only in the pool, which spent 478,201 SOL and lost 80,142. Outside buyers as a whole made 84 percent of all purchases and lost 8.1 percent of them, or 6.5 percent when transfers are taken into account. They lost money in all the 133 hours in which they traded, and in 131 of them after the reallocation of transfers.

**Figure 2. Result of all wallets by the time of their first purchase**

*Notes.* Result as a percentage of purchases, after the reallocation of transferred tokens. Standard coins not completed at birth. The three series use coins with a clean window of ten minutes, one hour and six hours. Bars are 95 percent confidence intervals from standard errors clustered by hour.

![Figure 2](../figures/accounts-by-arrival.png)

A similar pattern appears in windows of ten minutes and of six hours, which are reported in the appendix (Table A3). Over ten minutes, where the sample is largest, outside buyers lose 11.7 percent. When coins are divided by their later outcome (Table A2), outside buyers lose 9.4 percent in the coins that do not graduate within the hour. In the few that graduate, the buyers of the first minute gain between 25 and 42 percent, and the wallets that buy in the pool lose 80,142 SOL, which is more than all the gains of the earlier outside buyers in the same coins. This division uses information that is not available at the time of the purchase and only serves to show where the averages come from.

Table 4 adds up the results of each wallet over all the coins that it bought, excluding the coins that it created. Of 414,521 wallets, 20.3 percent are ahead, and the median result is −0.072 SOL. About half of the wallets bought a single coin and lost 12.9 percent. The loss becomes smaller with the number of coins, and the 107 wallets with more than one thousand coins, which are almost certainly programs, are at zero as a group. The best one percent of wallets take 57.1 percent of all the gains. The pattern resembles the one that Barber, Lee, Liu and Odean (2014) describe for day traders, where a small minority earns reliable profits and most of the others lose money.

**Table 4. Wallets by number of coins bought**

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

Two features of the data affect the interpretation. A person can control many wallets. If a creator uses ten wallets to buy, one of them is counted as creator and the others as members of the creation block or as outside buyers. Szwajcok et al. (2026) and Hu et al. (2026) show that this practice is common. The gains of the outside buyers of the first seconds may therefore belong in part to creators, and in that case independent buyers did worse than the table says. In addition, the accounts do not include the fees that creators receive, the cost of preparing a launch or payments made outside the market. They measure how money moves between groups of wallets, and they do not measure the profitability of issuing coins as an activity.

### 5.2. The first seconds

The accounts show that early buyers do better than late ones, which suggests that an outside buyer should be fast. We test this idea directly. In every standard coin with a clean first hour we simulate a purchase of 0.1 SOL after a fixed number of blocks from the creation, from zero, which means after the last trade of the creation block, to 250, or about one minute. The position is sold after one minute, five minutes, thirty minutes or one hour. No coin is selected or left out, so the results are those of a program that buys everything.

**Table 5. Return of a purchase in the first seconds**

*Notes.* Net return, in percent, of a simulated purchase of 0.1 SOL in every standard coin with a clean first hour, by number of blocks between the creation and the order (one block is about 0.25 seconds) and by time of sale after the creation. "Before everyone" is a purchase at a reserve of zero, which was not available to an outsider. 59,627 coins at a delay of one block. Standard errors in parentheses, clustered by hour.

| Delay in blocks | 1 minute | 5 minutes | 30 minutes | 1 hour |
|:--|--:|--:|--:|--:|
| *Panel A. Mean return* | | | | |
| Before everyone | 22.1 (0.7) | 17.4 (0.7) | 10.4 (0.9) | 9.6 (1.4) |
| 0 | −2.7 (0.2) | −5.6 (0.4) | −10.2 (0.5) | −10.2 (1.0) |
| 1 | −3.9 (0.2) | −6.7 (0.3) | −11.1 (0.4) | −11.2 (1.0) |
| 2 | −3.9 (0.2) | −6.7 (0.3) | −11.0 (0.4) | −11.1 (1.0) |
| 5 | −3.8 (0.2) | −6.6 (0.3) | −10.9 (0.4) | −10.9 (1.0) |
| 10 | −3.6 (0.2) | −6.4 (0.3) | −10.6 (0.4) | −10.7 (1.0) |
| 25 | −3.4 (0.2) | −6.1 (0.3) | −10.1 (0.4) | −10.0 (1.1) |
| 50 | −3.5 (0.2) | −6.1 (0.3) | −9.7 (0.4) | −9.7 (1.0) |
| 100 | −3.2 (0.1) | −5.7 (0.2) | −8.8 (0.4) | −8.7 (1.1) |
| 250 | −2.3 (0.1) | −4.8 (0.2) | −7.5 (0.3) | −7.5 (0.7) |
| *Panel B. Median return* | | | | |
| Before everyone | −1.2 | −2.5 | −2.5 | −2.5 |
| 0 | −2.5 | −5.0 | −8.0 | −8.3 |
| 1 | −2.5 | −5.6 | −8.6 | −8.6 |
| 10 | −2.5 | −4.2 | −6.6 | −7.1 |
| 250 | −2.5 | −2.5 | −3.0 | −3.1 |
| *Panel C. Trades with a gain, %* | | | | |
| Before everyone | 44.6 | 24.9 | 10.1 | 7.0 |
| 0 | 16.2 | 9.3 | 3.2 | 2.5 |
| 1 | 14.3 | 8.4 | 2.9 | 2.3 |
| 10 | 13.1 | 7.4 | 2.8 | 2.2 |
| 250 | 5.4 | 5.5 | 2.2 | 1.9 |

Table 5 shows that the average return is negative for every delay and every time of sale. A purchase one block after the creation loses 3.9 percent in one minute and 11.2 percent in one hour. Only 2.3 percent of these positions are ahead after an hour, and the median loss is 8.6 percent. The mean itself depends on a few coins. The best position gained 472 times the amount invested, and without the five best positions the mean falls to −12.7 percent. The distribution has the shape of a lottery with a negative expected value. The two halves of the sample agree, and the loss is larger in the second.

Waiting does not remove the loss. A purchase made 250 blocks after the creation loses 7.5 percent in an hour, less than a purchase made at once, because most coins have already lost the interest of buyers and their price is close to the minimum. At the end of the creation block the median coin already has 71 percent of the largest reserve that it will reach in its first hour. After one minute the curve is empty in 39 percent of these coins, and after one hour in 85 percent.[^vuote] A fast order therefore tends to buy near the highest price of the coin.

**Figure 3. Mean return of a purchase by the delay of the order**

*Notes.* Net return of a purchase of 0.1 SOL, by the number of blocks between the creation and the order, for three times of sale. The first point is a purchase before every other wallet, which was not available to an outside buyer. Standard coins with a clean first hour. Bars are 95 percent confidence intervals from standard errors clustered by hour.

![Figure 3](../figures/arrival-delay.png)

There is one position with a positive return, and it cannot be obtained by an outside buyer. An order executed before every other purchase, at a reserve of zero, would have returned 22.1 percent in a minute and 9.6 percent in an hour (Figure 3). The gain disappears within one block. We looked at who has this position in the complete blocks of 2,746 coins created in August. In 1,211 of them there are at least two transactions on the coin in the block of its creation, and in 61.9 percent of these the second transaction comes immediately after the creation, in blocks that contain 1,760 transactions in the median case. If the second transaction had a random position after the creation, this would happen in about 0.27 percent of cases. Adjacent transactions at this rate are what we expect when the creation and the first purchase are sent together, in an order chosen by the sender. The competition for priority on blockchains is well documented since Daian et al. (2020). Here the first place seems to be assigned before any competition starts, because the launch itself takes it.

[^vuote]: The share is higher than in Table 1 because the coins completed in the creation block, which an outsider cannot buy on the curve, are not included here.

### 5.3. Price rules

A buyer can also wait for a coin to show some strength. We consider rules that buy when the reserve first reaches a given level, for a given range of ages of the coin and a minimum number of buyers, and that sell at a target gain, at a stop loss or after a maximum time. There are ten levels from 1 to 60 SOL, five ranges of age up to one hour, three minimum numbers of buyers, four targets, three stops and three maximum times, which makes 5,400 rules. All of them were written down before the calculation. Purchases and sales are filled two blocks after the event that triggers them.

**Table 6. Price rules during the launch phase**

*Notes.* Each rule combines a reserve level, an age of the coin, a minimum number of buyers, a target, a stop and a maximum holding time. Returns are net of fees and price impact. The t-statistics treat trades as independent, which makes them too large in absolute value.

|  | Value |
|:--|--:|
| Rules declared | 5,400 |
| Rules with at least 100 trades in each half | 2,664 |
| Simulated trades in these rules | 9,733,788 |
| Positive mean in the first half | 166 |
| Positive mean in the second half | 49 |
| Positive mean in both halves | 19 |
| t-statistic above 2 in either half | 0 |
| t-statistic below −3 in both halves | 1,112 |
| Average of the means, first half, % | −7.6 |
| Average of the means, second half, % | −8.6 |
| Best mean over the whole period, % | 2.77 |
| Its t-statistic | 1.01 |
| Rank correlation of the means between halves | 0.76 |

Table 6 summarises the 2,664 rules with at least 100 trades in each half of the sample. Of these, 166 have a positive mean in the first half, 49 in the second and 19 in both. No rule has a t-statistic above two in either half, although about 61 would be expected in each half if the rules had no value, no costs and independent results. The number is zero because most rules lose by a wide margin. In 1,112 cases the t-statistic is below minus three in both halves. The average rule loses 7.6 percent per trade in the first half and 8.6 percent in the second.

The differences between the rules are stable. Figure 4 shows that those that lose less in the first half lose less in the second, with a rank correlation of 0.76. The differences come from the exposure to the market. Rules that keep the position for a short time lose less than the others, and coins that collect money very quickly lose more. A coin that reaches 20 SOL in its first ten seconds loses 19.6 percent on average in the following five minutes. The best result over the whole sample belongs to a rule that buys at 60 SOL in coins between 5 and 30 minutes old with at least 100 buyers, with a target of 50 percent, a stop of −40 percent and a maximum of 30 minutes. Its mean is 2.77 percent on 351 trades with a t-statistic of 1.01, which would not be remarkable for a single rule and is even less so for the best of several thousand.

**Figure 4. The price rules in the two halves of the sample**

*Notes.* Mean net return of each rule in the first and in the second half. Each point is one of the 2,664 rules with at least 100 trades in each half. The dashed line marks equal returns. The 16 rules with a mean below −45 percent in one of the halves are outside the area shown.

![Figure 4](../figures/price-rules.png)

The best rule of the first half shows how weak this kind of evidence is. It has a mean of 4.7 percent on 294 trades. In the second half the same rule has a mean of −6.1 percent on 434 trades, and its share of winning trades falls from 44 to 30 percent. Nine of the ten best rules of the first half have a negative mean in the second (Table A5), and the other one is the rule described above.

### 5.4. The price of success

The rules of the previous section use the progress of a coin as a signal. Progress is informative. The share of standard coins that graduate within an hour rises from 1.6 percent among those that reach 1 SOL to 26.1 percent among those that reach 40 and 82.3 percent among those that reach 80. The price rises too, and what matters for a buyer is the comparison between the two.

For each level of the reserve we take all the coins that reach it, simulate a purchase two blocks later at the reserve found at that moment, and compute the break-even probability of equation (7) at the price paid. Figure 5 shows that the observed share of coins that graduate is below the break-even probability at every level that we examined. At 40 SOL it is 26.1 percent against the 38.4 that would be necessary, and at 80 SOL 82.3 against 93.7. The gap does not depend on the limit of one hour. If we count the coins that graduate at any time before the end of the recording, the shares become 28.9 and 84.2 percent, and they stay below the break-even probability at every level (Table A4).

**Figure 5. Observed and break-even probability of graduation**

*Notes.* Share of coins that graduate within one hour, by the level that the reserve has reached, and share needed to break even at the price paid. Standard coins with a clean window of one hour. Bars are 95 percent confidence intervals from standard errors clustered by hour.

![Figure 5](../figures/graduation-odds.png)

This agrees with the finding of Marino et al. (2026) for September 2025, who compare the two probabilities without costs. The result holds a year later, on a different sample and with the costs of an order included.

More information does not change the conclusion. We estimate a logistic regression of graduation within the hour on five quantities that are public thirty seconds after the creation. They are the reserve, the number of buyers, the share of the largest buyer, the number of buyers in the creation block and the number of earlier launches by the same creator. The coefficients are estimated on the 25,044 coins of the first half and applied to the 34,525 of the second. The area under the ROC curve is 0.959 in the first half and 0.953 in the second, and the predicted probabilities are close to the observed frequencies. Almost all of this accuracy comes from the reserve, which alone gives an area of 0.950 in the second half.

**Table 7. Predicted and observed graduation in the second half**

*Notes.* Coins of the second half ordered by the probability predicted by the model of the first half. The return is that of a purchase of 0.1 SOL 30 seconds after creation, sold one hour after creation, on the curve or in the pool. Returns in percent, standard errors in parentheses, clustered by hour.

| Group | Coins | Predicted, % | Graduated, % | Median reserve, SOL | Mean return | Median return | Won, % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| 1 | 3,453 | 0.01 | 0.00 | 0.00 | −2.3 (0.1) | −2.5 | 0.5 |
| 2 | 3,452 | 0.01 | 0.03 | 0.00 | −2.4 (0.1) | −2.5 | 1.0 |
| 3 | 3,453 | 0.01 | 0.03 | 0.00 | −2.5 (0.1) | −2.5 | 0.8 |
| 4 | 3,452 | 0.02 | 0.06 | 0.05 | −2.1 (0.7) | −2.6 | 1.3 |
| 5 | 3,453 | 0.02 | 0.12 | 0.36 | −4.0 (0.2) | −4.4 | 2.3 |
| 6 | 3,452 | 0.04 | 0.00 | 0.69 | −6.1 (0.1) | −6.5 | 1.7 |
| 7 | 3,452 | 0.07 | 0.06 | 1.18 | −7.8 (0.8) | −9.3 | 2.4 |
| 8 | 3,453 | 0.17 | 0.09 | 2.23 | −14.1 (0.3) | −15.0 | 2.0 |
| 9 | 3,452 | 0.65 | 0.35 | 5.03 | −24.4 (0.8) | −27.5 | 2.7 |
| 10 | 3,453 | 8.07 | 7.33 | 15.93 | −34.1 (2.4) | −54.6 | 6.0 |
| *Coins with the highest predicted probability* | | | | | | | |
| Top 1 percent | 346 | 31.05 | 29.48 | 45.69 | −33.4 (10.8) | −82.6 | 7.8 |
| Top 0.5 percent | 173 | 39.75 | 37.57 | 56.92 | −26.8 (17.3) | −86.3 | 8.7 |

Table 7 orders the coins of the second half by their predicted probability. The tenth of the coins with the highest scores contains 253 of the 278 coins that graduated, and a purchase in these coins at the thirtieth second loses 34.1 percent in the next hour, more than in any other group. Among the best one percent of coins, 29.5 percent graduate. The break-even probability at the price of these coins is 47.4 percent, and the average return is −33.4 percent with a standard error of 10.8. The variable that predicts success is the one that sets the price. A model that ranks coins by their chances also ranks them by their price, and in our sample the second effect is the stronger one.

### 5.5. After graduation

A buyer who waits for graduation avoids all the coins that die on the curve. We simulate purchases at five moments, from one minute to one hour after graduation, and sales after five minutes, one hour, six hours and at the end of the first day. The sample contains the pools of 3,196 later graduates and of 5,090 coins completed at birth, whatever happened to them later.

**Table 8. Buying after graduation**

*Notes.* Net return, in percent, of a purchase of 0.1 SOL at the given time after graduation, sold after 5 minutes, 1 hour or 6 hours, or 24 hours after graduation. Fees and price impact included. 3,051 and 4,739 coins for a purchase after 5 minutes held for one hour. Standard errors in parentheses, clustered by hour.

| Purchase after | 5 minutes | 1 hour | 6 hours | 24 hours |
|:--|--:|--:|--:|--:|
| *Panel A. Coins that graduated after the creation block, mean return* | | | | |
| 1 minute | −5.7 (1.6) | −37.1 (6.6) | −58.2 (4.2) | −68.4 (5.5) |
| 5 minutes | −20.6 (1.5) | −43.6 (3.6) | −58.8 (3.3) | −67.2 (3.3) |
| 10 minutes | −9.8 (0.8) | −22.9 (2.4) | −36.2 (2.6) | −43.2 (2.8) |
| 30 minutes | −3.5 (0.4) | −10.3 (1.3) | −22.2 (1.7) | −28.1 (1.6) |
| 1 hour | −3.3 (0.3) | −7.5 (0.8) | −16.8 (1.0) | −21.8 (1.4) |
| *Coins that graduated after the creation block, median return* | | | | |
| 1 minute | −12.6 | −89.6 | −92.3 | −93.5 |
| 5 minutes | −28.5 | −82.9 | −88.8 | −91.7 |
| 10 minutes | −3.6 | −32.4 | −57.3 | −68.5 |
| 30 minutes | −2.5 | −4.2 | −10.8 | −16.5 |
| 1 hour | −2.5 | −2.9 | −5.0 | −8.4 |
| *Panel B. Coins completed in the creation block, mean return* | | | | |
| 1 minute | −5.9 (1.2) | −45.7 (3.0) | −77.6 (2.1) | −77.2 (4.7) |
| 5 minutes | −17.4 (1.5) | −51.3 (2.4) | −77.2 (1.3) | −78.8 (2.8) |
| 10 minutes | −11.3 (0.7) | −35.4 (1.3) | −52.6 (1.2) | −53.0 (2.7) |
| 30 minutes | −3.1 (0.3) | −15.3 (0.7) | −21.3 (1.1) | −21.9 (2.5) |
| 1 hour | −3.0 (0.2) | −8.2 (0.5) | −10.4 (0.9) | −11.8 (1.8) |
| *Coins completed in the creation block, median return* | | | | |
| 1 minute | 9.7 | −99.4 | −99.4 | −99.5 |
| 5 minutes | −0.1 | −98.1 | −99.4 | −99.5 |
| 10 minutes | −1.8 | −33.9 | −97.9 | −98.3 |
| 30 minutes | −2.5 | −2.5 | −2.5 | −2.5 |
| 1 hour | −2.5 | −2.5 | −2.5 | −2.5 |

All the averages in Table 8 are negative. A purchase five minutes after graduation, held for an hour, loses 43.6 percent in later graduates and 51.3 percent in coins completed at birth, with medians of −82.9 and −98.1 percent. Figure 6 shows the median path of the price. In later graduates it stays close to the opening price for about five minutes, while the platform spends the amount set aside. It is at 41 percent of the opening price after ten minutes and at 7.5 percent after an hour. We cannot say how much of the fall depends on the end of the purchases of the platform. In coins completed at birth the orders of the first second do not stop at the end of the curve. In the 882 of these coins whose pool we observe within one second, the price is already 8.2 times the opening one. It is 9.2 times after five minutes and 4.5 percent of the opening price after an hour, close to the lowest value that the pricing formula allows.

**Figure 6. Median price after graduation**

*Notes.* The price is a multiple of the one at which the platform opens the pool. Later graduates and coins completed at birth. Both axes are logarithmic.

![Figure 6](../figures/after-graduation.png)

The high price of the second group lasts for several minutes, so it is natural to ask whether a buyer could take part in it with a disciplined exit. We tested 60 combinations of target, stop and maximum time, declared in advance, on purchases made at the first state of the pool that we recorded. None has a positive average in either group. The rule with the highest share of winning trades, which sells at a gain of 20 percent and has no stop, wins 74.6 percent of the time in the coins completed at birth. Its average gain is 20.2 percent, its average loss 92.7 percent, and its mean −8.4 percent. Stops do not limit the loss because the price does not fall gradually. In 75.8 percent of the coins completed at birth the price loses at least half of its value from one recorded block to the next during the first day, and in 37.4 percent it loses at least nine tenths. An order that reacts to the fall is executed when the fall is over.

Purchases that follow a sharp rise do not do better. In 1,178 pools with at least 20 SOL and at least one hour of life the price rose by 30 percent above the minimum of the previous hour. A purchase one minute after this event loses 17.0 percent on average in the next hour, with a median of −25.3 percent.

Only one of our tests of purchases on the open market gives a positive average that is large compared with its standard error. It concerns six memecoins that have become large. From 2021 to 2026 their price rose by at least 30 percent in a day on 37 occasions, and a purchase at the close of that day returned 41.2 percent on average in the following week. The standard error is 12.2 percent if the events are treated as independent and 19.0 percent if they are grouped by week, because the rises are concentrated in a few periods. More important, the six coins were chosen because they are large today. A coin that had similar rises and then disappeared is not in the sample, and we cannot measure how much this omission raises the average. We do not consider this result as evidence of a usable strategy.

### 5.6. Copying other wallets

All trades are public, and many services offer to repeat automatically the trades of successful wallets. The idea requires that some wallets are better than others, that they remain so, and that a follower can obtain a part of their result. We examine the three conditions in turn.

A wallet is active in a half of the sample if it bought at least ten different coins that it did not create. We call it good if its total result is positive, more than half of its coins are ahead, and the total is still positive without the best coin. In the first half 2,550 active wallets are good. If we reassign the outcomes at random among trades of similar size, about 203 would be. The result repeats in the second half. Among the 10,158 wallets that are active in both halves, 717 are good in the first and 279 of these are good again in the second, while 50 would be expected if the two halves were independent. In the second half the good wallets of the first gain 19.0 percent of what they spend, and the other active wallets lose 9.4 percent. In mutual funds, persistence in performance is almost entirely explained by common factors and expenses (Carhart, 1997). Here it is measured on the results of single wallets after fees. The first two conditions are therefore satisfied by a small group of wallets.

**Figure 7. Wallets and their copies by past return**

*Notes.* Return in the second half of the wallets active in both halves, and of the simulated trades that copy them. The wallets are ordered from the lowest to the highest return and divided into ten groups of equal size according to their return in the first half.

![Figure 7](../figures/copying-by-decile.png)

The third condition fails. We simulate a copy that buys 0.1 SOL two blocks after the first purchase of a wallet in a coin and sells two blocks after its first sale. Figure 7 shows that in the second half the return of the wallets increases with their return in the first, while the return of the copies is negative in all the ten groups and is not highest for the best wallets. The 49,746 copies of good wallets lose 3.77 percent on average, with a standard error of 0.22 (Table 9). A delay of five seconds instead of half a second gives almost the same mean. Keeping the position for an hour instead of selling with the wallet is much worse. The good wallets hold a coin for 11 seconds in the median case.

**Table 9. Copying other wallets in the second half**

*Notes.* Purchase of 0.1 SOL two blocks after the first purchase of the wallet in a coin, sale two blocks after its first sale or after one hour, unless otherwise stated. All costs included. Returns in percent, standard errors in parentheses, clustered by hour. In the lower part the wallets are selected in the first half by the average return of a copy, with at least 10 copies.

| Copied wallets | Copies | Mean | Median | Won, % |
|:--|--:|--:|--:|--:|
| All wallets | 1,692,232 | −11.8 (1.3) | −7.9 | 30.1 |
| Good wallets of the first half | 49,746 | −3.8 (0.2) | −4.4 | 34.1 |
| Good wallets, on the curve only | 41,021 | −4.2 (0.2) | −5.5 | 30.7 |
| Good wallets, in the pool only | 8,725 | −1.8 (0.5) | 0.0 | 49.9 |
| Good wallets, with a delay of 20 blocks | 49,724 | −3.8 (0.2) | −3.2 | 30.5 |
| Good wallets, sold after one hour, whatever the wallet does | 49,746 | −33.8 (2.5) | −48.3 | 7.0 |
| Good wallets, once per coin | 10,272 | −3.4 (0.3) | −4.6 | 29.0 |
| *Wallets chosen for the past return of their copies* | | | | |
| Above 0 | 98,603 | −4.8 (0.6) | −6.9 | 33.8 |
| Above 5 percent | 44,659 | −6.1 (0.9) | −9.8 | 31.8 |
| Above 10 percent | 23,397 | −7.1 (1.2) | −10.3 | 30.4 |
| Above 20 percent | 9,501 | −8.8 (1.4) | −12.8 | 27.3 |
| Best 50 wallets | 429 | −17.2 (3.0) | −25.6 | 23.3 |

A calculation on the curve explains the difference between a wallet and its followers. Suppose that the reserve is 10 SOL, that a wallet buys with 1 SOL and a follower with 0.1 SOL immediately after it, that other buyers add 2 SOL, and that the wallet and then the follower sell. The wallet gains 7.6 percent after fees and the follower 1.9 percent. If the other buyers add 1 SOL instead of 2, the wallet gains 2.8 percent and the follower loses 2.7. The follower buys at a price that the wallet has raised, sells at a price that the wallet has lowered, and pays the same fees on a smaller movement. A difference of this size is enough to cancel the gain. On the 41,655 copied purchases of at least 0.1 SOL the good wallets gained 5.3 percent on average, and the copies of the same purchases lost 3.8. On the curve, the price rises by 5.5 percent in the median case between the instant before the purchase of the wallet and the execution of the copy.

Selecting the wallets by the past results of their copies, instead of their own results, does not help. The copies of wallets whose copies had a positive average in the first half lose 4.8 percent in the second, and the stricter the selection the worse the result, down to −17.2 percent for the best fifty. The highest past averages belong to wallets with few copies and one or two exceptional gains.

A related strategy follows wallets that seem to know in advance which coins will succeed. We select the wallets that in the first half bought at least three later graduates within sixty seconds of their creation, and whose share of later graduates among early purchases is at least five times the average. The rule gives 240 wallets, against about 80 expected by chance. We call them suspects as a label for this pattern, which is not evidence of inside information. The pattern holds in the second half. The suspects bought 424 coins early, and 31.1 percent of these graduated, against 1.1 percent of the other coins with an early buyer.

**Table 10. Following wallets that look informed**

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

This does not help the follower. Table 10 shows that purchases made two blocks after a suspect lose 7.2 percent on average, with a standard error of 2.9. Purchases that follow the first buyer of the other coins lose 6.0 percent, and the difference between the two is smaller than its standard error. The explanation is again the price. The suspects buy when a coin has already collected a large amount, and the follower finds a reserve of 30.3 SOL in the median case, against 2.6 in the other coins. Holding to the end at these prices requires a probability of graduation of 34.0 percent on average, and 27.5 percent of the coins graduate. The suspects do not seem to know more than the reserve says. If each of their coins had the chances of the average coin bought at the same reserve, the expected share would be 27.7 percent.

Table 10 also shows the effect of looking only at the coins that graduated later. The average becomes 29.2 percent for the coins bought by suspects and 80.2 percent for the others. A study based on a list of graduated coins would conclude that both strategies are profitable. We made this mistake ourselves in the first version of the test.

### 5.7. A public channel

Many public channels announce coins to buy, and their past messages often show very good results. We studied one of them, first on its history and then as the messages were published. On 26 past calls that had not been used to choose the rule, a purchase three minutes after the time shown next to the message, with an exit at three times the price or after ninety minutes, won 21 times, and the mean final value was 2.15 times the amount invested.

The history was not what a reader had seen. In 24 of the 31 calls the first message had been edited after its publication. The page of the channel shows the time of the first version next to the text of the last one. In the one case that we observed by hand while it was happening, the first version announced a different and older coin, whose price then collapsed. The coin that rose was announced about twenty minutes later, and the first message was edited afterwards to show it. With an exit at double or at half of the price, 24 of 31 calls are ahead at the displayed time. At the first moment at which the address of the coin can be read in a message that was never edited, 9 of 25 are ahead, and the mean return is −3.2 percent. The moment at which a reader could act lies between these two, and the history alone cannot say where.

We therefore followed the channel live from 7 November to 23 December 2026, with a program that read each message about 40 seconds after its publication, recorded the price at which the coin could be bought and followed it until the exit. No orders were placed. The mean return of the 92 calls is −56.8 percent with a standard error of 6.3, the median is −85.5 percent and 12 calls are ahead. In 63 cases the coin had existed for more than 1,000 hours, and in 62 of them for more than a year. The price rose for a few minutes around the message and then collapsed, and none of these calls was ahead. This is the pattern of the pump-and-dump schemes described by Xu and Livshits (2019) and by Li, Shin and Wang (2025), although we cannot say who traded before the messages. The other 29 calls concern recent coins and have a mean of 6.1 percent with a standard error of 13.8, which is compatible with a wide range of values on both sides of zero.

### 5.8. Providing liquidity

New coins are traded intensely, and those who provide liquidity to a pool receive a part of the fees. In the median later graduate the recorded trades of the pool in the first hour amount to 716 SOL, while a standard pool opens with 67.41. We look at two forms of this activity.

The first is a deposit in the pool of a coin at its opening. The holder of a share $w$ of a pool with $s$ SOL and $M$ tokens owns $ws$ SOL and $wM$ tokens. The price is $(s+v)/M$, where $v$ is the 17.58 SOL set aside for a standard coin and zero for a special-mode coin, so that the share is worth $w(2s+v)$. If no liquidity is added or removed, its value changes by the factor

$$
\frac{V_t}{V_0}=\frac{2s_t+v}{2s_0+v} \tag{8}
$$

which includes the fees left in the pool. In 54 pools of coins that graduated in the first days of November the median deposit would have kept 14.0 percent of its value after one hour and 12.3 percent after a day, and none of the 49 pools measured after a day would have given a gain (study 10). In standard coins only 0.9 percent of the deposited SOL was still in the median pool after a day. The rest of the value consists of tokens that nobody could have sold at the price of the pool. The same SOL and tokens kept outside the pool would have been worth 50.6 percent of the initial value in the median case, because the pool sells SOL and buys the coin during the whole fall. Milionis et al. (2022) analyse the general case, in which the fees have to compensate the provider for trading at unfavourable prices with better informed traders. In all these pools the only liquidity was the initial one, which is consistent with the absence of a reason to add more.

The second is the activity of real providers on Meteora, where they can choose a range of prices and where the fee rises when the price moves quickly. We collected 668,520 positions of 8,756 wallets in the pools created between 14 November and 19 December. After the exclusion of very small and very large positions, 44.3 percent of them are ahead, and the total result is −0.21 percent of the deposits in the first period and −0.18 percent in the second. As a group these providers lose a small amount. Heimbach, Schertenleib and Wattenhofer (2022) reach a similar conclusion for Uniswap, where high returns require high risks and an active management.

**Table 11. Do good liquidity providers repeat their results?**

*Notes.* Results in period 2 of wallets chosen in period 1. The return is the net result divided by the deposits, in percent, with standard errors in parentheses clustered by wallet. The second return assumes an additional cost of 3 percent on the value of the tokens that remain when a position is closed.

|  | Wallets | Positions | Deposits, SOL | Net, SOL | Return | Return with cost on tokens | Wallets ahead, % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Panel A. Only deposits of SOL alone, from 0.5 to 50 SOL* | | | | | | | |
| Good wallets of period 1 | 274 | 15,497 | 84,600 | 172 | 0.20 (0.08) | 0.08 (0.07) | 73.4 |
| Other active wallets | 1,067 | 95,941 | 452,741 | −108 | −0.02 (0.04) | −0.17 (0.04) | 57.4 |
| *Panel B. All deposits of the same wallets, from 0.5 to 500 SOL* | | | | | | | |
| Good wallets of period 1 | 276 | 19,551 | 153,558 | −4 | 0.00 (0.07) | −0.67 (0.19) | 56.9 |
| Other active wallets | 1,080 | 107,921 | 610,559 | −468 | −0.08 (0.03) | −0.49 (0.07) | 51.6 |

At first some providers seemed to be better than others in a stable way. We selected the wallets with the best record in the first period, using deposits of SOL alone between 0.5 and 50 SOL. In the second period these wallets gained 0.20 percent of their deposits, with a standard error of 0.08, while the others were at zero (Panel A of Table 11). When all the deposits of the same wallets are counted, the gain of 172 SOL becomes a loss of 4 (Panel B). The filter on the size had seemed harmless to us because we would not have used larger sizes. The positions that it excluded were 21 percent of the number and 45 percent of the money, and they contained the losses.

**Figure 8. Cumulated result of the liquidity provider that wins most often**

*Notes.* The wallet with the highest share of positions ahead among those with at least 200 positions in 20 pools, before and after our assumptions on costs. Positions are in the order in which they were closed. The vertical line separates the two periods.

![Figure 8](../figures/liquidity-most-wins.png)

The share of successful positions says little about the result. Among the wallets with at least 200 positions in at least 20 pools, the one with the highest share opened 512 positions and had a gain in 95.3 percent of them before our cost assumptions and in 92.6 percent after. In the first period its average gain was 0.44 SOL and its average loss 6.01 SOL, and the total before costs was 1.4 SOL on deposits of 6,230. In the second period it had fewer losses and gained 57.1 SOL after costs on deposits of 3,652. Figure 8 shows that the result grows in small steps and falls in large ones. Its value at any date depends on how many large falls have already taken place.

### 5.9. A grid on large memecoins

A grid places orders to buy at fixed distances below the price and sells each purchase at the next level above. It is designed for markets that move up and down without a direction. We test it on six memecoins with a long history and a large volume, where orders can be executed at a low cost, using one-minute prices from a centralised exchange. The distance between levels is a fraction of the volatility of each coin, and the orders are of 1,000 dollars. We compared 16 versions on the years from 2021 to 2023 and applied six of them, written down in advance, to the 1,065 days from January 2024 to November 2026.

The best version of the first period had an annualised Sharpe ratio of 0.87, with a t-statistic of 1.40. In the second period the same version had a Sharpe ratio of −1.20 and a t-statistic of −2.04. The version for falling prices had a Sharpe ratio of −1.47, and the other four versions were also negative. The result on a typical day is good. The long version was positive on 54.6 percent of the days, with a median daily result of 75 dollars and a mean of −64 dollars. The losses come from the days in which the price leaves the range of the grid. On 10 October 2025, when the six coins fell between 40 and 91 percent within ninety minutes and recovered in part, both the version for rising prices and the one for falling prices had their worst day. Without that day the averages of both are still negative.

### 5.10. The strategies compared

Table 12 collects the results. The strategies have different horizons, so the table should be read for the sign and the precision of each average and not as a ranking. It does not include the grid, whose result is measured in dollars per day, or the six large memecoins of Section 5.5, which were chosen with hindsight. All the averages in the table are negative or zero. The smallest losses belong to strategies that keep the position for a very short time, whose result is close to the cost of trading.

**Table 12. Returns of the strategies open to an outside buyer**

*Notes.* Net returns per trade in percent, after fees and price impact. All rows are simulated except the last, which measures positions of other wallets and weighs them by their size. Standard errors in parentheses, clustered by hour for the launch recording, by wallet for the last row, simple for the price rule, the channel and the deposits at the opening. The standard errors of the exit rules are clustered by hour. A blank means that the quantity was not computed. The rows on exit rules and price rules report the best of the rules that were tried.

| Strategy | Trades | Mean | Median | Ahead, % |
|:--|--:|--:|--:|--:|
| *Panel A. Purchases during the launch* | | | | |
| Every coin, one block after creation, held to one hour | 59,627 | −11.2 (1.0) | −8.6 | 2.3 |
| Every coin, 250 blocks after creation, held to one hour | 59,536 | −7.5 (0.7) | −3.1 | 1.9 |
| Special-mode coins, one block after creation | 32,923 | −8.6 (1.6) | −71.1 | 27.7 |
| Best price rule of the first half, in the second | 434 | −6.1 (2.8) |  | 30.4 |
| Tenth of coins with the highest predicted probability | 3,453 | −34.1 (2.4) | −54.6 | 6.0 |
| Best one percent by predicted probability | 346 | −33.4 (10.8) | −82.6 | 7.8 |
| *Panel B. Purchases after graduation* | | | | |
| Later graduates, after five minutes, held one hour | 3,051 | −43.6 (3.6) | −82.9 | 11.2 |
| Completed at birth, after five minutes, held one hour | 4,739 | −51.3 (2.4) | −98.1 | 20.8 |
| Completed at birth, best of 60 exit rules | 5,090 | −1.6 (0.3) | 0.7 | 66.6 |
| Later graduates, best of 60 exit rules | 3,195 | −1.9 (0.6) | −2.5 | 43.0 |
| After a rise of 30 percent, held one hour | 1,172 | −17.0 (2.2) | −25.3 | 26.8 |
| *Panel C. Following others* | | | | |
| Copies of all wallets | 1,692,232 | −11.8 (1.3) | −7.9 | 30.1 |
| Copies of wallets with a good record | 49,746 | −3.8 (0.2) | −4.4 | 34.1 |
| After a wallet that looks informed | 400 | −7.2 (2.9) | −12.8 | 33.5 |
| Every call of the channel, live | 92 | −56.8 (6.3) | −85.5 | 13.0 |
| *Panel D. Providing liquidity* | | | | |
| Deposit at the opening, first 24 hours | 49 | −83.6 (1.9) | −87.7 | 0.0 |
| Good providers of the first period, all deposits | 19,551 | 0.0 (0.1) |  |  |

The table also shows how different the mean, the median and the share of positions ahead can be. The purchase of coins completed at birth with the best exit rule is ahead in 67 percent of cases and has a positive median, and its mean is negative and 6 standard errors from zero.

## 6. Errors in the measurement of profits

During this project we obtained several results that looked very good and were wrong. This section measures the errors that produced them, and one of the opposite sign that was in the first version of this paper. Table 13 applies the main ones to a single strategy, the purchase of every standard coin one block after its creation and its sale after an hour. Everything else is kept equal, so that the difference between a row and the first row is the effect of the error.

**Table 13. One strategy measured with different errors**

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

### 6.1. Samples that contain the outcome

Let $R$ be the return of a purchase and $G$ the event that the coin later graduates. Then

$$
E[R]=\Pr(G)\,E[R\mid G]+\left(1-\Pr(G)\right)E[R\mid \mathrm{not}\;G] \tag{9}
$$

A list of graduated coins measures only the first of the two conditional means. When the probability of graduation is about one percent, this number has almost no relation with the return of a buyer. In our example the mean changes from −11.2 to 383.6 percent, although every single return in the smaller sample is computed correctly. Even in this sample the median purchase loses 33.1 percent, and ten coins provide 52 percent of the sum of the returns. The bias is the one described by Brown et al. (1992) for investment funds. Its size is different because the share of survivors is much smaller and their returns are much higher. Some data sets on new coins contain by construction only the coins that completed the launch, as in Hu et al. (2026). They are useful for other purposes and cannot be used to measure the return of a buyer.

We met the error twice. The first test of the wallets that look informed used a table of graduated coins, and gave the positive average that appears in the second row of Table 10. The second case was a mistake in a program. In the calculation of the price rules the coins that never graduated had no block of graduation, and the missing value was replaced by a number too large for the space reserved for it. The number became zero, and the program discarded all the coins that did not graduate. In this version 644 of the 684 rules with enough trades had a t-statistic above three in both halves of the sample. We noticed the error because the number of entry signals had fallen from 286,528 to 14,838. The division of the sample in two halves gave no protection, because the same error was present in both.

### 6.2. Orders that could not be filled

A simulated order may be filled at a time or at a price that no real order could have had. In Table 13 a purchase that is filled before all the others has a mean return of 9.6 percent, and one block later the mean is −11.2. A program that reads the list of trades and buys at the first price takes the place of the creator without any warning. If the position is sold at the highest price of the hour the mean is 33.3 percent and 37 percent of the trades are ahead. This error appears in practice whenever a study or a channel reports the maximum price reached after a signal. A stop loss at −20 percent that is filled exactly at −20 percent changes the mean from −8.3 to −6.6 percent, because in the coins that cross the threshold the real loss is 25.6 percent on average.

The largest false gain of the project belongs to this family. In 5,093 coins the whole curve was bought in the creation block. Our program did not check that the curve was closed. It bought at the last price of the curve and sold in the pool, where the price in the first minutes was often several times higher. The best rule had an average return of 12,942 percent, and 360 rules had a t-statistic above three in both halves. All of them bought in the first ten seconds of a coin. The median of the averages of all the rules was −5.2 percent with the error and −6.6 percent without it, so that a summary based on the median would have looked normal. Gafarov (2026) reports two similar cases on the same platform. In one an exit price that ignored the position of the trader produced a false profit, and in the other a variable that contained the outcome did.

### 6.3. Selection and edited data

The remaining errors concern the choice of what to measure. The best of our price rules in the first half had a mean of 4.7 percent and lost 6.1 percent in the second. The best of 16 grids had a Sharpe ratio of 0.87 and then of −1.20. A limit on the size of the deposits, which we considered a technical detail, removed the losses of the liquidity providers that we had selected. Most messages of the channel had been edited after their publication, so that the history did not show what a reader had seen. For special-mode coins the formula of the standard curve gives prices that look plausible, and with these prices the median return of the purchase of Table 13 is −3.1 percent instead of −71.1.

### 6.4. The price formula of the pool

The first version of this paper contained an error of another kind. It computed the price in a pool as the SOL balance divided by the tokens, which is the usual rule for a pool of this type. We did not know that the platform had added to the formula the 17.58 SOL that it sets aside at graduation (Section 3.2). All the prices of standard coins after graduation were too low, by a small amount in the pools with much money and by a large one in those that were almost empty. Table 14 compares the two calculations with the recorded trades. Among the trades of standard coins, 7.5 percent agree within 1.1 percent with the price computed from the balance, and 99.2 percent with the one computed from the effective reserve. When the pool has between 60 and 150 SOL the true price is about 17 percent higher than the one given by the balance. When it has less than 1 SOL the true price is more than thirty times higher.

**Table 14. The price of the pool computed in two ways and the recorded trades**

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

Table 15 gives the main results before and after the correction. The effect is largest for purchases made when most of the money has left the pool. A position opened one hour after graduation and closed an hour later had a mean return of −13.9 percent in later graduates and −31.1 percent in coins completed at birth. The corrected values are −7.5 and −8.2 percent. In special-mode coins, where nothing is set aside, the change has a different cause. While we were correcting the formula we found that the program computed a sale in the pool as if the SOL of our own purchase had already left it. This makes a round trip too expensive in a pool that contains less money than our order, as many pools of special-mode coins do. The results measured on the launch curve alone, on Meteora and on the large coins are not affected. No average in the table changed its sign. A few values in the other tables did. The result of the wallets of the creation block in the coins that graduated within the hour (Table A2) was −5.8 percent and is now 6.2, with a standard error of 7.5. Three other averages that were slightly below zero are now slightly above. Two medians also changed sign, both in samples that contain only coins that later graduated. The conclusions of the paper are the same.

**Table 15. Main results in the first version and after the correction**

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

The other errors of this section produced gains that we did not believe, and we looked for their cause. This one produced larger losses, which agreed with the rest of the results, and we did not question it. We found it while reading again the study on the opening of the pools, because a new pool contained 67.41 SOL and the curve had collected 85. A comparison between the computed prices and the recorded trades would have shown the error at once. We had made it for the launch curve and not for the pools. We now make it for every pool, and we repeated it on the original recording, without our own tables, in six random hours of each day. In 739,560 trades of at least 1 SOL we compared the amount that the wallet paid or received with the one predicted by the corrected formula. The difference is smaller than 2 percent in 99.7 percent of the trades of coins completed at birth, in 96.8 percent of those of later graduates and in 90.5 percent of those of special-mode coins.

### 6.5. Checks

Statistical tests are designed to recognise results that are due to luck, and they cannot detect a mistake that is repeated in every part of the sample. The threshold of 3.0 for the t-statistic proposed by Harvey, Liu and Zhu (2016) is an answer to the first problem, and hundreds of our wrong rules exceeded it. In our experience a very large t-statistic was more often the sign of an error than of a discovery. The checks that helped us were simple. We start from the list of all the coins created and write their number after every step of the calculation. We compare the prices given by a formula with those of the recorded trades, in every market in which the formula is used. We execute orders on the state of the market after the delay and verify that the market is open. We reconstruct by hand some of the best trades of every strategy that looks profitable. We also look at the coins in which nothing happens after the purchase, where the return must be equal to minus the cost of trading.

## 7. Discussion

The accounts and the simulations describe the same market from two sides. The groups of wallets that gain are those that hold the coin before anyone else can react to its creation, and the size of their gains depends on what arrives later. The purchases of outside buyers are 84 percent of the total and provide most of the money that the first wallets take out. A faster connection would probably not be enough to be first. In most of the creation blocks that contain a second transaction on the coin, that transaction is adjacent to the creation.

For the other strategies the reason of the failure is the price. The money on the curve, the number of buyers and the purchase of a wallet with a good record are all signals with a real predictive content. Each of them is observed by everybody at the same moment and moves the price at once, by a formula that leaves no room for negotiation. A signal is useful to a buyer only if the price does not yet contain it, and in our data the price contains more than the signal is worth. Prices that are too high can persist on the curve because nobody can sell a coin without having bought it before. A person who believes that a coin is overvalued can only stay out.

This raises the question of why outside buyers continue to arrive. Our data do not contain an answer, but they are consistent with the explanations proposed for other markets. Only 2.3 percent of the purchases made one block after the creation are ahead after an hour, and those that are ahead gain 217 percent on average. One tenth of one percent of the coins provides 65 percent of all the gains. This is the kind of distribution that the investors described by Kumar (2009) and by Barberis and Huang (2008) are willing to pay for. A second explanation is that buyers do not see the distribution. The coins that are visible in rankings, in charts and in the messages of a channel are those that survived. Section 6 shows how large the resulting mistake is even for a person who works with complete data, and it would be surprising if ordinary buyers did not make it.

Our estimates are in line with the few comparable ones. Gafarov (2026) reports an average loss of 4.0 percent for random purchases on the same platform with a different exit and the actual fees, and we find a loss of 3.9 percent for purchases made one block after the creation and sold after a minute. Ding, Luo and Xu (2025) find that creators gain and that the average non-creator loses. The probabilities of graduation of Marino et al. (2026) are below the break-even level as ours are. The samples of these papers and ours go from the months around January 2025 to October 2026, which suggests that the main results do not depend on the two weeks that we recorded.

The platform introduced in December 2026 an additional fee on trades made in the creation block by wallets other than the creator. The fee concerns the group that in our accounts gains most after the creators. Whether it changes the distribution of the results is a question that can be answered with the same method on a later recording.

## 8. Limitations

The sample covers two weeks of October 2026 on one platform. A period with a different level of activity could give different averages, and strategies that fail on average could work in special conditions that our sample does not contain. We can only say that none of those that we tested has a reliable positive return in the two halves of our sample.

The recording has interruptions and we use only the coins that are not affected by them. As a partial check, the result of outside buyers after the reallocation of transfers lies between −6.0 and −10.2 percent in the four quarters of the day. We cannot exclude that the hours without interruptions differ from the others in some respect.

Wallets are not persons, as explained in Section 5.1. If some of the outside buyers of the first seconds are creators under another address, the losses of independent buyers are larger than those that we report.

The returns of the strategies are simulated. We assume that a purchase of 0.1 SOL would not have changed the behaviour of other traders, that every order is executed, and that there are no costs besides the fees and the effect on the price. Real orders sometimes fail, and a fast buyer pays priority fees to the validators. Priority fees would lower all the returns. The effect of the orders that fail is not known, and it would be favourable only if they failed more often in the coins that fall. During the project we placed a small number of real orders of very small size to test the execution of our programs. They are too few to measure anything and are not used in the paper.

We did not test everything. The strategies do not use the text and the images of a coin, activity on social networks, or transactions that are not yet confirmed. We did not test private information and the creation of coins, and we have no evidence from live operations on either. These are the two positions that seem to have an advantage in our accounts, and we cannot say how large it would be after all costs, or whether it could be obtained lawfully.[^mica] The prices after graduation depend on our estimate of the effective reserve. The estimate agrees with almost all the recorded trades of standard coins, and it is less precise for special-mode coins, whose pools are often nearly empty. The study of the channel concerns one channel, and the results of liquidity providers come from the interface of the exchange and were not recomputed from the blockchain.

[^mica]: In the European Union, for example, a person who offers tokens to the public is subject to the requirements of Article 4 of Regulation (EU) 2023/1114 on markets in crypto-assets.

## 9. Conclusion

We followed the trades of a large memecoin platform for two weeks and measured the result of every wallet in the first hour of about sixty thousand coins. Creators and the wallets that buy together with them gain, and those that arrive later lose, by an amount that grows with the delay. We then tested the strategies that are usually proposed to a person who has no part in a launch. After a long search we did not find one with a positive average return that is statistically different from zero and does not depend on knowing the future. Some of the signals behind these strategies are informative, and in each case the price that an outside buyer pays already contains them.

The search also produced many results that were positive and wrong. Most of them came from the choice of the coins, from orders that could not have been executed and from data that had changed after the events. The errors were often larger than the effects under study, and they survived the division of the sample in two parts. Before accepting a claim of profit in this market we would ask which coins were counted and when the orders were filled, since these two choices were behind the largest of our own false gains.

## References

Aggarwal, Rajesh K., and Guojun Wu. 2006. Stock market manipulations. *Journal of Business* 79 (4): 1915–1954.

Allen, Franklin, and Douglas Gale. 1992. Stock-price manipulation. *Review of Financial Studies* 5 (3): 503–529.

Auer, Raphael, Giulio Cornelli, Sebastian Doerr, Jon Frost, and Leonardo Gambacorta. 2022. Crypto trading and Bitcoin prices: Evidence from a new database of retail adoption. BIS Working Papers 1049.

Bailey, David H., Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu. 2017. The probability of backtest overfitting. *Journal of Computational Finance* 20 (4).

Barber, Brad M., Yi-Tsung Lee, Yu-Jane Liu, and Terrance Odean. 2009. Just how much do individual investors lose by trading? *Review of Financial Studies* 22 (2): 609–632.

Barber, Brad M., Yi-Tsung Lee, Yu-Jane Liu, and Terrance Odean. 2014. The cross-section of speculator skill: Evidence from day trading. *Journal of Financial Markets* 18: 1–24.

Barber, Brad M., and Terrance Odean. 2000. Trading is hazardous to your wealth: The common stock investment performance of individual investors. *Journal of Finance* 55 (2): 773–806.

Barberis, Nicholas, and Ming Huang. 2008. Stocks as lotteries: The implications of probability weighting for security prices. *American Economic Review* 98 (5): 2066–2100.

Bessembinder, Hendrik. 2018. Do stocks outperform Treasury bills? *Journal of Financial Economics* 129 (3): 440–457.

Brown, Stephen J., William Goetzmann, Roger G. Ibbotson, and Stephen A. Ross. 1992. Survivorship bias in performance studies. *Review of Financial Studies* 5 (4): 553–580.

Cameron, A. Colin, Jonah B. Gelbach, and Douglas L. Miller. 2008. Bootstrap-based improvements for inference with clustered errors. *Review of Economics and Statistics* 90 (3): 414–427.

Carhart, Mark M. 1997. On persistence in mutual fund performance. *Journal of Finance* 52 (1): 57–82.

Cernera, Federico, Massimo La Morgia, Alessandro Mei, and Francesco Sassi. 2023. Token spammers, rug pulls, and sniper bots: An analysis of the ecosystem of tokens in Ethereum and in the Binance Smart Chain (BNB). In *Proceedings of the 32nd USENIX Security Symposium*, 3349–3366.

Chague, Fernando, Rodrigo De-Losso, and Bruno Giovannetti. 2019. Day trading for a living? Working Papers 2019-47, Department of Economics, University of São Paulo (FEA-USP).

Chen, Jiaxin, Ziwei Li, Zigui Jiang, Ruihong He, Yantong Zhou, Jiajing Wu, and Zibin Zheng. 2026. From hype to collapse: Investigating rug pull scams on Solana. arXiv 2603.24625.

Cong, Lin William, Xi Li, Ke Tang, and Yang Yang. 2023. Crypto wash trading. *Management Science* 69 (11): 6427–6454.

Daian, Philip, Steven Goldfeder, Tyler Kell, Yunqi Li, Xueyuan Zhao, Iddo Bentov, Lorenz Breidenbach, and Ari Juels. 2020. Flash Boys 2.0: Frontrunning in decentralized exchanges, miner extractable value, and consensus instability. In *2020 IEEE Symposium on Security and Privacy*, 910–927.

Dhawan, Anirudh, and Tālis J. Putniņš. 2023. A new wolf in town? Pump-and-dump manipulation in cryptocurrency markets. *Review of Finance* 27 (3): 935–975.

Ding, Wenzhi, Yichen Luo, and Jiahua Xu. 2025. Decompose market manipulation strategies: Evidence from on-chain meme coin market. Working paper, SSRN 5953738.

Gafarov, Fail. 2026. Early-buyer groups and fast-wallet teams on a bonding-curve launchpad: A prospective measurement study of pump.fun on Solana. arXiv 2610.39458, version 2.

Gomez, Estefano. 2026. Pump.fun launches BOOST mode to recycle dead liquidity through token burns. *Crypto Briefing*, 21 July 2026. https://cryptobriefing.com/pump-fun-launches-boost-mode-to-recycle-dead-liquidity-through-token-burns/.

Hamrick, J. T., Farhang Rouhi, Arghya Mukherjee, Amir Feder, Neil Gandal, Tyler Moore, and Marie Vasek. 2021. An examination of the cryptocurrency pump-and-dump ecosystem. *Information Processing & Management* 58 (4): 102506.

Harvey, Campbell R., Yan Liu, and Heqing Zhu. 2016. … and the cross-section of expected returns. *Review of Financial Studies* 29 (1): 5–68.

Heimbach, Lioba, Eric Schertenleib, and Roger Wattenhofer. 2022. Risks and returns of Uniswap V3 liquidity providers. In *Proceedings of the 4th ACM Conference on Advances in Financial Technologies*. arXiv 2205.08904.

Hu, Sihao, Selim Furkan Tekin, Yichang Xu, and Ling Liu. 2026. MELT: A behavioral trace dataset for high-risk memecoin launch detection. arXiv 2602.13480, version 2.

Kamat, Arati Uday. 2026. Do two on-chain observation pipelines see the same tokens? Cross-pipeline coverage on the Solana pump.fun launchpad. arXiv 2609.18975, version 2.

Kamps, Josh, and Bennett Kleinberg. 2018. To the moon: Defining and detecting cryptocurrency pump-and-dumps. *Crime Science* 7: 18.

Kumar, Alok. 2009. Who gambles in the stock market? *Journal of Finance* 64 (4): 1889–1933.

La Morgia, Massimo, Alessandro Mei, Francesco Sassi, and Julinda Stefa. 2023. The Doge of Wall Street: Analysis and detection of pump and dump cryptocurrency manipulations. *ACM Transactions on Internet Technology* 23 (1): 1–28.

Li, Jianghai, Pavel Kuznetsov, Pattapon Tanankakorn, Konstantin Nott-Whaley, Igor Vodolazov, and Yury Yanovich. 2026. Catching the rug: Early prediction of fraudulent memecoins on Solana via machine learning. arXiv 2608.20271, version 2.

Li, Tao, Donghwa Shin, and Baolian Wang. 2025. Cryptocurrency pump-and-dump schemes. *Journal of Financial and Quantitative Analysis* 60 (8): 3622–3659.

Lo, Andrew W. 2002. The statistics of Sharpe ratios. *Financial Analysts Journal* 58 (4): 36–52.

Luo, Yichen, Yebo Feng, Jiahua Xu, and Yang Liu. 2026. Resisting manipulative bots in meme coin copy trading: A multi-agent approach with chain-of-thought reasoning. arXiv 2601.08641, version 3.

Marino, Giulio, Manuel Naviglio, Francesco Tarantelli, and Fabrizio Lillo. 2026. Predicting the success of new crypto-tokens: The Pump.fun case. arXiv 2602.14860.

Milionis, Jason, Ciamac C. Moallemi, Tim Roughgarden, and Anthony Lee Zhang. 2022. Automated market making and loss-versus-rebalancing. arXiv 2208.06046.

Mongardini, Alberto Maria, and Alessandro Mei. 2025. A midsummer meme's dream: Investigating market manipulations in the meme coin ecosystem. arXiv 2507.01963.

Pump.fun. 2026. Pump public docs. https://github.com/pump-fun/pump-public-docs. Accessed on 25 December 2026.

Ritter, Jay R. 1991. The long-run performance of initial public offerings. *Journal of Finance* 46 (1): 3–27.

Sullivan, Ryan, Allan Timmermann, and Halbert White. 1999. Data-snooping, technical trading rule performance, and the bootstrap. *Journal of Finance* 54 (5): 1647–1691.

Szwajcok, Nicolas, Taro Tsuchiya, Enze Liu, Kyle Soska, Mathias Payer, and Nicolas Christin. 2026. Meme coin factories: Uncovering large-scale manipulations on pump.fun. arXiv 2609.10246.

White, Halbert. 2000. A reality check for data snooping. *Econometrica* 68 (5): 1097–1126.

Wu, Ivan, and Bryan Samsoedin. 2026. Pump.fun token graduation rate jumps after BOOST changes launch incentives. *The Block*, 29 July 2026. https://theblock.co/news/defi/2026-07-29-pump-fun-token-graduation-rate-jumps-boost-changes-launch-incentives-409815.

Xia, Pengcheng, Haoyu Wang, Bingyu Gao, Weihang Su, Zhou Yu, Xiapu Luo, Chao Zhang, Xusheng Xiao, and Guoai Xu. 2021. Trade or trick? Detecting and characterizing scam tokens on Uniswap decentralized exchange. *Proceedings of the ACM on Measurement and Analysis of Computing Systems* 5 (3): 1–26.

Xu, Jiahua, and Benjamin Livshits. 2019. The anatomy of a cryptocurrency pump-and-dump scheme. In *Proceedings of the 28th USENIX Security Symposium*, 1609–1625.

## Appendix A. Data and replication

The results can be computed again from the tables in the folder `data` of the repository. Table A1 gives the file for each table and figure, and the file `DICTIONARY.md` describes every column. Coins and wallets have random codes that are not derived from their addresses, and the hours of creation are replaced by random codes that are sufficient to compute the standard errors.

**Table A1. Files behind the tables and figures**

*Notes.* All the files are in the folder `data` of the repository.

| Result | File |
|:--|:--|
| Table 1 | `00_coin_types.csv`, `00_coverage.csv` |
| Table 3, Table A2, Table A3, Figure 2 | `01_accounts_by_role.csv.gz` |
| Table 4 | `01_wallets_by_result.csv` |
| Table 5, Table 13, Table 7, Figure 1, Figure 3 | `02_coins_standard.csv.gz`, `02_coins_special_mode.csv.gz` |
| Table 6, Table A5, Figure 4 | `03_price_rules.csv.gz` |
| Table A4, Figure 5 | `13_levels.csv.gz` |
| Table 8, Figure 6 | `04_graduates.csv.gz` |
| Figure 7, Table 9 | `05_wallets_both_halves.csv.gz`, `05_copies_of_good_wallets.csv.gz`, `05_copies_of_all_wallets_by_hour.csv` |
| Table 10 | `06_suspect_wallets.csv.gz` |
| Table 11, Figure 8 | `11_liquidity_wallets.csv`, `11_wallet_with_most_wins.csv` |
| Table 12 | the files above, with `07_exit_rules.csv`, `08_jumps.csv`, `09_calls_live.csv` and `10_opening_liquidity.csv` |
| Section 5.9 | `12_grid_daily.csv.gz` |
| Table 14 | `04_pool_price_check.csv` |
| Table 15 | the files of the current version and of the first one, which is in the history of the repository |

An example shows how the files are used. The file `02_coins_standard.csv.gz` has one row for each standard coin with a clean first hour. The column `ret_d1_1h` is the net return of a purchase of 0.1 SOL one block after the creation and sold after one hour. It has a value for 59,627 coins, and its average is −11.2 percent, which is the value in Table 5. The standard error is obtained by adding the returns and counting the coins in each value of `hour_group`, drawing the hours with replacement as many times as there are hours, dividing the total of the sums by the total of the counts, and taking the standard deviation of 1,000 such ratios. A return can also be verified from the reserves in the same row with equations (5) and (6). The coin with code C0056676 had a reserve of 5.02 SOL one block after its creation and of 0.90 SOL after an hour. The two equations give −24.0 percent.

Some results rest on outputs that we do not publish, because the underlying tables would allow a reader to recognise wallets, coins or a channel. They are the number of good wallets expected by chance, the selection of the suspects, the copies of all wallets at the level of a single trade, the history of the edited messages and the first period of the grid.

## Appendix B. Declared rules and departures

The samples, the rules, the delays and the outcomes of the following tests were written in a file before the calculations were run. They are the purchases in the first seconds, the price rules, the odds of graduation and the prediction from the first thirty seconds, the 60 exits after graduation, the purchases after a rise, the copies of wallets with a good record and the purchases after wallets that look informed. For the liquidity providers and for the grid, the versions to be tested on the second period were fixed before that period was read. The accounts of Section 5.1 and the purchases after graduation of Table 8 are descriptions and were not declared.

We departed from the file in the following cases. The outcome of the prediction is graduation within one hour and not within six, because only 747 standard coins have a clean window of six hours. The purchase of every coin was also declared for a horizon of six hours, and for the same reason we report it only here. Its average return is −15.1 percent. The purchase at a reserve of zero in Table 5, the count of the coins that graduate at any time in Table A4 and the selection of wallets by the past results of their copies in Table 9 were added after the first results. The comparison between the coins of the suspects and other coins with the same reserve, in Section 5.6, was added as well. All the tests that involve a pool were repeated after the correction described in Section 6.4, with the same rules. Finally, the simulated copies end after one hour if the wallet does not sell, and the holding period of one hour in the same table was not declared.

## Appendix C. Additional tables

Table A2 divides the accounts of the first hour by the later outcome of the coin, and Table A3 repeats them for windows of ten minutes and six hours. Table A4 gives the values of Figure 5, and Table A5 follows the ten best rules of the first half into the second.

**Table A2. Accounts in the first hour, by later outcome**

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

**Table A3. Accounts over ten minutes and six hours**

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

**Table A4. Probability of graduation and break-even probability**

*Notes.* Standard coins with a clean window of one hour that reach each level of the reserve, without those whose curve was completed before the purchase could be executed. The purchase takes place two blocks after the level is reached. Probabilities in percent, standard errors in parentheses, clustered by hour.

| Reserve reached, SOL | Coins | Mean reserve paid, SOL | Graduated within one hour | Graduated during the recording | Break-even |
|:--|--:|--:|--:|--:|--:|
| 1 | 35,340 | 6.1 | 1.56 (0.07) | 1.79 | 3.96 |
| 3 | 25,644 | 8.2 | 2.14 (0.10) | 2.45 | 5.34 |
| 5 | 20,909 | 9.8 | 2.63 (0.13) | 2.98 | 6.40 |
| 12 | 10,735 | 16.1 | 5.11 (0.23) | 5.77 | 11.02 |
| 20 | 5,782 | 24.0 | 9.48 (0.40) | 10.64 | 17.66 |
| 30 | 3,260 | 33.9 | 16.78 (0.62) | 18.71 | 27.33 |
| 40 | 2,089 | 43.6 | 26.09 (0.92) | 28.91 | 38.39 |
| 50 | 1,411 | 53.4 | 38.34 (1.27) | 42.31 | 51.00 |
| 60 | 1,015 | 62.8 | 53.00 (1.52) | 57.04 | 64.68 |
| 70 | 804 | 71.4 | 66.17 (1.75) | 69.78 | 78.48 |
| 80 | 565 | 80.1 | 82.30 (1.76) | 84.25 | 93.66 |

**Table A5. The ten best rules of the first half and their result in the second**

*Notes.* The first part of the rule describes the entry: the reserve reached, the age of the coin at that moment and the minimum number of buyers. The second part describes the exit. Mean net return in percent, t-statistic in parentheses.

| Rule | Trades | First half | Trades | Second half |
|:--|--:|--:|--:|--:|
| 45 SOL, 10 to 60 s, any buyers; no target, stop −20%, 1 min | 294 | 4.7 (1.31) | 434 | −6.1 (−2.15) |
| 45 SOL, 10 to 60 s, 20 buyers; no target, stop −20%, 1 min | 289 | 4.7 (1.28) | 408 | −5.3 (−1.81) |
| 30 SOL, 0 to 10 s, 20 buyers; no target, stop −40%, 5 min | 272 | 4.0 (0.41) | 450 | −9.8 (−1.66) |
| 30 SOL, 0 to 10 s, 20 buyers; no target, stop −20%, 1 min | 272 | 4.0 (0.91) | 450 | −4.3 (−1.39) |
| 45 SOL, 5 to 30 min, 100 buyers; no target, stop −20%, 5 min | 152 | 3.8 (0.72) | 242 | −4.4 (−1.70) |
| 60 SOL, 5 to 30 min, 100 buyers; target +100%, stop −40%, 1 min | 136 | 3.7 (1.17) | 215 | −0.3 (−0.17) |
| 60 SOL, 5 to 30 min, 100 buyers; target +50%, stop −40%, 30 min | 136 | 3.7 (0.80) | 215 | 2.2 (0.65) |
| 45 SOL, 5 to 30 min, 100 buyers; target +100%, stop −20%, 5 min | 152 | 3.6 (0.89) | 242 | −2.4 (−0.95) |
| 45 SOL, 10 to 60 s, any buyers; target +100%, stop −20%, 1 min | 294 | 3.6 (1.18) | 434 | −5.0 (−1.98) |
| 60 SOL, 10 to 60 s, 20 buyers; target +100%, no stop, 5 min | 137 | 3.5 (0.53) | 161 | −8.6 (−1.29) |
