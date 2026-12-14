# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T12:48:05.000113+00:00 · 97296 ticks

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
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 11460 decisions in 2292 calls, $0.1602 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T12:48 | 1 / 4 / 0 | DOGE-USD 14% |  |
| Breezy | 2026-12-14T12:48 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T12:48 | 4 / 1 / 0 | DOGE-USD 52% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.36 | 14.36 | 0 | — | 8.45 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.95 | 1.95 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.16 | -2.84 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.34 | -5.66 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.60 | -7.40 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.47 | -7.88 | -8.88 | 51 |
| 14 | Agent (rotation) | meta | 90.44 | -9.56 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.20 | -9.80 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.17 | -13.82 | 131 | 22.1 | -7.26 | -6.00 | -8.89 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.15 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.37 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.23 | -24.77 | 225 | 40.4 | -22.45 | -3.88 | -24.36 | 157 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.46 | -4.30 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.75 | -27.25 | 291 | 39.5 | -16.97 | -6.81 | -17.82 | 80 |
| 29 | Volume breakout · 1h | breakout | 71.87 | -28.13 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.17 | -28.83 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 31 | Parabolic SAR · 1h | trend | 70.52 | -29.48 | 284 | 28.9 | -28.40 | -5.94 | -29.10 | 196 |
| 32 | Max aggression: 5-day momentum | meta | 69.55 | -30.45 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.24 | -31.76 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.90 | -32.10 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.23 | -32.77 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.86 | -35.14 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 63.55 | -36.45 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 39 | Supertrend · 1h | trend | 63.27 | -36.73 | 270 | 21.5 | -38.52 | -6.42 | -39.10 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 61.44 | -38.56 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.78 | -39.22 | 249 | 16.5 | -40.60 | -8.17 | -40.90 | 188 |
| 42 | Stochastic reversion · 1h | reversion | 60.41 | -39.59 | 531 | 36.7 | -38.62 | -3.98 | -40.01 | 444 |
| 43 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.22 | -7.38 | -32.44 | 190 |
| 44 | Hold BTC | benchmark | 59.68 | -40.32 | 7 | 14.3 | -43.99 | -4.98 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 59.64 | -40.36 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.55 | -40.45 | 170 | 9.4 | -37.58 | -9.30 | -37.89 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 57.18 | -42.82 | 712 | 24.7 | -42.92 | -7.23 | -43.66 | 614 |
| 48 | Triple EMA stack · 1h | trend | 55.97 | -44.03 | 225 | 13.8 | -40.16 | -9.18 | -40.25 | 153 |
| 49 | OBV trend · 1h | momentum | 55.39 | -44.61 | 430 | 18.8 | -43.90 | -10.07 | -44.12 | 217 |
| 50 | ROC + volume · 1h | momentum | 55.38 | -44.62 | 567 | 26.8 | -40.75 | -7.20 | -41.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 54.71 | -45.29 | 378 | 13.5 | -39.65 | -7.92 | -40.02 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.88 | -48.12 | 675 | 32.7 | -41.43 | -5.93 | -43.26 | 191 |
| 53 | MACD cross · 1h | trend | 51.30 | -48.70 | 618 | 22.3 | -53.76 | -8.26 | -53.76 | 510 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.99 | -9.71 | -61.26 | 685 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.73 | -9.14 | -56.95 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.39 | -99.16 | 5487 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.31 | -29.89 | -84.35 | 1405 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.46 | -41.78 | -93.46 | 2319 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.82 | -26.33 | -90.88 | 1861 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.96 | -30.33 | -89.96 | 2172 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.39 | -23.81 | -84.40 | 1736 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -42.40 | -97.93 | 3356 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.16 | -42.44 | -96.16 | 3231 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.30 | -31.41 | -92.37 | 2155 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.45 | -29.78 | -79.45 | 1507 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.63 | -99.73 | 6302 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.96 | -32.16 | -92.96 | 2441 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.31 | -32.15 | -93.31 | 2946 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.02 | -99.79 | 5947 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.66 | -36.73 | -92.68 | 2149 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.93 | -18.66 | -51.48 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.88 | -23.66 | -82.88 | 1776 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.36 | -11.30 | -59.42 | 1156 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.88 | -47.89 | -96.90 | 3069 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.66 | -4.24 | -44.66 | 225 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.27 | -7.31 | -50.05 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.71 | -99.18 | 5132 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.73 | -21.52 | -70.75 | 1208 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.47 | -37.38 | -94.47 | 2648 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.60 | -4.31 | -44.59 | 259 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.64 | -4.63 | -42.24 | 435 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.87 | -28.99 | -82.88 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.88 | -99.74 | 6456 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -29.06 | -92.70 | 2542 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.45 | -20.55 | -85.56 | 2043 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -29.04 | -92.01 | 2144 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.33 | -98.35 | 4074 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.81 | -41.08 | -90.81 | 2225 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.83 | -27.59 | -66.85 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.97 | -19.63 | -66.97 | 1075 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.81 | -16.17 | -85.93 | 1861 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -43.55 | -98.25 | 4448 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.01 | -99.92 | 7997 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.24 | -5.22 | -44.13 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T12:00 | Parabolic SAR · 1h | sell | SOL-USD | 17.58 | -0.20 | exit signal |
| 2026-12-14T11:00 | VWAP reversion · 1h | buy | XRP-USD | 18.84 | — | entry signal |
| 2026-12-14T11:00 | VWAP reversion · 1h | buy | BTC-USD | 18.84 | — | entry signal |
| 2026-12-14T11:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 14.79 | -0.27 | exit signal |
| 2026-12-14T10:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.23 | — | entry signal |
| 2026-12-14T10:00 | Parabolic SAR · 1h | sell | ETH-USD | 17.56 | -0.29 | exit signal |
| 2026-12-14T10:00 | Supertrend · 1h | sell | XRP-USD | 15.69 | -0.21 | exit signal |
| 2026-12-14T10:00 | MACD cross · 1h | sell | ETH-USD | 3.88 | -0.07 | exit signal |
| 2026-12-14T10:00 | Triple EMA stack · 1h | sell | ETH-USD | 13.81 | -0.27 | exit signal |
| 2026-12-14T10:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 13.62 | -0.20 | exit signal |
| 2026-12-14T10:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 13.50 | -0.28 | exit signal |
| 2026-12-14T09:30 | Parabolic SAR · 1h | buy | ETH-USD | 3.54 | — | rebalance up |
| 2026-12-14T09:00 | OBV trend · 1h | sell | XRP-USD | 13.76 | -0.19 | exit signal |
| 2026-12-14T09:00 | OBV trend · 1h | sell | ETH-USD | 13.77 | -0.16 | exit signal |
| 2026-12-14T09:00 | Heikin-Ashi · 1h | sell | SOL-USD | 13.71 | -0.19 | exit signal |
| 2026-12-14T09:00 | Parabolic SAR · 1h | buy | SOL-USD | 14.22 | — | rebalance up |
| 2026-12-14T09:00 | Parabolic SAR · 1h | sell | XRP-USD | 17.18 | -0.31 | exit signal |
| 2026-12-14T09:00 | Parabolic SAR · 1h | sell | DOGE-USD | 17.00 | -0.25 | exit signal |
| 2026-12-14T09:00 | MACD zero-line · 1h | sell | SOL-USD | 14.95 | -0.20 | exit signal |
| 2026-12-14T09:00 | MACD cross · 1h | sell | SOL-USD | 4.61 | -0.06 | exit signal |
| 2026-12-14T08:25 | OBV trend · 1h | buy | ETH-USD | 2.78 | — | rebalance up |
| 2026-12-14T08:00 | OBV trend · 1h | sell | DOGE-USD | 11.07 | -0.09 | exit signal |
| 2026-12-14T08:00 | MACD cross · 1h | sell | DOGE-USD | 4.23 | -0.05 | exit signal |
| 2026-12-14T08:00 | Triple EMA stack · 1h | sell | DOGE-USD | 13.92 | -0.16 | exit signal |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 6.71 | — | rebalance up |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 13.78 | — | entry |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 11.00 | -0.07 | exit signal |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 10.93 | -0.13 | exit signal |
| 2026-12-14T07:00 | OBV trend · 1h | buy | ETH-USD | 11.15 | — | entry signal |
| 2026-12-14T07:00 | OBV trend · 1h | sell | DOGE-USD | 2.91 | -0.01 | rebalance down |
| 2026-12-14T07:00 | MACD cross · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-14T07:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-14T06:30 | Parabolic SAR · 1h | buy | SOL-USD | 3.56 | — | entry |
| 2026-12-14T06:30 | Parabolic SAR · 1h | sell | ETH-USD | 3.56 | -0.02 | rebalance down |
| 2026-12-14T06:00 | OBV trend · 1h | buy | XRP-USD | 13.95 | — | entry signal |
| 2026-12-14T06:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.90 | — | entry signal |
| 2026-12-14T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.15 | — | entry signal |
| 2026-12-14T06:00 | MACD cross · 1h | buy | DOGE-USD | 4.28 | — | entry signal |
| 2026-12-14T06:00 | Triple EMA stack · 1h | buy | DOGE-USD | 14.09 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 7.10 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 12:48:05.000113+00:00 -> 2026-12-14 12:58:05.000113+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
