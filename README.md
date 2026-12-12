# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-12T14:55:05.000156+00:00 · 94559 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 13365 decisions in 2673 calls, $0.1861 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-12T14:55 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-12T14:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-12T14:55 | 2 / 3 / 0 | ETH-USD 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.20 | +13.94% | 7 |
| MACD zero-line | UPRO | 2.08 | +2.25% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | ETHU | 1.67 | +16.01% | 20 |
| Stochastic reversion | SQQQ | 1.57 | +6.57% | 16 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.80 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.13 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.29 | -0.18 | -4.56 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.31 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.04 | -0.15 | -13.58 | 67 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -9.06 | -7.82 | -9.46 | 49 |
| 14 | Agent (rotation) | meta | 90.40 | -9.60 | 329 | 32.8 | -1.84 | -0.41 | -9.23 | 234 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.47 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.43 | -6.19 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.37 | -18.63 | 97 | 20.6 | -14.31 | -4.64 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.04 | -1.36 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -23.88 | -4.19 | -25.91 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.31 | -4.54 | -23.45 | 218 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.54 | -6.65 | -17.99 | 74 |
| 29 | Parabolic SAR · 1h | trend | 72.70 | -27.30 | 274 | 29.9 | -26.23 | -5.50 | -27.33 | 188 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -28.88 | -6.59 | -30.09 | 134 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 68.13 | -31.87 | 333 | 21.0 | -40.67 | -6.91 | -41.49 | 307 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.93 | -36.06 | 266 | 21.8 | -39.33 | -6.62 | -40.12 | 213 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.02 | -37.98 | 259 | 24.7 | -35.84 | -8.82 | -36.27 | 191 |
| 41 | MACD zero-line · 1h | trend | 61.70 | -38.30 | 238 | 21.8 | -31.71 | -7.27 | -32.29 | 191 |
| 42 | RSI momentum · 1h | momentum | 61.33 | -38.67 | 243 | 16.9 | -39.63 | -7.95 | -40.12 | 184 |
| 43 | Hold BTC | benchmark | 61.08 | -38.92 | 7 | 14.3 | -42.85 | -4.75 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 60.76 | -39.24 | 227 | 19.4 | -36.62 | -7.05 | -37.51 | 178 |
| 45 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.69 | -3.96 | -40.19 | 453 |
| 46 | EMA 20/50 cross · 1h | trend | 60.09 | -39.91 | 168 | 9.5 | -36.60 | -9.04 | -37.82 | 117 |
| 47 | Heikin-Ashi · 1h | trend | 57.78 | -42.22 | 705 | 24.8 | -42.46 | -7.17 | -43.18 | 611 |
| 48 | OBV trend · 1h | momentum | 57.42 | -42.58 | 414 | 19.6 | -41.76 | -9.28 | -42.05 | 205 |
| 49 | Triple EMA stack · 1h | trend | 56.98 | -43.02 | 217 | 14.3 | -39.08 | -8.91 | -39.48 | 147 |
| 50 | ROC + volume · 1h | momentum | 56.89 | -43.12 | 559 | 27.2 | -39.46 | -6.97 | -39.70 | 307 |
| 51 | EMA 9/21 cross · 1h | trend | 55.92 | -44.08 | 368 | 13.9 | -39.40 | -7.90 | -40.00 | 289 |
| 52 | MACD cross · 1h | trend | 51.88 | -48.12 | 602 | 22.1 | -54.13 | -8.43 | -54.87 | 507 |
| 53 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.77 | -5.75 | -43.41 | 196 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.42 | -9.63 | -60.98 | 680 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.64 | -9.38 | -57.93 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.07 | -37.48 | -99.07 | 5423 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.73 | -29.05 | -83.87 | 1394 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.30 | -41.63 | -93.32 | 2316 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.63 | -26.00 | -90.66 | 1863 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.62 | -29.81 | -89.65 | 2171 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.61 | -24.69 | -84.62 | 1740 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.11 | -97.85 | 3350 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -43.23 | -96.09 | 3234 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.53 | -33.34 | -92.54 | 2168 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.30 | -29.91 | -79.30 | 1500 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -52.36 | -99.74 | 6310 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.84 | -32.26 | -92.87 | 2448 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -33.65 | -93.17 | 2938 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.80 | -99.79 | 5942 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.41 | -36.32 | -92.43 | 2146 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.49 | -18.59 | -50.49 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.38 | -23.31 | -82.39 | 1766 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.79 | -11.16 | -59.40 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -48.31 | -96.82 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.34 | -3.02 | -35.23 | 184 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.37 | -7.61 | -51.13 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -53.38 | -99.22 | 5147 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.55 | -21.76 | -70.67 | 1208 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.33 | -38.06 | -94.35 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.78 | -4.80 | -43.48 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.48 | -28.61 | -82.49 | 1562 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.89 | -99.75 | 6468 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.06 | -28.92 | -93.14 | 2554 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.26 | -21.12 | -86.40 | 2055 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.97 | -28.51 | -91.97 | 2145 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -46.00 | -98.40 | 4071 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.78 | -41.38 | -90.78 | 2233 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.35 | -27.62 | -66.35 | 746 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.69 | -19.68 | -67.78 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.93 | -16.77 | -87.15 | 1871 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -44.76 | -98.30 | 4458 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -90.40 | -99.92 | 7991 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.88 | -5.21 | -44.07 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-12T14:00 | OBV trend · 1h | buy | BTC-USD | 14.34 | — | entry signal |
| 2026-12-12T14:00 | RSI momentum · 1h | buy | ETH-USD | 14.33 | — | entry signal |
| 2026-12-12T14:00 | Supertrend · 1h | buy | BTC-USD | 15.98 | — | entry signal |
| 2026-12-12T14:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 14.54 | — | entry signal |
| 2026-12-12T12:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.23 | — | entry signal |
| 2026-12-12T11:20 | MACD zero-line · 1h | buy | XRP-USD | 3.06 | — | rebalance up |
| 2026-12-12T11:20 | MACD zero-line · 1h | sell | ETH-USD | 3.06 | -0.01 | rebalance down |
| 2026-12-12T11:00 | MFI reversion · 1h | sell | ETH-USD | 5.88 | 0.11 | exit signal |
| 2026-12-12T11:00 | OBV trend · 1h | buy | ETH-USD | 14.34 | — | entry signal |
| 2026-12-12T11:00 | RSI momentum · 1h | buy | BTC-USD | 15.31 | — | entry signal |
| 2026-12-12T11:00 | MACD zero-line · 1h | buy | XRP-USD | 6.18 | — | entry signal |
| 2026-12-12T11:00 | MACD zero-line · 1h | sell | SOL-USD | 3.07 | -0.01 | rebalance down |
| 2026-12-12T11:00 | MACD zero-line · 1h | sell | BTC-USD | 3.10 | -0.00 | rebalance down |
| 2026-12-12T11:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 15.00 | — | entry signal |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.41 | — | entry |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | sell | SOL-USD | 9.63 | 0.02 | exit signal |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | sell | BTC-USD | 4.78 | 0.01 | exit signal |
| 2026-12-12T09:00 | MACD zero-line · 1h | buy | SOL-USD | 15.34 | — | entry signal |
| 2026-12-12T07:00 | ADX DI cross · 1h | buy | ETH-USD | 10.32 | — | entry signal |
| 2026-12-12T07:00 | ADX DI cross · 1h | sell | SOL-USD | 4.70 | -0.00 | rebalance down |
| 2026-12-12T07:00 | ADX DI cross · 1h | sell | BTC-USD | 5.62 | -0.02 | rebalance down |
| 2026-12-12T05:00 | MFI reversion · 1h | sell | BTC-USD | 5.90 | 0.13 | exit signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | buy | SOL-USD | 5.15 | — | entry signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 12.13 | — | entry signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.08 | 0.01 | rebalance down |
| 2026-12-12T05:00 | ADX DI cross · 1h | buy | XRP-USD | 3.42 | — | entry signal |
| 2026-12-12T05:00 | ADX DI cross · 1h | sell | DOGE-USD | 3.42 | 0.00 | rebalance down |
| 2026-12-12T05:00 | MACD zero-line · 1h | buy | ETH-USD | 15.35 | — | entry signal |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 5.77 | — | entry signal |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.38 | — | rebalance up |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 3.21 | 0.00 | rebalance down |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 5.94 | -0.02 | rebalance down |
| 2026-12-12T04:00 | MACD zero-line · 1h | buy | DOGE-USD | 15.35 | — | entry signal |
| 2026-12-12T04:00 | MACD zero-line · 1h | buy | BTC-USD | 15.35 | — | entry signal |
| 2026-12-12T03:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 4.59 | — | entry signal |
| 2026-12-12T03:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.78 | -0.01 | rebalance down |
| 2026-12-12T02:00 | Squeeze breakout · 1h | buy | BTC-USD | 20.29 | — | entry signal |
| 2026-12-12T02:00 | Bollinger breakout · 1h | buy | BTC-USD | 15.47 | — | entry signal |
| 2026-12-12T02:00 | ADX DI cross · 1h | buy | SOL-USD | 15.99 | — | entry signal |
| 2026-12-12T02:00 | ADX DI cross · 1h | buy | DOGE-USD | 16.95 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-14 14:55:05.000156+00:00 -> 2026-12-12 15:05:05.000156+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
