# Data dictionary

This folder contains the tables from which the results of the studies can be computed again. They are plain CSV files, some of them compressed with gzip, with a header in the first row. Every table was made anonymous before publication, as explained below, and amounts and returns were rounded, so that a recomputed value can differ from the text in the last digit.

## Conventions

**Units.** Amounts are in SOL unless the name of the column ends in `_usd`. Returns are fractions of the amount invested, so that −0.12 means −12 percent. They include fees and the effect of our own order on the price, unless the description says otherwise. Shares are between 0 and 1.

**Codes.** Coins, wallets, pools and calls have random codes. The codes were drawn at random and are not computed from the addresses, so they cannot be reversed. The first letter says which study uses the code. The same coin has different codes in files with different letters, in order to prevent a reader from combining two files to identify it. The two files on large coins have no codes, because the history of a large coin would be enough to recognise it. The rows of `08_large_coin_jumps` do not say which coin they refer to, and those of `12_grid_daily` are the sum of the six coins.

| First letter | Object | Files |
|:--|:--|:--|
| C | coin | `02_coins_standard`, `02_coins_special_mode`, `13_levels` |
| B | coin | `02_first_place_in_block` |
| G | coin | `04_graduates`, `08_jumps` |
| K | coin | `05_copies_of_good_wallets` |
| S | coin | `06_suspect_wallets` |
| W | wallet | `05_wallets_both_halves`, `05_copies_of_good_wallets` |
| Q | wallet | `11_liquidity_wallets` |
| A | pool | `10_opening_liquidity` |
| L, P | call | `09_calls_live`, `09_calls_past` |
| H | hour | all the files with a column `hour_group` |

**Hours.** The column `hour_group` has a random code for each hour of the recording. Rows with the same code belong to coins created, or graduated, in the same hour. The order of the hours is not published. The codes are needed only to compute standard errors.

**Halves.** The value 1 marks coins created from 2 to 8 October 2026 and the value 2 coins created from 9 to 16 October, in Coordinated Universal Time. In the file names of studies 5 and 11 the endings `_1` and `_2` have the same meaning, with the two periods described in the study.

**Empty cells.** A cell is empty when the quantity does not exist, for example when a coin was completed in the creation block and nobody else could buy it, or when the recording has a gap at the moment of the sale.

## How to compute the results again

**Mean, median and share of winning trades.** They are computed over the rows with a value in the column, without weights. A trade is won if its return is greater than zero.

**Standard errors.** The rows are grouped by `hour_group`. For each group we compute the sum of the returns and the number of rows. We draw as many groups as there are in the file, with replacement, divide the total of the sums by the total of the numbers, and repeat 1,000 times. The standard error is the standard deviation of the 1,000 means, and it can change in the last digit with the random draws. For a result divided by an amount, such as the accounts of study 1, the two sums are the result and the purchases.

**Results of groups of wallets (study 1).** The percentage result of a group is the sum of `result_sol` divided by the sum of `bought_sol`. The version that follows transferred tokens adds `transfers_exact_sol` and `transfers_prorata_sol` to the result. For the role "never bought" the corrected result is zero, since its proceeds have been given back to the buyers, and the total of all roles does not change. For every row the result is `sold_sol` minus `bought_sol` minus `fees_sol` plus `tokens_left_sol`.

**Price from the reserve.** For standard coins the price in SOL per million tokens at reserve $r$ is $(30+r)^2/(30\times 1073)$. The gross return between two reserves is $\left((30+y)/(30+x)\right)^2-1$. The net return for a position of 0.1 SOL uses equations (2) and (3) of the [common definitions](../studies/00-definitions.md).

**Break-even probability (study 13).** The observed frequency is the mean of `graduated_1h` over the rows of `13_levels` with `curve_already_closed` equal to 0 and the chosen `level_sol`. The threshold is the mean over the same rows of $\pi(x)$, equation (4) of the common definitions, with $x$ equal to `reserve_paid_sol`.

**Net result of the grid (study 12).** For each row the daily result after costs is `gross_usd` $-\;0.0002\times$ `limit_volume_usd` $-\;0.00055\times$ `market_volume_usd`, and for the long side also $-\;(0.0001/480)\times$ `position_usd_minutes`. Each row is already the sum of the six coins. The annualised Sharpe ratio is the mean of the daily results divided by their standard deviation and multiplied by $\sqrt{365}$.

## Files

### 00_coverage.csv

One row for each day of the recording.

| Column | Meaning |
|:--|:--|
| `day` | date, UTC |
| `hours_recorded` | hours of the day covered by the recording |
| `coins_created` | coins whose creation was recorded |
| `standard`, `special_mode`, `other_currency`, `never_traded`, `partly_seen` | the same coins divided by type; partly seen coins were already trading at their first recorded trade |
| `graduated` | coins of that day that graduated during the recording |
| `with_clean_first_hour` | coins without a gap of more than five blocks in the first hour |

### 00_coin_types.csv

One row for each type of coin.

| Column | Meaning |
|:--|:--|
| `coin_type` | type of coin |
| `coins`, `graduated`, `completed_in_creation_block` | number of coins, of graduated coins, and of coins whose curve was completed in the block of the creation |
| `median_trades`, `trades_90th_percentile` | trades per coin on the curve |
| `median_largest_reserve_sol`, `largest_reserve_90th_percentile_sol` | largest amount of SOL collected by the curve |
| `with_clean_first_hour` | coins with a clean first hour |
| `median_buyers_first_hour`, `buyers_first_hour_90th_percentile` | different wallets that bought in the first hour, coins with a clean first hour |
| `share_without_outside_buyers` | share of those coins in which nobody except the creator bought in the first hour |
| `share_empty_after_1h` | share of those coins with less than 0.05 SOL on the curve after one hour |

### 01_accounts_by_role.csv.gz

Study 1. Accounts of all wallets, added up by window, type of coin, outcome, role and hour of creation of the coin.

| Column | Meaning |
|:--|:--|
| `window` | time from the creation covered by the accounts: `10m`, `1h` or `6h` |
| `coin_type` | `standard` or `special mode` |
| `outcome` | `not graduated`, `graduated later` or `completed in creation block`, within the window |
| `role` | position of the wallet at its first purchase in the coin: `creator`, `same block`, `within 5 s`, `5-60 s`, `1-10 min`, `after 10 min`, `pool only`; then `never bought` (wallets that sold tokens received from others), `agent` (the automatic agent of special-mode coins), `platform` (purchases that the platform makes in the pool after graduation with the SOL it has set aside, whose tokens are destroyed), `unattributed` (net change of the pool before its first recorded trade), `unknown source` (difference between two consecutive balances with no recorded trade) |
| `hour_group` | code of the hour of creation |
| `pairs`, `pairs_ahead` | pairs of wallet and coin, and those with a positive result |
| `bought_sol`, `sold_sol` | purchases and sales, before fees; for `unattributed` and `unknown source` they are net changes and can be negative |
| `fees_sol` | fees paid on purchases and sales |
| `tokens_left_sol` | value of the tokens held at the end of the window, at the average price that all holders would receive if they sold together |
| `result_sol` | result |
| `transfers_exact_sol`, `transfers_prorata_sol` | correction for tokens that moved between wallets, assigned by an exact match of the quantity or in proportion |

### 01_wallets_by_result.csv

Study 1. Number of wallets by number of coins and by total result in the first hour of standard coins, without the creators.

| Column | Meaning |
|:--|:--|
| `coins_touched` | number of coins bought by the wallet, in classes |
| `from_sol`, `to_sol` | limits of the class of total result; the lower limit is excluded and the upper limit included |
| `wallets` | number of wallets |
| `bought_sol`, `result_sol` | total purchases and total result of these wallets |

### 02_coins_standard.csv.gz

Studies 2, 13 and 14 and the section on mistakes. One row for each standard coin with a clean first hour.

| Column | Meaning |
|:--|:--|
| `coin`, `half`, `hour_group` | code of the coin, half of the sample, code of the hour of creation |
| `completed_in_creation_block` | 1 if the curve was completed in the block of the creation |
| `graduated_1h` | 1 if the coin graduated within one hour |
| `reserve_after_block`, `reserve_1_slot`, `reserve_30s`, `reserve_60s`, `reserve_5m`, `reserve_30m`, `reserve_1h` | SOL collected by the curve at the end of the creation block, one block later, and after the time in the name; the value is 85 once the curve is complete |
| `reserve_max_1h` | largest reserve of the first hour |
| `buyers_30s`, `buyers_in_block` | different wallets that bought in the first 30 seconds and in the creation block, creator included |
| `largest_buyer_share_30s` | share of the purchases of the first 30 seconds made by the largest buyer |
| `earlier_launches` | coins launched before by the same creator within the recording |
| `p_graduate` | probability of graduation within one hour given by the model of study 14, whose coefficients are estimated on half 1 |
| `ret_buy_30s` | return of a purchase one block after the thirtieth second, sold one hour after the purchase |
| `ret_first_1m`, `ret_first_5m`, `ret_first_30m`, `ret_first_1h` | return of a purchase executed before all the other buyers of the creation block, sold at the time in the name |
| `ret_d0_1m` to `ret_d250_1h` | return of a purchase executed after the last trade of the block with the delay in the name (0, 1, 2, 5, 10, 25, 50, 100 or 250 blocks), sold 1 minute, 5 minutes, 30 minutes or 1 hour after the creation |
| `ret_at_peak` | purchase with a delay of one block, sold at the highest price of the hour |
| `ret_no_costs` | purchase with a delay of one block, sold after one hour, without fees and without the effect of our order on the price |
| `ret_stop_real` | the same purchase with a stop at −20 percent executed two blocks after the signal |
| `ret_stop_exact` | the same purchase with a stop executed at exactly −20 percent |
| `traded_after_5m` | 1 if the coin has at least one trade after the fifth minute |

### 02_coins_special_mode.csv.gz

Study 2 and the section on mistakes. One row for each special-mode coin with a clean first hour. The columns with the same name have the same meaning as in the previous file.

| Column | Meaning |
|:--|:--|
| `ret_naive_formula` | return of a purchase one block after the creation, sold after one hour, computed with the price formula of standard coins, which is wrong for this type |

### 02_first_place_in_block.csv

Study 2. Coins created on 18 and 19 August 2026 with at least two transactions in the creation block.

| Column | Meaning |
|:--|:--|
| `day` | day of creation |
| `transactions_in_creation_block` | transactions on the coin found in its creation block; the search stopped at six |
| `distance_first_to_second` | difference between the positions of the first and of the second of these transactions among all the transactions of the block; 1 means that they are adjacent |

### 03_price_rules.csv.gz

Study 3. One row for each of the 5,400 rules.

| Column | Meaning |
|:--|:--|
| `reserve_sol`, `coin_age`, `min_buyers` | the signal: the reserve passes this level for the first time while the coin has this age and at least this number of buyers |
| `take_profit`, `stop_loss`, `max_minutes` | the exit: gain, loss or time |
| `trades_1`, `mean_1`, `sd_1`, `won_1` | number of trades, mean return, standard deviation of the returns and share of winning trades in half 1 |
| `trades_2`, `mean_2`, `sd_2`, `won_2` | the same in half 2 |

The t-statistic of a rule is the mean divided by the standard deviation and multiplied by the square root of the number of trades.

### 04_graduates.csv.gz

Studies 4 and 7. One row for each graduated coin with a pool in the recording.

| Column | Meaning |
|:--|:--|
| `class` | `graduated later`, `completed in creation block` or `special mode` |
| `hour_group` | code of the hour of graduation |
| `first_seen_s`, `first_seen_sol`, `first_seen_effective_sol` | seconds from graduation to the first recorded state of the pool, SOL in the pool at that moment, and effective reserve at the same moment |
| `price_1m` to `price_24h` | price at the given time after graduation, divided by the theoretical opening price of the pool (84.99 SOL for 206.9 million tokens) |
| `ret_in1m_out5m` to `ret_in1h_out24h` | return of a purchase at the first time after graduation, sold after the second time; for `out24h` the sale is 23.6 hours after graduation |
| `share_value_in5m_out1h` to `share_value_in1h_out24h` | value of a share of the pool at the second time divided by its value at the first, equation (1) of study 10 |
| `sol_ratio_in5m_out1h` to `sol_ratio_in1h_out24h` | SOL in the pool at the second time divided by SOL in the pool at the first |
| `largest_one_block_fall` | largest fall of the price between a block and the next recorded one, in the first 24 hours |
| `minutes_to_that_fall` | minutes from graduation to that fall |

### 04_pool_price_check.csv

Comparison of the recorded trades of at least 0.05 SOL with the price computed in two ways, from the SOL balance of the pool alone and from the effective reserve. The reserve of each trade is estimated only from the trades that came before it. The error is the amount of SOL that the trade should have moved, or its effective reserve, divided by the recorded one, minus 1, in percent. See the [common definitions](../studies/00-definitions.md) and [data that misled us](../mistakes/05-data-that-misled.md).

| Column | Meaning |
|:--|:--|
| `coin_type`, `side` | `standard` or `special mode`; `purchase` or `sale` |
| `sol_in_pool_from`, `sol_in_pool_to` | class of the SOL balance of the pool before the trade |
| `trades`, `coins` | number of trades and of coins |
| `median_effective_over_balance` | median of the effective reserve divided by the SOL balance |
| `balance_only_error_median`, `balance_only_within_1_1` | median error with the balance alone, and percentage of trades with an error below 1.1 percent |
| `effective_error_median`, `effective_within_1_1`, `effective_error_p05`, `effective_error_p95` | the same for the effective reserve, with the fifth and the ninety-fifth percentile of the error |

### 05_wallets_both_halves.csv.gz

Study 5. One row for each wallet with at least ten standard coins in both halves. Results refer to the first hour of each coin. Coins created by the wallet are excluded.

| Column | Meaning |
|:--|:--|
| `coins_1`, `bought_1_sol`, `result_1_sol`, `share_ahead_1` | coins bought, purchases, result and share of coins with a gain in half 1 |
| `good_1` | 1 if the wallet satisfies in half 1 the definition of good trader given in the study |
| `coins_2`, `bought_2_sol`, `result_2_sol`, `share_ahead_2`, `good_2` | the same in half 2 |
| `copies_2`, `mean_copy_return_2` | purchases of the wallet that could be copied in half 2, and mean return of the copies with a delay of two blocks |

### 05_copies_of_good_wallets.csv.gz

Study 5. One row for each copied purchase in half 2 of the wallets with `good_1` equal to 1, including wallets that are not in the previous file because they bought fewer than ten coins in half 2.

| Column | Meaning |
|:--|:--|
| `wallet`, `coin`, `hour_group` | codes |
| `in_pool` | 1 if the first purchase of the wallet took place in the pool |
| `hold_s` | seconds between the first purchase and the first sale of the wallet; empty if it did not sell |
| `ret_2_slots`, `ret_20_slots` | return of a copy that buys and sells after the wallet with a delay of 2 or 20 blocks |
| `ret_2_slots_60m` | return of a copy with a delay of 2 blocks, sold after 60 minutes |

### 05_copies_of_all_wallets_by_hour.csv

Study 5. Copies in half 2 of all the wallets, added up by hour.

| Column | Meaning |
|:--|:--|
| `rule` | delay and exit of the copy |
| `copies`, `sum_of_returns`, `won` | number of copies, sum of their returns, number of winning copies |

### 06_suspect_wallets.csv.gz

Study 6. One row for each standard coin of half 2 bought by at least one wallet, other than the creator, in the first 60 seconds. The copied purchase is the first one of a suspect wallet, or the first one of any wallet if no suspect wallet bought.

| Column | Meaning |
|:--|:--|
| `suspect_bought` | 1 if at least one suspect wallet bought in the first 60 seconds |
| `graduated` | 1 if the coin graduated during the recording |
| `reserve_paid_sol` | reserve of the curve when our order is executed, two blocks after the copied purchase, rounded to one decimal |
| `ret_2_slots`, `ret_20_slots`, `ret_2_slots_60m` | as in the previous files |

### 07_exit_rules.csv

Study 7. One row for each class of coins and each of the 60 exit rules, with a purchase at the first recorded state of the pool.

| Column | Meaning |
|:--|:--|
| `class`, `take_profit`, `stop_loss`, `max_minutes` | class of the coin and exit rule |
| `trades`, `mean`, `se`, `median`, `won` | number of trades, mean return, standard error clustered by hour, median, share of winning trades |
| `mean_of_winners`, `mean_of_losers` | mean return of the trades with a gain and of the others |

### 08_jumps.csv

Study 8. One row for each coin with a jump of 30 percent.

| Column | Meaning |
|:--|:--|
| `coin`, `class`, `hour_group` | as in `04_graduates` |
| `minutes_after_graduation` | time of the signal, rounded to ten minutes |
| `pool_sol` | SOL in the pool at the purchase, one minute after the signal |
| `ret_1h`, `ret_6h`, `ret_to_24h` | return of a sale after one hour, after six hours, and about 24 hours after graduation |

### 08_large_coin_jumps.csv

Study 8. One row for each daily gain of at least 30 percent of six large coins.

| Column | Meaning |
|:--|:--|
| `period` | period of the event |
| `jump` | gain of the day |
| `ret_1d`, `ret_3d`, `ret_7d` | return of a purchase at the close of that day, sold after 1, 3 or 7 days, with a cost of 0.1 percent on each side |

### 09_calls_live.csv

Study 9. One row for each call followed live. A multiple is the final value divided by the amount invested, before costs. The net return of the study is 0.97 times the multiple, minus 1.

| Column | Meaning |
|:--|:--|
| `week` | week of the live period |
| `delay_s` | seconds between the publication of the message and our reading of the price, rounded to ten |
| `coin_age` | age of the coin at the time of the call |
| `strict_rule` | 1 if the call satisfies the filter written before the live period |
| `multiple_double_or_half` | exit when the price doubles or falls by half |
| `multiple_half_at_2x_half_at_5x` | half of the position sold at twice the price and half at five times |
| `multiple_trailing_30`, `multiple_trailing_40`, `multiple_trailing_50` | exit when the price falls by 30, 40 or 50 percent from its highest value |

### 09_calls_past.csv

Study 9. One row for each past call, with an exit when the price doubles or falls by half. A multiple of 0 means that no price exists after that moment and the call is counted as a total loss.

| Column | Meaning |
|:--|:--|
| `multiple_at_displayed_time` | final value with a purchase at the time shown by the channel |
| `minutes_until_readable` | minutes from that time to the first message, never edited, that contains the address of the coin, rounded to five |
| `multiple_at_first_readable_text` | final value with a purchase at that second time |

### 10_opening_liquidity.csv

Study 10. One row for each new pool observed.

| Column | Meaning |
|:--|:--|
| `window` | first or second period of observation |
| `coin_type` | `standard` or `special mode` |
| `sol_at_start` | SOL in the pool at the first observation, two significant digits |
| `share_left_1h`, `share_left_6h`, `share_left_24h`, `share_left_72h` | value of a share of the pool after the given time divided by its value at the start, equation (1) of the study |
| `sol_left_1h` to `sol_left_72h` | SOL in the pool after the given time divided by SOL at the start |
| `kept_outside_1h` to `kept_outside_72h` | value after the given time of the same SOL and tokens kept outside the pool, divided by the value at the start |

### 11_liquidity_by_size.csv

Study 11. Totals of the positions by period and size of the deposit.

| Column | Meaning |
|:--|:--|
| `period`, `deposit_size_sol` | period, and class of the deposit |
| `positions`, `share_ahead` | number of positions, and share with a positive net result |
| `deposits_sol`, `net_sol` | sum of the deposits and of the net results, after the costs described in the study |

### 11_liquidity_wallets.csv

Study 11. One row for each wallet active in period 1 and present in period 2.

| Column | Meaning |
|:--|:--|
| `good_in_1` | 1 if the wallet is in the highest fifth of period 1 |
| `positions_1`, `pools_1`, `t_statistic_1`, `deposits_1_sol`, `net_1_sol` | positions, pools, t-statistic of the mean return by pool, deposits and net result in period 1, with the restrictions on type and size described in the study |
| `positions_2_filtered`, `deposits_2_filtered_sol`, `net_2_filtered_sol`, `tokens_left_2_filtered_sol`, `share_ahead_2_filtered` | period 2 with the same restrictions: positions, deposits, net result, value of the tokens left when the positions were closed, share of positions ahead |
| `positions_2_all`, `deposits_2_all_sol`, `net_2_all_sol`, `tokens_left_2_all_sol`, `share_ahead_2_all` | period 2 with all the positions from 0.5 to 500 SOL |

### 11_wallet_with_most_wins.csv

Study 11. The positions of the wallet with the highest share of winning positions, in the order in which they were closed.

| Column | Meaning |
|:--|:--|
| `period`, `order` | period, and order of closing |
| `deposit_sol`, `gross_sol`, `net_sol` | deposit, and result before and after our costs |

### 12_grid_daily.csv.gz

Study 12. One row for each day and side of the grid with constant size, from 1 January 2024 to 30 November 2026. The amounts are added over the six coins.

| Column | Meaning |
|:--|:--|
| `date`, `side` | day, and `long` or `short` |
| `gross_usd` | result of the day before costs, including the change in value of the open positions |
| `limit_volume_usd`, `market_volume_usd` | volume of the orders at a limit price and at the market price |
| `position_usd_minutes` | value of the open position added up over the minutes of the day |

### 13_levels.csv.gz

Study 13. One row for each coin and each level reached by its reserve in the first hour.

| Column | Meaning |
|:--|:--|
| `coin`, `hour_group` | codes, the same as in `02_coins_standard` |
| `level_sol` | level reached |
| `reserve_paid_sol` | reserve two blocks after the level was reached, at which a purchase could be executed |
| `curve_already_closed` | 1 if the curve was complete before that moment |
| `graduated_1h` | 1 if the coin graduated within one hour of the creation |
| `graduated_ever` | 1 if the coin graduated at any time during the recording |
