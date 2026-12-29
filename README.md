
# Mean Reversion Strategy

## 1. Objective

- Build a mean reversion trading strategy using Z-scores.
- Backtest entry and exit rules.
- Evaluate the impact of transaction costs.
- Compare strategy performance against buy-and-hold.

## 2. Dataset

- Stock: AAPL
- Source: Yahoo Finance
- Period: 2006–2025
- Observations: 5,031
- Price: Adjusted Closing Price
- Rolling Window: 20 Trading Days
- Transaction Cost: 0.1% per transaction

## 3. Important Concepts

### Mean Reversion

The tendency of a variable to move back toward its average after deviating from it.

In financial markets, mean reversion assumes that unusually high or low prices may return toward a historical average.

This is not guaranteed.

### Rolling Mean

The average of the most recent observations within a fixed window.

Our rolling mean uses the most recent 20 closing prices.

### Rolling Standard Deviation

Measures how much recent closing prices fluctuate around their rolling average.

Our rolling standard deviation uses the most recent 20 closing prices.

### Z-Score

Measures how far the current price is from its recent average in standard deviation units.

Z-Score = (Closing Price - Rolling Mean) / Rolling Standard Deviation

- Z-score = 0: Price equals its rolling average.
- Z-score = -2: Price is two standard deviations below its rolling average.
- Z-score = +2: Price is two standard deviations above its rolling average.

### Win Rate

The percentage of completed trades that are profitable.

Win Rate = Winning Trades / Total Trades

A high win rate does not guarantee strong profitability because losses can be larger than profits.

### Transaction Costs

Costs incurred when buying or selling an asset.

Our model deducts 0.1% at entry and exit.

Net Trade Return = (1 + Trade Return) × (1 - Transaction Cost)^2 - 1

Small recurring transaction costs can significantly reduce long-term compounded returns.

## 4. Trading Rules

Buy:
- Z-score is less than or equal to -2.
- No stock is currently owned.

Hold:
- Stock is owned and the exit condition is not met.

Sell:
- Z-score is greater than or equal to zero.

Additional Rules:
- Long-only strategy.
- Use previous day's Z-score for next-day close execution.
- Close any remaining position on the final trading day.
- Reinvest proceeds after each trade.
- No interest earned while holding cash.

## 5. Results

| Metric | Result |
|---|---:|
| Completed Trades | 70 |
| Winning Trades | 51 |
| Win Rate | 72.86% |
| Gross Return | 135.36% |
| Net Return | 104.60% |
| Annualized Net Return | 3.64% |
| Buy-and-Hold Net Return | 11,894.94% |

Transaction costs reduced total compounded return
by 30.76 percentage points.

## 6. Key Findings

- Mean reversion does not guarantee profitable trades.
- A price can return to its rolling mean even when the rolling mean has decreased.
- High win rates do not guarantee high total returns.
- Frequent trading can substantially increase transaction costs.
- The strategy underperformed buy-and-hold during the historical testing period.
- Benchmark comparison is important when evaluating trading strategies.

## 7. Limitations

- Only one stock was tested.
- Fixed 20-day rolling window and Z-score thresholds.
- No stop-loss.
- No slippage.
- No short selling.
- No interest on uninvested cash.
- No separate out-of-sample validation.
- No daily volatility or drawdown comparison.

## 8. Conclusion

Successfully implemented a mean reversion trading
strategy using rolling Z-scores.

Despite achieving a win rate of 72.86%, the strategy
substantially underperformed buy-and-hold.

The results highlight the importance of evaluating
overall profitability, transaction costs and benchmark
performance rather than relying on win rate alone.
