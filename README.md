# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T20:35:05.000147+00:00 · 99182 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.79 (-25.21%)

Closed trades 344, win rate 39.0%, fees £8.64, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 45603 decisions in 3672 calls, $0.5628 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T20:35 | 1 / 8 / 21 | cash |  |
| Breezy | 2026-12-15T20:35 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-15T20:35 | 4 / 20 / 6 | COIN 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.38 | 13.38 | 0 | — | 4.76 | 1.63 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.37 | 3.46 | -4.07 | 201 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.44 | -0.56 | 0 | — | -5.04 | -1.14 | -8.82 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.28 | -2.72 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.71 | -4.29 | 82 | 45.1 | -0.65 | 0.08 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.04 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.75 | -7.25 | 0 | — | -9.93 | -2.45 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 90.98 | -9.02 | 343 | 32.1 | -3.45 | -0.91 | -8.94 | 218 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.44 | -10.56 | 55 | 23.6 | -12.45 | -1.65 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.90 | -11.10 | 0 | — | -12.54 | -2.56 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -1.98 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.57 | -14.43 | 602 | 34.9 | -3.80 | -1.05 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 85.26 | -14.74 | 133 | 21.8 | -8.87 | -6.91 | -10.67 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.37 | -20.63 | 27 | 22.2 | -13.86 | -3.53 | -15.43 | 19 |
| 25 | Opening range 15m | breakout | 75.04 | -24.96 | 790 | 32.4 | -14.29 | -3.82 | -17.90 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -22.89 | -4.09 | -24.36 | 134 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.68 | -28.32 | 3 | 0.0 | -16.33 | -1.73 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.23 | -30.77 | 286 | 29.0 | -29.53 | -6.19 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.11 | -31.89 | 120 | 13.3 | -31.66 | -7.99 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.50 | -7.18 | -30.75 | 134 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.34 | -34.66 | 342 | 20.5 | -41.74 | -7.28 | -42.06 | 293 |
| 36 | Max aggression: 1-day momentum | meta | 65.34 | -34.66 | 43 | 27.9 | -58.15 | -3.51 | -61.17 | 35 |
| 37 | Daily: Momentum burst | daily | 65.33 | -34.67 | 40 | 15.0 | -36.80 | -5.00 | -37.87 | 32 |
| 38 | Max aggression: 5-day momentum | meta | 63.72 | -36.28 | 34 | 35.3 | -65.17 | -3.34 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.98 | -37.02 | 272 | 21.7 | -34.07 | -5.81 | -36.99 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.98 | -8.89 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.23 | -7.02 | -30.23 | 171 |
| 42 | RSI momentum · 1h | momentum | 59.61 | -40.39 | 250 | 16.8 | -38.00 | -7.73 | -38.33 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.83 | -41.17 | 172 | 9.9 | -37.41 | -8.94 | -37.57 | 110 |
| 44 | Donchian 20/10 · 1h | breakout | 58.68 | -41.32 | 236 | 19.5 | -37.61 | -7.30 | -38.53 | 177 |
| 45 | Stochastic reversion · 1h | reversion | 58.36 | -41.64 | 561 | 36.0 | -37.74 | -3.93 | -39.79 | 438 |
| 46 | Hold BTC | benchmark | 57.95 | -42.05 | 7 | 14.3 | -44.72 | -5.06 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.24 | -43.76 | 727 | 24.5 | -43.34 | -7.50 | -43.69 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.49 | -44.51 | 225 | 13.8 | -38.15 | -8.23 | -38.27 | 149 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -45.26 | -9.74 | -45.43 | 204 |
| 50 | ROC + volume · 1h | momentum | 53.83 | -46.17 | 574 | 26.8 | -41.21 | -7.37 | -41.35 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.15 | -46.85 | 381 | 13.4 | -40.14 | -8.20 | -40.94 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.83 | -10.07 | -61.13 | 645 |
| 53 | MFI reversion · 1h | reversion | 50.84 | -49.16 | 707 | 32.4 | -36.49 | -5.23 | -41.02 | 188 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.72 | -8.91 | -55.93 | 592 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.87 | -99.16 | 5452 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.62 | -29.40 | -83.64 | 1362 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.00 | -40.24 | -93.00 | 2292 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.25 | -26.40 | -90.29 | 1826 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.48 | -30.36 | -89.48 | 2140 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.02 | -25.28 | -85.07 | 1776 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.90 | -97.79 | 3303 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -41.49 | -95.95 | 3185 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.10 | -31.65 | -92.11 | 2067 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.20 | -29.10 | -79.46 | 1479 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.56 | -99.75 | 6202 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.20 | -8.51 | -54.66 | 494 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.50 | -32.20 | -92.51 | 2410 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.39 | -34.30 | -93.39 | 2957 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.37 | -99.78 | 5839 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.24 | -36.37 | -92.24 | 2113 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.73 | -19.85 | -51.34 | 628 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.08 | -23.92 | -83.22 | 1777 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.22 | -11.57 | -59.23 | 1158 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.83 | -48.63 | -96.83 | 3041 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.70 | -4.31 | -44.14 | 260 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.31 | -7.00 | -46.87 | 476 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.59 | -99.23 | 5069 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.49 | -21.58 | -70.49 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.30 | -37.86 | -94.31 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.46 | -4.61 | -40.44 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.84 | -5.05 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.43 | -28.69 | -82.58 | 1532 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.14 | -99.76 | 6353 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.12 | -29.27 | -93.19 | 2533 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.77 | -22.10 | -86.91 | 1995 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.76 | -29.58 | -91.81 | 2086 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.79 | -98.39 | 4008 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -41.62 | -90.64 | 2205 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.84 | -27.95 | -66.97 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.85 | -19.72 | -67.35 | 1067 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.70 | -16.68 | -86.72 | 1869 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -45.42 | -98.31 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -94.23 | -99.91 | 7857 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.73 | -5.54 | -42.67 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T20:30 | ROC + volume · 1h | buy | SQQQ | 2.72 | — | rebalance up |
| 2026-12-15T20:30 | ROC + volume · 1h | buy | SOL-USD | 5.31 | — | rebalance up |
| 2026-12-15T20:30 | ROC + volume · 1h | sell | AMZN | 13.37 | -0.15 | exit signal |
| 2026-12-15T20:30 | Heikin-Ashi · 1h | buy | ETHU | 14.05 | — | entry signal |
| 2026-12-15T20:30 | EMA 9/21 cross · 1h | sell | AMZN | 13.22 | -0.13 | exit signal |
| 2026-12-15T20:30 | Opening range 30m | buy | BITX | 4.28 | — | rebalance up |
| 2026-12-15T20:30 | Opening range 15m | buy | BITX | 3.77 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | buy | ETHU | 8.32 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | buy | AMD | 4.35 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | sell | PLTR | 16.79 | -0.23 | stop-loss |
| 2026-12-15T20:25 | Opening range 15m | buy | AMD | 3.82 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 15m | sell | PLTR | 14.71 | -0.20 | stop-loss |
| 2026-12-15T20:15 | Stochastic reversion · 1h | buy | COIN | 2.92 | — | entry |
| 2026-12-15T20:15 | Stochastic reversion · 1h | sell | SPY | 2.93 | -0.01 | rebalance down |
| 2026-12-15T20:10 | MFI reversion · 1h | buy | MSTR | 7.26 | — | entry |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | TSLA | 5.66 | -0.01 | target is flat |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | TNA | 5.63 | -0.04 | target is flat |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | GOOGL | 5.66 | -0.01 | target is flat |
| 2026-12-15T20:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.07 | — | entry signal |
| 2026-12-15T20:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | TSLA | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | TNA | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | GOOGL | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | AMZN | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | SOL-USD | 4.52 | 0.04 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | ETH-USD | 7.02 | 0.09 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | COIN | 4.55 | 0.04 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | BTC-USD | 7.03 | 0.08 | rebalance down |
| 2026-12-15T19:30 | MFI reversion · 1h | buy | SQQQ | 5.15 | — | entry |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | SOL-USD | 2.55 | 0.03 | rebalance down |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | COIN | 2.60 | 0.02 | rebalance down |
| 2026-12-15T19:30 | Trend pullback · 1h | buy | META | 21.32 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | buy | AMD | 14.08 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | sell | PLTR | 13.99 | -0.14 | exit signal |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | SOL-USD | 4.13 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | ETH-USD | 4.09 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | COIN | 4.23 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | BTC-USD | 4.14 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | SQQQ | 8.44 | 0.03 | target is flat |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | MSTR | 6.30 | -0.06 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 20:35:05.000147+00:00 -> 2026-12-15 20:45:05.000147+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
