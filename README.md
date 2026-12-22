# Wolves ORB + BBR: TradingView signals indicator and backtest strategy

Two Pine Script v5 scripts for **5-minute charts of US stocks and ETFs**.

| File | What it is |
|---|---|
| [`wolves_orb_bbr_signals.pine`](wolves_orb_bbr_signals.pine) | Indicator. Prints a **BUY CALLS** or **BUY PUTS** label when a 5-minute candle closes on a valid setup, with a strike idea, the stop and the first trim. Also draws the key levels, a live status table, trade-management labels and alert conditions. |
| [`wolves_orb_bbr_backtest.pine`](wolves_orb_bbr_backtest.pine) | The same logic as a strategy, so you can run it in TradingView's Strategy Tester. |

> **Unofficial and for education only.** This is an independent implementation of the 15-minute ORB rules taught by NoRiskNoPremium and the BBR (break and retest) rules taught by Mr. Banks of the WolvesOfWealth trading community. It is not affiliated with or endorsed by them, it is not their indicator, and it is not financial advice. Read [the backtest section](#backtest-what-to-expect) before you trust a label.

## The setups

Every decision is made when a 5-minute candle **closes**, so labels do not repaint. The 8/21 EMA and the ATR are calculated on regular-hours candles only, so you get the same signals with extended hours on or off. All times are New York time, whatever time zone your chart uses.

### ORB: opening-range break, retest, hold (the BUY labels)

1. **Range.** Mark the high and low of the first 15 minutes (09:30 to 09:45).
2. **Break.** A 5-minute candle closes beyond the range.
3. **Retest.** Price trades back to the broken level (within 0.5 ATR of it).
4. **Hold.** A later candle closes back beyond the level and on the trend side of the 8 EMA. The label prints at that close.

Filters:

- **Stop:** just past the retest low (calls) or retest high (puts), with a 0.1 ATR buffer. Never tighter than 0.35 ATR; the setup is skipped if the stop would be wider than 2.5 ATR.
- **Room:** the next key level ahead (previous-day high/low, premarket high/low, the other side of the range) must be at least 1R away, otherwise the script keeps waiting.
- **Chop:** one failed break (a close back through the level by more than 0.35 ATR) and that side is ignored for the rest of the day.
- **Time:** entries until 12:00 only, at most 24 candles after the break, at most 4 signals a day.
- **Grade:** A = inside the previous day's range, A+ = beyond the previous day's high (calls) or low (puts).

### BBR: break and retest of premarket and previous-day levels (small "BBR" labels)

The same break, retest and hold on the premarket high/low and the previous-day high/low, where the retest zone is the level or the 8 EMA (whichever is closer to price). It also needs the 8 EMA above the 21 EMA for calls (below for puts) and a candle that closes in the trade direction. Entries until 15:00.

By default these print as small blue/orange **BBR** labels rather than BUY labels, because this module did not test well (see below). You can switch that in the settings.

## Install

1. Open a 5-minute chart on TradingView and open the **Pine Editor**.
2. Create a new indicator, replace everything with the contents of `wolves_orb_bbr_signals.pine`, save, and click **Add to chart**.
3. For the tester, do the same with `wolves_orb_bbr_backtest.pine` and open the **Strategy Tester** tab.

On any other timeframe the table says "SWITCH TO THE 5-MINUTE CHART" and nothing else is drawn.

## Reading the chart

A label looks like this:

```
BUY PUTS 726P @726.28
A+  ORB LOW retest rejected
stop 727.56  trim 725.00
```

- **726P** is a strike idea: the first out-of-the-money strike (set the strike spacing in the settings, or 0 to hide it).
- **@726.28** is the close of the signal candle, which is the entry price the stats use.
- **stop** is where the idea is wrong. **trim** is +1R, where R is the distance from entry to stop.
- Dotted red and green lines mark the stop and the trim. Gray labels mark **TRIM**, **EXIT** and **STOPPED**.
- The table shows where each ORB level stands right now (waiting, broken, "RETEST NOW") and the running stats for the history loaded on your chart.

The management rule behind the gray labels and the stats: half off at +1R, stop to entry, the rest out on a 5-minute close through the 8 EMA or at 15:55.

## Settings

| Setting | Default | Notes |
|---|---|---|
| ORB | on | The BUY labels. |
| BBR | Setup label | Off, Setup label (watch only) or BUY label (treated like ORB). |
| A+ momentum | off | Also buy a strong break candle beyond the previous day's high/low without waiting for a retest. |
| Extra key levels | empty | Comma-separated prices. Traded like BBR levels and counted as the next level when checking room. |
| Strike spacing | 1 | For the contract idea on the label. |
| Rules | tested values | Retest zone, failed-break distance, stop buffer, room, time limits, cooldown, daily cap. |
| Display | | Levels, management labels, table and its position, the regular-hours EMAs. |

## Alerts

Create an alert, pick the indicator as the condition, then one of:

- `Wolves: any BUY signal`
- `Wolves: BUY CALLS` / `Wolves: BUY PUTS`
- `Wolves: BBR setup`
- `Wolves: trim or exit`

Set the trigger to **Once per bar close**. The BUY messages carry the direction (1 = calls, -1 = puts), the stop and the trim. TradingView shows its standard "may repaint" caution on alerts from this script, most likely because it reads premarket data from another timeframe; the signals themselves are only calculated on closed candles.

## Backtest: what to expect

Rule tested: in at the close of the signal candle, half off at +1R, stop to entry, rest out on a 5-minute close through the 8 EMA or at 15:55. Results are in R (one R = the distance from entry to stop), measured on the share price, with no commissions, slippage or option spreads. Data: 5-minute regular-hours candles, mid-June to December 22, 2026.

| Ticker | Module | Signals | Reached +1R | Average per signal | Profit factor |
|---|---|---|---|---|---|
| SPY | ORB | 84 | 50% | +0.25R | 1.50 |
| SPY | BBR | 116 | 50% | -0.01R | 0.99 |
| QQQ | ORB | 104 | 53% | +0.18R | 1.38 |
| QQQ | BBR | 106 | 45% | -0.15R | 0.72 |
| IWM | ORB | 102 | 55% | +0.11R | 1.26 |
| IWM | BBR | 107 | 55% | +0.06R | 1.14 |
| NVDA | ORB | 84 | 54% | +0.05R | 1.12 |
| NVDA | BBR | 109 | 45% | -0.05R | 0.91 |
| TSLA | ORB | 78 | 44% | -0.17R | 0.70 |
| TSLA | BBR | 93 | 47% | -0.04R | 0.92 |

How to read that honestly:

- **The edge is thin and lumpy.** On SPY, three trades made 89% of the ORB profit. Without them the profit factor is 1.06. A 90% bootstrap range for the true average is -0.06R to +0.57R.
- **It was tuned on part of this data.** The rules were set on August 17 to December 22 (54 signals, profit factor 1.81). On the two months held back, June 16 to August 14, SPY ORB was flat (30 signals, profit factor 0.94).
- **Puts did the work.** SPY ORB puts had a profit factor of 2.20, calls 0.97. SPY finished the window lower than it started, so this may just be the market.
- **A+ was not better than A.** Profit factor 1.12 against 2.06 on SPY.
- **BBR showed no edge** on SPY and mixed results elsewhere, which is why it is a watch label by default.
- **Index ETFs only, if at all.** NVDA was marginal and TSLA lost.
- **Options are not shares.** These numbers say nothing about option spreads or time decay, and a same-day (0DTE) option can lose 100% of what you paid.

TradingView's Strategy Tester shows a higher profit factor than the indicator's own table (1.67 against 1.55 on SPY for June 22 to December 22, 2026, risking $100 a trade for +$2,637). The whole difference is four candles that touched both the stop and the +1R target: the tester assumes the target came first, the indicator's table counts them as losses.

Past results do not predict future results. If you want to trust it, forward-test it on paper first.

## Check your copy

With default settings on AMEX:SPY, 5-minute, regular hours, the table on December 22, 2026 read 84 BUY signals over 129 days, total +22.5R, profit factor 1.55. Each of those signals is listed in [`backtest/spy_orb_signals_2026-06-22_to_2026-12-22.csv`](backtest/spy_orb_signals_2026-06-22_to_2026-12-22.csv) with its time, side, entry, stop, trim and result, so you can compare any of them with your chart. TradingView only loads a fixed number of candles, so the totals on your chart move as the window rolls forward.

The Pine logic was checked against a separate Python implementation of the same rules: identical on SPY signal by signal (same candle, same stop, same result) and identical in count and total on QQQ, IWM, NVDA and TSLA.

## License and credits

MIT License, see [LICENSE](LICENSE). Use it, copy it, change it.

The trading rules are from the lessons of NoRiskNoPremium (ORB) and Mr. Banks (BBR). The code, the filters, the tests and any mistakes are this repository's.
