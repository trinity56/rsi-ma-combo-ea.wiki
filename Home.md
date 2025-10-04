Welcome to the rsi-ma-combo-ea wiki!


**RSI+MA Combo EA** is a professional trading robot for MetaTrader 4 & 5, combining RSI, Moving Average, and ADX for robust trade signals.
It features trailing stop, break-even, daily trading limits, time filters, dynamic exit logic, and broker safety checks.

**Main Features:**
- Entry signals: RSI, MA, ADX confirmation
- Trailing stop & break-even
- Dynamic exit after multi-bar confirmation
- Daily profit/loss pause
- Time filter for trading hours
- Safety: broker stoplevel checks, unique MagicNumber

See [Setup Guide](Setup-Guide.md) for installation and configuration.



# FAQ

### Can I run this EA on multiple charts/symbols?
Yes, but always set a unique MagicNumber for each instance.

### Does it work on both MT4 and MT5?
Yes! Use the corresponding `.mq4` or `.mq5` file.

### How do I set daily trading limits?
Enable `UseDailyLimit` and set `DailyProfitTarget`, `DailyLossLimit`, and `PauseDurationHours`.

### What happens if my broker's StopLevel is too high?
The EA will not open trades if your stop loss or take profit is below the broker's minimum.

### Can I backtest it?
Yes! Use MetaTrader’s strategy tester. See `test/backtest-sample.html` for a sample report format.




# Troubleshooting

## No trades opening?
- Check your broker's minimum StopLevel.
- Verify trading hours and time filter settings.
- Ensure you have enough margin and the correct inputs.

## Frequent requotes or errors?
- Increase slippage setting if available.
- Check for internet connection or broker issues.

## EA stops trading after some profits or losses?
- Daily limit logic is working. Trading resumes after the pause duration.

## Where to get help?
- Ask questions in this wiki or open an issue in the GitHub repo!

---

For more advanced support, see [Advanced Usage Guide](docs/advanced-usage.md) in the main repo.

