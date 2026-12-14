# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T13:46:05.000124+00:00 · 97352 ticks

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
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 12300 decisions in 2460 calls, $0.1720 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T13:46 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-14T13:46 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T13:46 | 2 / 3 / 0 | SOL-USD 56% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.32 | 14.32 | 0 | — | 8.46 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.92 | 1.92 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.13 | -2.87 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.32 | -5.68 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.57 | -7.43 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.47 | -7.88 | -8.88 | 51 |
| 14 | Agent (rotation) | meta | 90.43 | -9.57 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.17 | -9.83 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.17 | -13.83 | 131 | 22.1 | -7.26 | -6.00 | -8.89 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.15 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.37 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.30 | -24.70 | 225 | 40.4 | -22.36 | -3.86 | -24.36 | 157 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.46 | -4.30 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.77 | -27.23 | 291 | 39.5 | -16.94 | -6.79 | -17.82 | 80 |
| 29 | Volume breakout · 1h | breakout | 71.86 | -28.14 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.15 | -28.85 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 31 | Parabolic SAR · 1h | trend | 70.51 | -29.49 | 284 | 28.9 | -28.40 | -5.94 | -29.10 | 196 |
| 32 | Max aggression: 5-day momentum | meta | 69.53 | -30.47 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.24 | -31.76 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.89 | -32.11 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.23 | -32.77 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.86 | -35.14 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 63.53 | -36.47 | 41 | 26.8 | -60.23 | -3.77 | -61.32 | 34 |
| 39 | Supertrend · 1h | trend | 63.36 | -36.64 | 270 | 21.5 | -38.42 | -6.39 | -39.10 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 61.43 | -38.57 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.77 | -39.23 | 249 | 16.5 | -41.09 | -8.29 | -41.44 | 189 |
| 42 | Stochastic reversion · 1h | reversion | 60.39 | -39.61 | 531 | 36.7 | -38.61 | -3.98 | -40.01 | 445 |
| 43 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.22 | -7.38 | -32.44 | 190 |
| 44 | Hold BTC | benchmark | 59.82 | -40.19 | 7 | 14.3 | -44.10 | -5.00 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 59.63 | -40.37 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 46 | EMA 20/50 cross · 1h | trend | 59.50 | -40.50 | 171 | 9.4 | -37.62 | -9.32 | -37.89 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 57.17 | -42.83 | 712 | 24.7 | -42.92 | -7.23 | -43.66 | 614 |
| 48 | Triple EMA stack · 1h | trend | 55.96 | -44.04 | 225 | 13.8 | -40.16 | -9.18 | -40.25 | 153 |
| 49 | OBV trend · 1h | momentum | 55.38 | -44.62 | 430 | 18.8 | -43.90 | -10.07 | -44.12 | 217 |
| 50 | ROC + volume · 1h | momentum | 55.37 | -44.63 | 567 | 26.8 | -40.75 | -7.20 | -41.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 54.70 | -45.30 | 378 | 13.5 | -39.65 | -7.92 | -40.02 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.87 | -48.13 | 675 | 32.7 | -40.91 | -5.84 | -42.76 | 190 |
| 53 | MACD cross · 1h | trend | 51.29 | -48.71 | 618 | 22.3 | -53.76 | -8.26 | -53.76 | 510 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.62 | -9.60 | -60.84 | 682 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.80 | -9.16 | -57.03 | 595 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.21 | -99.15 | 5482 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.36 | -29.98 | -84.40 | 1407 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.44 | -41.69 | -93.44 | 2318 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.83 | -26.34 | -90.89 | 1863 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.98 | -30.35 | -89.98 | 2175 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.39 | -23.81 | -84.40 | 1736 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -42.41 | -97.93 | 3359 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -42.36 | -96.15 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -31.18 | -92.31 | 2151 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.45 | -29.78 | -79.45 | 1507 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.69 | -99.74 | 6304 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.98 | -32.20 | -92.98 | 2444 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.29 | -32.04 | -93.29 | 2944 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.89 | -99.79 | 5945 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.66 | -36.73 | -92.69 | 2153 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.03 | -18.74 | -51.61 | 654 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.79 | -23.58 | -82.80 | 1774 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.36 | -11.30 | -59.42 | 1156 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.89 | -47.94 | -96.90 | 3071 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.82 | -3.58 | -42.35 | 236 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.34 | -7.32 | -50.12 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.73 | -99.18 | 5131 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.75 | -21.53 | -70.77 | 1209 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.46 | -37.29 | -94.46 | 2650 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.01 | -4.37 | -44.59 | 256 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.62 | -4.63 | -42.24 | 436 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.85 | -28.97 | -82.86 | 1557 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.89 | -99.74 | 6455 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -29.04 | -92.70 | 2542 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.46 | -20.57 | -85.56 | 2044 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -29.03 | -92.00 | 2144 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.36 | -98.35 | 4074 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.80 | -41.03 | -90.80 | 2225 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.83 | -27.59 | -66.85 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.99 | -19.64 | -67.00 | 1076 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -16.17 | -85.98 | 1864 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -43.56 | -98.25 | 4448 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.36 | -99.92 | 7998 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.28 | -4.89 | -42.45 | 279 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T13:00 | EMA 20/50 cross · 1h | sell | ETH-USD | 14.15 | -0.16 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 13:46:05.000124+00:00 -> 2026-12-14 13:56:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
