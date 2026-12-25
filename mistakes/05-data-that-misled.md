# Data that misled us

## The error

In the cases of this file the calculation was right and the data did not contain what we thought. These errors are harder to see, since nothing in the result says that something is missing.

## The wrong formula for a type of coin

About 32 percent of the coins that could be bought with SOL in our recording belong to a special mode, in which an automatic agent trades during the first day and changes the balances of the curve. The reserve is published in the same way as for the other coins, and the formula of the standard curve gives a price that looks reasonable. For these coins it is wrong. With the standard formula the purchase of Table 1 has a median return of −3.1 percent, and with the true balances the median is −71.1 percent. The two averages are closer, −5.4 against −8.6 percent, and an analysis of the averages alone would not have shown the problem.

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

We found the difference by comparing the price implied by the formula with the price of each recorded trade. After that we classified all the coins by this comparison, and the main results of this folder refer only to coins whose trades agree with the formula.

## Interruptions in the recording

Our recording has 873 interruptions of more than five blocks. The files of an interrupted period look normal, because they contain trades before and after it. We measured the problem on a part of the recording by checking that the balance left by each trade is the starting balance of the next. Inside the stretches that we call clean the check succeeds in 99.8 percent of cases, and across an interruption in 65.5 percent. If coins with an interruption are included, and their last recorded price is used as the final price, the mean return of coins that did not graduate changes from −14.9 to −15.7 percent. In this case the effect is small. For the accounts of single wallets it is not, because a missing sale turns a gain into a loss.

## Tokens that move outside the market

A list of trades does not contain transfers. A wallet that buys in the creation block and moves its tokens to a second wallet appears to have bought and never sold, and the second appears to have sold tokens from nowhere. In study 1 the wallets of the creation block have a result of 11.5 percent if we look only at their own trades and of 35.8 percent when the tokens they passed on are followed.

In correcting this error we made another one. We gave the proceeds of the transferred tokens back to the original buyers and forgot to remove them from the wallets that had received the tokens, so that they were counted twice. The total of all wallets became positive, 0.65 percent of the purchases. A market in which every trade pays a commission cannot give a gain to all its participants together, and this contradiction revealed the error. In the corrected version the total loss is 49,365 SOL, of which 45,771 are commissions.

## Messages edited after their publication

The history of the channel in study 9 showed the time of the first version of each message and the text of the last. In 24 of 31 calls the message had been edited. With the displayed time 24 calls were ahead, and with the time at which the address was certainly readable 9 of 25. The public page of the channel marks the messages that have been edited, and in our first count we did not read the mark.

## Errors of earlier analyses

The following errors come from analyses made between August and October 2026. The data no longer exist and the numbers come from our notes, so they cannot be checked.

A public interface that gives the highest market value reached by each coin returned, for some coins that had certainly graduated, a value lower than the one at their creation. A filter based on that field would have excluded some of the successful coins.

A program that counted new pools on another network reported zero for a whole day. The servers had refused the request, and the program treated the absence of an answer as an answer equal to zero. We discovered it by repeating the same request on past days in which there certainly were new pools, and it returned zero as well.

A simulation that ran for some days did not save the size of each position. When it closed positions of 0.25 or 0.50 SOL it compared the proceeds with a default size of 0.10, and reported gains of 140 and 400 percent that did not exist. The proceeds had been recorded separately, so the correct results could be computed again.

A count of failed transactions on the platform gave a rate of about 80 percent, and we first concluded that our own orders would fail as often. We then looked at a small number of these failures. Most of them came from programs that compete for the first place in a coin and cancel their own order when they arrive late, a situation different from ours. The number was correct and answered a different question.

## How to avoid it

Data should be checked against a relation that must hold whatever the result. In this research the most useful checks were three. The price given by the formula has to agree with the price of the trades. The balance after a trade has to be the balance before the next one. The results of all the wallets have to add up to a loss that is explained by the commissions. A missing answer should be recorded as missing, and the original quantities should be saved together with the results computed from them.
