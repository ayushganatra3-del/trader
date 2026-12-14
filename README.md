# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T20:40:05.000158+00:00 · 97762 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.84 (-25.16%)

Closed trades 340, win rate 38.5%, fees £8.56, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 29.80 | -0.35 |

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

Today: 44721 decisions in 3690 calls, $0.5526 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T20:40 | 4 / 13 / 13 | cash |  |
| Breezy | 2026-12-14T20:40 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-14T20:40 | 3 / 22 / 5 | COIN 64% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.69 | 14.69 | 0 | — | 8.07 | 2.67 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.10 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 4.53 | 0.83 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 10.99 | 3.35 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.10 | 0.10 | 0 | — | -4.09 | -0.90 | -7.98 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.64 | -2.36 | 0 | — | -3.53 | -0.57 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.52 | -4.48 | 81 | 45.7 | 0.52 | 0.26 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.36 | -3.77 | -4.54 | 1 |
| 12 | Hold SPY | benchmark | 93.85 | -6.15 | 0 | — | -9.36 | -2.31 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.05 | -8.95 | 340 | 32.4 | -4.73 | -1.29 | -8.94 | 265 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.49 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.82 | -10.18 | 0 | — | -11.98 | -2.44 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.64 | -3.72 | -13.22 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.13 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.97 | -14.03 | 599 | 34.9 | -1.53 | -0.34 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.99 | -15.01 | 133 | 21.8 | -8.55 | -6.61 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.26 | -19.74 | 156 | 41.0 | -2.98 | -0.74 | -11.99 | 93 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.83 | -4.98 | -16.94 | 66 |
| 24 | Daily: Bullish score | daily | 78.80 | -21.20 | 27 | 22.2 | -17.99 | -4.67 | -18.59 | 18 |
| 25 | Opening range 15m | breakout | 75.32 | -24.68 | 786 | 32.4 | -12.78 | -3.27 | -17.63 | 645 |
| 26 | Agent | meta | 74.84 | -25.16 | 340 | 38.5 | -20.24 | -4.27 | -23.45 | 213 |
| 27 | VWAP reversion · 1h | reversion | 74.70 | -25.30 | 226 | 40.3 | -22.38 | -3.94 | -23.97 | 143 |
| 28 | Connors RSI(2) · 1h | reversion | 72.82 | -27.18 | 292 | 39.4 | -14.82 | -7.17 | -15.77 | 73 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.69 | -28.31 | 3 | 0.0 | -18.47 | -2.04 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.60 | -28.40 | 236 | 33.9 | -19.16 | -8.48 | -19.45 | 54 |
| 31 | Parabolic SAR · 1h | trend | 69.06 | -30.94 | 286 | 29.0 | -29.96 | -6.25 | -31.10 | 196 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.14 | -6.90 | -29.57 | 135 |
| 33 | Donchian 55/20 · 1h | breakout | 67.69 | -32.31 | 120 | 13.3 | -31.95 | -8.02 | -32.60 | 80 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.44 | -34.56 | 341 | 20.5 | -42.36 | -7.12 | -43.54 | 297 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -64.27 | -3.31 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.75 | -35.25 | 39 | 15.4 | -37.32 | -5.10 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.93 | -37.06 | 272 | 21.7 | -38.07 | -6.54 | -38.82 | 205 |
| 39 | Max aggression: 1-day momentum | meta | 62.18 | -37.82 | 42 | 26.2 | -61.17 | -3.92 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.14 | -38.86 | 265 | 24.5 | -36.33 | -9.04 | -37.12 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.84 | -7.73 | -33.05 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 60.16 | -39.84 | 541 | 36.8 | -36.64 | -3.74 | -38.55 | 433 |
| 43 | RSI momentum · 1h | momentum | 59.67 | -40.33 | 250 | 16.8 | -39.69 | -8.04 | -40.00 | 177 |
| 44 | Hold BTC | benchmark | 59.55 | -40.45 | 7 | 14.3 | -44.31 | -5.01 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.79 | -41.21 | 172 | 9.9 | -38.50 | -8.37 | -38.85 | 113 |
| 46 | Donchian 20/10 · 1h | breakout | 58.56 | -41.44 | 236 | 19.5 | -37.80 | -7.38 | -38.47 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 56.70 | -43.30 | 719 | 24.6 | -42.81 | -7.35 | -43.21 | 606 |
| 48 | Triple EMA stack · 1h | trend | 55.45 | -44.55 | 225 | 13.8 | -37.30 | -8.51 | -37.46 | 150 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 434 | 18.9 | -45.93 | -9.84 | -46.24 | 209 |
| 50 | ROC + volume · 1h | momentum | 53.69 | -46.31 | 572 | 26.7 | -40.49 | -7.19 | -41.47 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.91 | -47.09 | 380 | 13.4 | -40.48 | -7.87 | -41.17 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.24 | -48.76 | 687 | 33.0 | -39.05 | -5.69 | -41.11 | 190 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -62.10 | -10.33 | -62.11 | 673 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.65 | -9.77 | -57.77 | 592 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -39.64 | -99.13 | 5388 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.32 | -30.17 | -84.39 | 1392 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.40 | -41.68 | -93.41 | 2299 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.84 | -27.20 | -90.85 | 1842 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.96 | -30.71 | -89.98 | 2151 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.53 | -24.36 | -84.62 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -43.40 | -97.92 | 3314 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.13 | -42.96 | -96.14 | 3199 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -32.49 | -92.33 | 2103 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.37 | -29.33 | -79.41 | 1491 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.25 | -99.74 | 6250 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.40 | -8.30 | -53.59 | 497 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.87 | -32.50 | -92.88 | 2425 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.27 | -33.09 | -93.27 | 2935 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.48 | -99.79 | 5837 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.63 | -37.01 | -92.63 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.93 | -19.15 | -51.33 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.79 | -82.71 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.33 | -11.52 | -59.50 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -48.47 | -96.81 | 3033 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.63 | -4.46 | -42.70 | 246 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.90 | -7.53 | -48.97 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -54.91 | -99.18 | 5083 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.97 | -21.64 | -71.00 | 1201 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.43 | -38.00 | -94.44 | 2622 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.04 | -4.89 | -41.44 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.30 | -4.82 | -45.59 | 255 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -28.67 | -82.76 | 1541 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -60.87 | -99.74 | 6382 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.66 | -29.51 | -92.67 | 2511 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.90 | -21.34 | -85.92 | 2010 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.97 | -29.33 | -91.98 | 2135 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -47.82 | -98.35 | 4031 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -41.47 | -90.63 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.09 | -28.44 | -67.10 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.18 | -19.93 | -67.33 | 1074 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.29 | -16.64 | -86.30 | 1874 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -45.48 | -98.28 | 4423 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.40 | -99.92 | 7891 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.70 | -5.17 | -42.97 | 278 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T20:30 | Agent | buy | SOXL | 15.14 | — | rebalance up |
| 2026-12-14T20:30 | OBV trend · 1h | buy | SQQQ | 13.59 | — | entry signal |
| 2026-12-14T20:30 | EMA 20/50 cross · 1h | sell | PLTR | 14.50 | -0.13 | exit signal |
| 2026-12-14T20:28 | Agent (rotation) | sell | LRN | 4.22 | -0.11 | selected signal exited |
| 2026-12-14T20:28 | Copy: Insider buying | buy | MELI | 11.92 | — | entry |
| 2026-12-14T20:28 | Copy: Insider buying | sell | LRN | 13.14 | -0.35 | target is flat |
| 2026-12-14T20:10 | Agent | sell | SQQQ | 15.18 | 0.12 | selected signal exited |
| 2026-12-14T20:05 | Agent | sell | SOXL | 14.89 | 0.01 | rebalance down |
| 2026-12-14T19:50 | Agent | buy | SOXL | 15.15 | — | rebalance up |
| 2026-12-14T19:45 | MFI reversion · 1h | buy | BITX | 6.44 | — | entry |
| 2026-12-14T19:45 | MFI reversion · 1h | sell | TSLA | 6.50 | 0.05 | target is flat |
| 2026-12-14T19:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T19:30 | MFI reversion · 1h | sell | AMZN | 5.80 | 0.03 | exit signal |
| 2026-12-14T19:15 | MFI reversion · 1h | sell | BITX | 5.69 | -0.02 | target is flat |
| 2026-12-14T19:15 | OBV trend · 1h | sell | META | 13.60 | 0.00 | target is flat |
| 2026-12-14T19:00 | Agent | buy | SQQQ | 15.06 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-14T19:00 | MFI reversion · 1h | buy | DOGE-USD | 5.17 | — | entry signal |
| 2026-12-14T19:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.36 | — | entry signal |
| 2026-12-14T19:00 | VWAP reversion · 1h | buy | XRP-USD | 18.72 | — | entry signal |
| 2026-12-14T18:45 | Agent | sell | SOXL | 15.48 | 0.33 | rebalance down |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | COIN | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | AAPL | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Parabolic SAR · 1h | buy | SQQQ | 17.23 | — | entry signal |
| 2026-12-14T18:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.79 | -0.50 | target is flat |
| 2026-12-14T18:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.16 | -0.08 | stop-loss |
| 2026-12-14T18:00 | Supertrend · 1h | sell | SOL-USD | 15.75 | -0.30 | exit signal |
| 2026-12-14T17:45 | MFI reversion · 1h | buy | BITX | 5.72 | — | entry |
| 2026-12-14T17:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T17:35 | Agent (aggressive) | buy | SOXL | 40.29 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:35 | Agent | buy | SOXL | 29.89 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 110.29 | — | entry |
| 2026-12-14T17:30 | Connors RSI(2) · 1h | buy | META | 18.18 | — | entry signal |
| 2026-12-14T17:30 | OBV trend · 1h | sell | META | 14.09 | -0.30 | exit signal |
| 2026-12-14T17:30 | ROC + volume · 1h | sell | NVDA | 13.34 | -0.24 | exit signal |
| 2026-12-14T17:30 | Trend pullback · 1h | buy | SQQQ | 21.26 | — | entry signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | buy | TSLA | 4.59 | — | rebalance up |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | TQQQ | 9.16 | -0.42 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | QQQ | 9.45 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | GOOGL | 9.49 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | ETHU | 9.43 | -0.17 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 20:40:05.000158+00:00 -> 2026-12-14 20:50:05.000158+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
