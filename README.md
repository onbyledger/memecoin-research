# Memecoin research: is there an edge for an ordinary buyer?

**Short answer: we did not find one that holds.**

Two advantages are known, and neither belongs to the ordinary buyer: **inside information** and **creating the coins**. We have not tested either one live, and we do not describe how they work in practice.

This page collects what we tested between August and December 2026, mostly on Solana launchpad coins. It contains no trading bot and no signals.

## The big picture

On two days in October we rebuilt the accounts of every wallet we recorded buying newly launched coins, fees included. Coins with signs of being run by a single operator were left out.

| | |
|---|---|
| Wallets that bought | 571,000 |
| Wallets in profit | 14.5% |
| Result of all buyers together | about −280,000 SOL |

A small group did win day after day. When we looked at who they were, they were almost all creators of the coins, or wallets acting together with them.

**The people with a lasting advantage were not better at choosing coins. They were on the other side of the sale.**

## What we tested

All results include estimated costs unless noted. "Median" is the typical trade: half did better, half did worse.

| # | Idea | Sample | Result |
|---|---|---|---|
| 1 | Buy during the launch phase, using price rules | 5,088 rules, 1.12 million simulated trades, 20 days | No rule was profitable in both halves of the data |
| 2 | Buy after the coin moves to the open market | 3,489 coins | Every combination lost. Buying 5 minutes after: typical loss of 98% within an hour |
| 3 | Be the first outside buyer | 1,211 launches | In 62% of cases the first place was already taken inside the launch itself. Speed does not help there |
| 4 | Copy the best short-term traders | 1,213 trades | Typical trade −8.4% |
| 5 | Copy wallets that look like insiders | 772 trades | 17% won, typical trade −11.7% |
| 6 | Ride coins that show signs of a single operator | 4,180 coins, 60 rules | All 60 lost, even those that won up to 86% of the time |
| 7 | Buy after a jump of 30% or more | 151 trades | Average +22%, typical trade −17%. Without the best five trades the average is −4% |
| 8 | Follow a public "calls" channel | 26 past calls, then 92 live ones without money | See below |
| 9 | Provide liquidity at the moment a coin reaches the open market | 49 pools | None in profit after 24 hours. About 11% of the deposit was left |
| 10 | Buy and sell on a grid, on six large memecoins | 2024 to 2026 | Sharpe −1.2 buying, −1.5 selling short |

## Three results worth explaining

### The channel that worked until we watched it live

On past calls, a simple rule written in advance won 21 times out of 26. It was the best result of the whole project.

Then we followed the channel live, without money, from 7 November to 23 December: 92 coins, bought at every call and sold at double or at half. The average result was a loss of 57%.

That average hides two very different groups:

| Calls | Coins | Won | Typical trade | Average |
|---|---|---|---|---|
| Old coins, brought back to life for a few minutes | 63 | 0 | −88% | −86% |
| New coins | 29 | 12 | −52% | +6% |

The past calls were mostly of the second kind, so the two periods are not a clean comparison. Even so, new coins alone went from a brilliant result to roughly break-even, with too few cases to say more. A stricter rule bought only 7 coins and is ahead, but 7 is far too few to mean anything.

### Winning 86% of the time and still losing

Some coins rise slowly and steadily, and look safe. Then the price falls by 70 to 99% almost at once, sometimes within a single block. Many small wins do not pay for one such fall. In the cases we examined closely, there was no warning and no time to leave.

### Good traders exist, but you cannot follow them

Among 23,374 active wallets that were not creators, 30 did very well in two separate weeks. Chance alone would give about 2. So skill is real.

But they hold a coin for about 24 seconds. Whoever copies them buys after they buy and sells after they sell. That delay, plus fees, is larger than their whole margin.

## The two known advantages

**Inside information.** Knowing about a launch, a listing or a sale before others do. Seen from outside it cannot be copied: when a wallet's move becomes visible, the price has already moved. Depending on the case and the country, using it can also be illegal.

**Creating the coins.** Creators and those close to them get in before anyone else can. In our data this is where the persistent winners were. We have no live results. Offering a token to the public also carries legal duties in many places, including the European Union.

We mention them because they explain where the money goes, not as a suggestion.

## Mistakes we made

These errors each created a fake edge. If you do similar research, check for them.

1. **Testing only the coins that made it.** Our first test on insider wallets looked excellent. It used only coins that later reached the open market, which nobody can know in advance. On all coins the profit vanished.
2. **Two events in the same instant, in the wrong order.** Our rule "bought" at zero and "sold" at the top. It showed large gains that never existed.
3. **Counting the creator's own purchase as ours.** The first buy is the creator's. No one else can have it.
4. **Bad prices in nearly empty pools.** Small refunds inside a transaction made worthless coins look ten times more valuable.
5. **Believing the average.** A few enormous winners can hide a hundred losses. Look at the typical trade, then remove the best ones and look again.

## How we worked

- Transactions recorded directly from the blockchain as they happened, including coins that died within minutes.
- Prices computed from the pool's own formula, with our order included, instead of the last price on a chart.
- Rules chosen on one period and checked on another.
- Failures reported together with everything else.

## Limits

- Most samples cover days or weeks, not years. This market changes quickly.
- Tests 4 and 5 cover about two weeks.
- In dead pools, real sale prices can differ from the formula. We repeated test 2 with more generous prices and it still lost.
- We cannot rule out an edge we did not think of. We can only say these ten ideas did not hold.

Not investment advice. Free to share and adapt with credit ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

*Related: [Why most edges die](https://github.com/onbyledger/why-most-edges-die) · [backtest-lie-detector](https://github.com/onbyledger/backtest-lie-detector)*
