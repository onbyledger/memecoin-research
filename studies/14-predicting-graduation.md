# Study 14. Predicting graduation from the first thirty seconds

## Question

Several papers show that the future of a new coin can be predicted, to some extent, from its first trades, among them Marino et al. (2026) and Li, Kuznetsov et al. (2026), whose references are in the paper. We ask two separate questions. The first is how well a simple model predicts graduation. The second is whether its predictions can be used to earn money.

## Sample

Standard coins with a clean window of one hour whose curve is not yet completed 30 seconds after creation, 59,569 coins, of which 496 graduate within the hour (0.83 percent). The model is estimated on the 25,044 coins of the first half and applied without changes to the 34,525 of the second.

## Method

We use five quantities that anyone can read on the blockchain 30 seconds after creation. They are the reserve of the curve, the number of different buyers, the share of the purchases made by the largest buyer, the number of buyers in the creation block, and the number of coins launched before by the same creator in the recording. The model is a logistic regression,

$$
\Pr(\text{graduation}\mid x)=\frac{1}{1+e^{-(\beta_0+\beta'x)}} \tag{1}
$$

with the quantities in logarithms where they have a long tail. The variables and the model were chosen before the calculation. The declared outcome was graduation within six hours. We changed it to one hour because the clean windows of six hours are too few, and we did not try other models.

We measure the quality of the prediction with the area under the ROC curve, which is the probability that a coin that graduates receives a higher score than one that does not. A value of 0.5 means no information and 1 a perfect order. We then simulate a purchase of 0.1 SOL at the thirtieth second in every coin, sold one hour after creation, on the curve or in the pool.

## Results

The prediction is very good by the usual standard. The area under the curve is 0.959 in the first half and 0.953 in the second. Table 1 shows that almost all the information is in the reserve, which alone gives an area of 0.950 in the second half. The number of buyers adds nothing when the reserve is known, and the other quantities add little.

**Table 1. Logistic model estimated on the first half**

*Notes.* 25,044 standard coins, of which 218 graduated within one hour. All variables are measured 30 seconds after creation and divided by their standard deviation.

| Variable | Coefficient | Standard error | t-statistic |
|:--|--:|--:|--:|
| Constant | −7.597 | 0.263 | −28.9 |
| Log of 1 + reserve | 1.827 | 0.112 | 16.3 |
| Log of 1 + number of buyers | −0.018 | 0.167 | −0.1 |
| Share of the largest buyer | −0.282 | 0.201 | −1.4 |
| Log of 1 + buyers in the creation block | −0.171 | 0.077 | −2.2 |
| Log of 1 + earlier launches of the creator | −0.215 | 0.127 | −1.7 |

The probabilities are also realistic out of sample. In the tenth of the coins with the highest score the model predicts 8.07 percent of graduations and we observe 7.33 (Table 2). In the other nine tenths together only 25 coins out of 31,072 graduate.

**Table 2. Predicted and observed graduation in the second half**

*Notes.* Coins of the second half ordered by the probability predicted by the model of the first half. The return is that of a purchase of 0.1 SOL 30 seconds after creation, sold one hour after creation, on the curve or in the pool. Returns in percent, standard errors in parentheses, clustered by hour.

| Group | Coins | Predicted, % | Graduated, % | Median reserve, SOL | Mean return | Median return | Won, % |
|:--|--:|--:|--:|--:|--:|--:|--:|
| 1 | 3,453 | 0.01 | 0.00 | 0.00 | −2.3 (0.1) | −2.5 | 0.4 |
| 2 | 3,452 | 0.01 | 0.03 | 0.00 | −2.4 (0.1) | −2.5 | 0.9 |
| 3 | 3,453 | 0.01 | 0.03 | 0.00 | −2.4 (0.1) | −2.5 | 1.1 |
| 4 | 3,452 | 0.02 | 0.06 | 0.05 | −2.3 (0.6) | −2.7 | 1.2 |
| 5 | 3,453 | 0.02 | 0.12 | 0.36 | −4.1 (0.2) | −4.4 | 2.3 |
| 6 | 3,452 | 0.04 | 0.00 | 0.69 | −6.1 (0.1) | −6.5 | 1.7 |
| 7 | 3,452 | 0.07 | 0.06 | 1.18 | −8.0 (0.7) | −9.3 | 2.4 |
| 8 | 3,453 | 0.17 | 0.09 | 2.23 | −14.2 (0.3) | −15.0 | 2.0 |
| 9 | 3,452 | 0.65 | 0.35 | 5.03 | −24.8 (0.7) | −27.5 | 2.6 |
| 10 | 3,453 | 8.07 | 7.33 | 15.93 | −37.4 (2.2) | −54.9 | 5.6 |
| *Coins with the highest predicted probability* | | | | | | | |
| Top 1 percent | 346 | 31.05 | 29.48 | 45.69 | −40.0 (10.0) | −83.4 | 7.2 |
| Top 0.5 percent | 173 | 39.75 | 37.57 | 56.92 | −33.2 (16.2) | −87.6 | 8.1 |

The returns go in the opposite direction, as Figure 1 shows. The group with the highest probability of success has the worst average return, −37.4 percent (2.2). In the groups with the lowest scores a purchase loses little more than the fees, because in most of these coins nobody trades after us. Even among the best one percent of the coins, where 29.5 percent graduate, the average return is −40.0 percent (10.0). At the price paid for these coins the share needed to break even would be 47.4 percent.

![Figure 1](../figures/prediction-deciles.png)

**Figure 1.** Share of coins that graduate and mean net return of a purchase 30 seconds after creation, by group of predicted probability, in the second half of the sample.

## An example

A coin in the highest group has a median reserve of 15.9 SOL at the thirtieth second. The purchase is made at a price 2.3 times higher than the first price of the curve. If the coin graduates the price at graduation is 6.3 times the price paid. If it returns to zero the loss is 58 percent. With 7.3 percent of successes the first outcome is too rare to pay for the second. The break-even share at that price is 10.2 percent.

## What we conclude

Five simple variables predict well which coins will graduate, and buying the coins with the best prediction did not lead to a profit. The best predictor is the amount of money already collected, and this amount is what sets the price. A model that orders the coins by their probability of success also orders them by their price, and the price rises more than the probability. A high measure of predictive quality is therefore not evidence of a trading opportunity, and a study that reports only the first can suggest the second by mistake.

## What we do not know

We used five simple variables. Richer models, with the text of the messages, the history of the wallets or the order of the trades, can predict better. Our result does not exclude that one of them could find coins whose price is too low. It shows that a model has to be judged by the return at the price that is really paid and not by its ability to order the coins.

## Data

The variables, the predicted probability and the returns are in [`02_coins_standard.csv.gz`](../data/02_coins_standard.csv.gz). The model of Table 1 can be estimated again from that file.
