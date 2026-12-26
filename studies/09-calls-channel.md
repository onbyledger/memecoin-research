# Study 9. A public channel of calls

## Question

Many public channels announce coins to buy. Their past messages often show impressive results. We studied one of them, first on its history and then live, to see whether a reader could have obtained those results.

## Sample

The history contains 31 calls published between 31 August and 27 October 2026. The live part contains all the calls from 7 November to 23 December 2026, which are 92, each on a different coin. The channel is not named here, and we do not claim that it is representative of others or that anybody behaved unlawfully.

## Method

For the past we downloaded the messages and the price history of each coin and simulated a purchase shortly after the time shown next to the message. For the present a program read every message a few seconds or minutes after its publication (40 seconds in the median case), read the price at which the coin could be bought, and followed it until the exit. No money was used. The main exit sells when the price doubles or when it falls by half. The other exits were recorded at the same time. We subtract from the final value 3 percent of it, as an allowance for the costs. For 26 recent coins with a pool on the platform, the program had read the price from the SOL balance of the pool alone. We have recomputed the value of their exits with the effective reserve of the [common definitions](00-definitions.md). The moment of the exit is still the one chosen by the program, and the mean return of all the calls changes by less than 0.1 percentage points.

## Results on past messages

The first test looked excellent. On 26 calls that had not been used to choose the rule, a purchase three minutes after the displayed time, with an exit at three times the price or after 90 minutes, won 21 times out of 26, and the mean final value was 2.15 times the amount invested.

We then noticed that in 24 of the 31 calls the message had been edited after its publication. The page of the channel shows the time of the first version and the text of the last one. In one case we were reading the channel by hand while it happened, and our notes report the sequence. The first version of the message gave the name and the address of a different and older coin, whose price then collapsed. The address of the coin that rose was published about twenty minutes later, and the first message was afterwards edited to show it. For the other edited messages the history does not say what the first version contained or when it was changed. In two calls the pool of the coin was opened after the time displayed next to the message.

Table 1 repeats the calculation with the same exit for two times of purchase. At the displayed time 24 of 31 calls are ahead. At the first moment at which the address can be read in a message that was never edited, 9 of 25 are ahead, and the mean return is −3.2 percent. The median delay between the two times is 25 minutes.

The moment at which a reader could act lies between the two. The displayed time is too early whenever the first version showed another coin, and the readable time is too late whenever the right address was visible before in a message edited for other reasons. If all the corrections had been made ten minutes after the displayed time, a purchase three minutes later would have won 22 times out of 31. With a correction after thirty minutes it would have won 15 times. The history alone cannot decide between a very good rule and a useless one, and for this reason we followed the channel live.

**Table 1. The same past calls at two different times**

*Notes.* Calls from 31 August to 27 October 2026, exit at double or at half. Net returns in percent, after costs of 3 percent. The displayed time is the one shown by the channel next to the message. The readable time is the first moment at which the address of the coin appears in a message that was never edited. In six cases there is no such message. Coins without price data count as a total loss.

| Time of purchase | Calls | Mean | Median | Won |
|:--|--:|--:|--:|--:|
| At the displayed time | 31 | 53.3 (13.9) | 94.0 | 24 |
| At the displayed time, same calls as below | 25 | 43.5 (16.7) | 94.0 | 18 |
| When the address was readable | 25 | −3.2 (15.4) | −52.0 | 9 |

## Results live

Table 2 gives the results of the live period. The mean return of the 92 calls is −56.8 percent (6.3) and the median is −85.5 percent. Only 12 calls reached double the price before falling by half.

**Table 2. Buying every call of the channel, live and without money**

*Notes.* Calls from 7 November to 23 December 2026. The price is the one read by the program after the message, and the exit is executed on the prices observed later. Net returns in percent, after costs of 3 percent of the final value. Simple standard errors in parentheses. The trailing stops were added to the program on 12 November and cover 84 calls.

|  | Calls | Mean | Median | Won |
|:--|--:|--:|--:|--:|
| *Panel A. Sold at double or at half* | | | | |
| All calls | 92 | −56.8 (6.3) | −85.5 | 12 |
| Coins older than 1,000 hours | 63 | −85.7 (1.2) | −88.0 | 0 |
| Newer coins | 29 | 6.1 (13.8) | −49.7 | 12 |
| Stricter rule | 7 | 44.4 (31.9) | 93.0 | 5 |
| *Panel B. All calls, other exits* | | | | |
| Half sold at double, half at five times | 92 | −59.7 (6.2) | −85.5 | 11 |
| Trailing stop, 30 percent | 84 | −60.9 (4.3) | −85.3 | 10 |
| Trailing stop, 40 percent | 84 | −61.2 (4.6) | −85.3 | 8 |
| Trailing stop, 50 percent | 84 | −65.2 (4.1) | −85.5 | 4 |

![Figure 1](../figures/calls-live.png)

**Figure 1.** Net return of the 92 live calls with the exit at double or at half, in increasing order. White points are calls on coins that already existed for more than 1,000 hours.

The calls are of two kinds, as Figure 1 shows. In 63 cases the coin was old, and 62 of these coins had been created more than a year before. The price rose for a few minutes around the message and then collapsed. None of these calls won, and the mean loss is 85.7 percent. The stop at half the price does not limit the loss to 50 percent, because the fall takes place in a single step and the next available price is much lower. In the other 29 calls the coin was recent. Of these 12 won, and the mean is 6.1 percent with a standard error of 13.8.

A stricter rule, written before the live period, accepted only recent coins that satisfied several conditions on the message and on the market. It made 7 purchases and won 5. With so few trades the standard error is 31.9 percentage points, and the result has no statistical value.

## An example

In a typical old-coin call the program read the message 40 seconds after publication and bought. The price rose by 32 percent at most in the median case, never doubled, and within 5 minutes was below half of the purchase price. The next price at which the position could be sold was so low that the loss was 88 percent.

## What we conclude

The history of a public channel is not a record of what its readers could do. The messages can be changed, and the time that remains visible may be earlier than the time at which the information was available. When the calls are followed as they arrive, buying all of them loses more than half of the money on average. The recent coins alone are close to zero, with a wide margin of uncertainty.

## What we do not know

The past calls and the live calls are not of the same kind. In the history, the 25 coins for which we know the opening time of the pool had a pool of less than two hours at the displayed time, while two thirds of the live calls concern coins older than 1,000 hours. The comparison between the two periods mixes the effect of the edited messages with this change. We followed one channel. We also looked at the history of two others with the same method. In the first, 10 of 13 calls doubled before falling by half when bought at the displayed time, and 1 of 13 when bought at the first readable time. In the second, none of 7 calls did so at the readable time. We did not follow these two channels live.

## Data

[`09_calls_live.csv`](../data/09_calls_live.csv) and [`09_calls_past.csv`](../data/09_calls_past.csv) contain the calls with random codes, without dates, names or addresses.
