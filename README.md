# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T15:43:05.000163+00:00 · 97468 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.68 (-25.32%)

Closed trades 336, win rate 38.4%, fees £8.46, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.89 | +0.03 |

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

Today: 18315 decisions in 2808 calls, $0.2436 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T15:43 | 1 / 14 / 15 | cash |  |
| Breezy | 2026-12-14T15:43 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-14T15:43 | 5 / 22 / 3 | MSTR 70% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.97 | 14.97 | 0 | — | 7.83 | 2.58 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 111.07 | 11.07 | 49 | 42.9 | 7.47 | 1.44 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 109.61 | 9.61 | 34 | 55.9 | 6.38 | 1.10 | -15.01 | 27 |
| 4 | Gap and go | momentum | 102.14 | 2.13 | 275 | 32.7 | 12.00 | 3.62 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.93 | 1.93 | 0 | — | -2.04 | -0.39 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.23 | -2.77 | 0 | — | -4.19 | -0.70 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.92 | -0.63 | -4.59 | 21 |
| 10 | Copy: Insider buying | copy | 95.94 | -4.06 | 80 | 46.2 | 1.39 | 0.40 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.59 | -3.61 | -4.88 | 1 |
| 12 | Hold SPY | benchmark | 94.95 | -5.05 | 0 | — | -8.86 | -2.14 | -11.39 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.11 | -7.89 | 214 | 32.2 | -8.37 | -7.50 | -9.03 | 47 |
| 14 | Agent (rotation) | meta | 91.35 | -8.65 | 337 | 32.3 | -4.61 | -1.23 | -8.94 | 247 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.09 | -8.91 | 0 | — | -11.23 | -2.23 | -14.83 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.28 | -9.72 | 54 | 24.1 | -12.12 | -1.63 | -24.71 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.26 | -3.55 | -14.15 | 1 |
| 19 | Opening range 30m | breakout | 86.67 | -13.33 | 595 | 35.1 | -0.72 | -0.10 | -10.11 | 492 |
| 20 | Trend pullback · 1h | trend | 85.30 | -14.71 | 132 | 22.0 | -8.20 | -6.53 | -9.39 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.10 | -5.61 | -16.10 | 62 |
| 23 | Agent (aggressive) | meta | 79.75 | -20.25 | 155 | 40.6 | -4.98 | -1.30 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.37 | -20.63 | 27 | 22.2 | -18.21 | -4.64 | -18.20 | 18 |
| 25 | Opening range 15m | breakout | 76.23 | -23.77 | 777 | 32.8 | -13.20 | -3.43 | -17.13 | 652 |
| 26 | VWAP reversion · 1h | reversion | 75.33 | -24.68 | 225 | 40.4 | -21.57 | -3.74 | -23.97 | 143 |
| 27 | Agent | meta | 74.68 | -25.32 | 336 | 38.4 | -20.66 | -4.33 | -23.45 | 213 |
| 28 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 292 | 39.4 | -16.53 | -6.70 | -17.37 | 78 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.49 | -27.51 | 3 | 0.0 | -19.39 | -2.12 | -28.19 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.69 | -28.31 | 235 | 33.6 | -19.02 | -8.33 | -19.40 | 54 |
| 31 | Parabolic SAR · 1h | trend | 70.32 | -29.68 | 284 | 28.9 | -28.70 | -6.05 | -29.54 | 195 |
| 32 | Max aggression: 5-day momentum | meta | 69.00 | -31.00 | 33 | 36.4 | -60.97 | -2.98 | -67.33 | 24 |
| 33 | Keltner breakout · 1h | breakout | 68.12 | -31.88 | 181 | 24.3 | -28.98 | -6.63 | -29.75 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.53 | -6.66 | -27.68 | 99 |
| 35 | Donchian 55/20 · 1h | breakout | 67.27 | -32.73 | 120 | 13.3 | -32.34 | -8.06 | -32.60 | 80 |
| 36 | ADX DI cross · 1h | trend | 66.96 | -33.04 | 339 | 20.6 | -40.14 | -6.70 | -42.27 | 304 |
| 37 | Daily: Momentum burst | daily | 64.26 | -35.74 | 39 | 15.4 | -37.67 | -5.12 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.83 | -37.17 | 270 | 21.5 | -37.47 | -6.43 | -38.10 | 208 |
| 39 | Max aggression: 1-day momentum | meta | 61.94 | -38.06 | 42 | 26.2 | -61.27 | -3.90 | -61.61 | 35 |
| 40 | Stochastic reversion · 1h | reversion | 61.45 | -38.55 | 536 | 37.1 | -34.99 | -3.47 | -38.41 | 428 |
| 41 | Bollinger breakout · 1h | breakout | 61.28 | -38.72 | 264 | 24.2 | -36.22 | -8.90 | -36.89 | 195 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.76 | -7.13 | -31.98 | 188 |
| 43 | RSI momentum · 1h | momentum | 60.11 | -39.89 | 250 | 16.8 | -39.11 | -8.00 | -39.46 | 178 |
| 44 | Hold BTC | benchmark | 60.00 | -40.00 | 7 | 14.3 | -43.80 | -4.96 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.55 | -40.45 | 171 | 9.4 | -33.94 | -8.08 | -34.27 | 111 |
| 46 | Donchian 20/10 · 1h | breakout | 58.95 | -41.05 | 236 | 19.5 | -38.04 | -7.38 | -38.35 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 57.76 | -42.24 | 713 | 24.8 | -42.81 | -7.23 | -43.49 | 613 |
| 48 | Triple EMA stack · 1h | trend | 55.86 | -44.14 | 225 | 13.8 | -37.14 | -8.27 | -37.24 | 149 |
| 49 | ROC + volume · 1h | momentum | 55.10 | -44.91 | 567 | 26.8 | -38.90 | -6.85 | -39.44 | 312 |
| 50 | OBV trend · 1h | momentum | 55.03 | -44.97 | 431 | 18.8 | -43.66 | -9.74 | -43.86 | 208 |
| 51 | EMA 9/21 cross · 1h | trend | 54.13 | -45.87 | 378 | 13.5 | -40.11 | -7.99 | -40.59 | 287 |
| 52 | MFI reversion · 1h | reversion | 52.53 | -47.48 | 678 | 33.0 | -38.39 | -5.48 | -42.08 | 191 |
| 53 | MACD cross · 1h | trend | 51.85 | -48.15 | 618 | 22.3 | -53.21 | -8.19 | -53.95 | 494 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.82 | -9.18 | -59.81 | 676 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.36 | -8.80 | -56.37 | 583 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.50 | -99.15 | 5435 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.15 | -29.67 | -84.15 | 1404 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.35 | -41.21 | -93.35 | 2304 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.88 | -26.45 | -90.89 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.01 | -30.18 | -90.01 | 2159 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.42 | -23.83 | -84.43 | 1731 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -42.38 | -97.93 | 3310 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.05 | -41.64 | -96.05 | 3200 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.42 | -31.57 | -92.48 | 2123 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.30 | -29.08 | -79.30 | 1496 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.14 | -99.73 | 6237 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.90 | -32.10 | -92.91 | 2433 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -32.04 | -93.28 | 2934 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.15 | -99.79 | 5857 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.65 | -36.52 | -92.65 | 2132 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.35 | -19.15 | -51.35 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.73 | -23.44 | -82.76 | 1769 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.95 | -11.13 | -59.75 | 1158 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.83 | -46.83 | -96.83 | 3037 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.58 | -3.78 | -44.41 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.29 | -6.97 | -48.88 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.59 | -99.17 | 5079 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.14 | -21.64 | -71.14 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.44 | -37.33 | -94.44 | 2627 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.11 | -4.36 | -40.28 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.47 | -4.14 | -44.59 | 256 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -28.54 | -82.77 | 1553 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.45 | -99.74 | 6365 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.84 | -92.64 | 2518 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.69 | -20.92 | -85.71 | 2042 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.84 | -28.79 | -91.86 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.84 | -98.32 | 4018 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -40.24 | -90.62 | 2197 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.24 | -28.06 | -67.24 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.86 | -19.56 | -66.86 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -16.16 | -85.89 | 1851 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.35 | -98.24 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.49 | -99.92 | 7918 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.85 | -5.15 | -45.62 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T15:40 | Agent (rotation) | sell | LABU | 7.54 | -0.08 | selected signal exited |
| 2026-12-14T15:40 | Gap and go | sell | LABU | 25.37 | -0.26 | exit signal |
| 2026-12-14T15:35 | Agent (rotation) | buy | LABU | 7.61 | — | entry |
| 2026-12-14T15:35 | Gap and go | buy | LABU | 25.63 | — | entry signal |
| 2026-12-14T15:30 | Agent (rotation) | sell | TSLA | 7.59 | -0.03 | selected signal exited |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | XRP-USD | 2.63 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | ETH-USD | 3.24 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | DOGE-USD | 3.24 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | AAPL | 3.24 | — | entry signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | TQQQ | 3.04 | 0.20 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | SOXL | 3.23 | 0.34 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | QQQ | 2.96 | 0.07 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | AMD | 3.06 | 0.17 | exit signal |
| 2026-12-14T15:30 | Volume breakout · 1h | buy | TSLA | 17.93 | — | entry signal |
| 2026-12-14T15:30 | Bollinger breakout · 1h | buy | TSLA | 15.33 | — | entry signal |
| 2026-12-14T15:30 | Donchian 20/10 · 1h | buy | TSLA | 14.74 | — | entry signal |
| 2026-12-14T15:30 | Donchian 20/10 · 1h | sell | SQQQ | 15.32 | 0.40 | exit signal |
| 2026-12-14T15:30 | OBV trend · 1h | buy | PLTR | 13.78 | — | entry signal |
| 2026-12-14T15:30 | OBV trend · 1h | sell | SQQQ | 13.67 | -0.17 | exit signal |
| 2026-12-14T15:30 | RSI momentum · 1h | sell | SQQQ | 15.53 | 0.20 | exit signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | TSLA | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | SOXL | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | QQQ | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | NVDA | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | AMZN | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | buy | AMD | 7.89 | — | entry signal |
| 2026-12-14T15:30 | ROC + volume · 1h | sell | META | 6.55 | 0.08 | rebalance down |
| 2026-12-14T15:30 | Trend pullback · 1h | buy | PLTR | 21.36 | — | entry signal |
| 2026-12-14T15:30 | Trend pullback · 1h | sell | SQQQ | 21.48 | -0.29 | exit signal |
| 2026-12-14T15:30 | Heikin-Ashi · 1h | buy | GOOGL | 14.46 | — | entry signal |
| 2026-12-14T15:30 | ADX DI cross · 1h | buy | TSLA | 15.71 | — | entry signal |
| 2026-12-14T15:30 | ADX DI cross · 1h | buy | LABU | 16.77 | — | entry signal |
| 2026-12-14T15:30 | ADX DI cross · 1h | buy | AMD | 16.77 | — | entry signal |
| 2026-12-14T15:30 | Parabolic SAR · 1h | buy | AMD | 17.59 | — | entry signal |
| 2026-12-14T15:30 | Supertrend · 1h | buy | TSLA | 15.70 | — | entry signal |
| 2026-12-14T15:30 | MACD cross · 1h | buy | LABU | 4.33 | — | entry signal |
| 2026-12-14T15:30 | MACD cross · 1h | buy | GOOGL | 4.33 | — | entry signal |
| 2026-12-14T15:30 | EMA 9/21 cross · 1h | buy | SOXL | 13.55 | — | entry signal |
| 2026-12-14T15:30 | Gap and go | sell | TSLA | 25.57 | -0.09 | exit signal |
| 2026-12-14T15:25 | Agent (rotation) | buy | TSLA | 7.62 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 15:43:05.000163+00:00 -> 2026-12-14 15:53:05.000163+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
