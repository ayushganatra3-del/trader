# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T15:05:05.000168+00:00 · 98854 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.42 (-25.58%)

Closed trades 341, win rate 38.4%, fees £8.58, max drawdown -26.28%.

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

Today: 16029 decisions in 2688 calls, $0.2170 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T15:05 | 0 / 16 / 14 | cash |  |
| Breezy | 2026-12-15T15:05 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-15T15:05 | 3 / 25 / 2 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.38 | 14.38 | 0 | — | 6.97 | 2.06 | -6.21 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 5.58 | 0.98 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.77 | 3.29 | -4.07 | 204 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.04 | 0.04 | 0 | — | -4.23 | -0.79 | -8.25 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -2.60 | -0.39 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.76 | -3.24 | 81 | 45.7 | -0.22 | 0.15 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.28 | -3.72 | 33 | 24.2 | -0.20 | -0.11 | -4.14 | 21 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.07 | -3.12 | -4.03 | 1 |
| 12 | Hold SPY | benchmark | 93.68 | -6.32 | 0 | — | -9.55 | -2.31 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.32 | -8.68 | 341 | 32.3 | -3.71 | -0.99 | -8.94 | 250 |
| 14 | Copy: Congress Democrats (NANC) | copy | 90.05 | -9.95 | 0 | — | -11.62 | -2.38 | -14.29 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.40 | -11.60 | 55 | 23.6 | -13.68 | -1.87 | -27.00 | 43 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -11.81 | -3.07 | -11.78 | 1 |
| 19 | Opening range 30m | breakout | 86.04 | -13.96 | 600 | 35.0 | -2.24 | -0.55 | -10.11 | 493 |
| 20 | Trend pullback · 1h | trend | 85.19 | -14.81 | 133 | 21.8 | -8.37 | -6.78 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.37 | -14.98 | 59 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.32 | -20.68 | 27 | 22.2 | -16.63 | -4.06 | -17.23 | 19 |
| 25 | Opening range 15m | breakout | 75.06 | -24.94 | 788 | 32.5 | -13.61 | -3.53 | -17.63 | 646 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -19.16 | -4.02 | -23.45 | 207 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.04 | -26.96 | 292 | 39.4 | -12.72 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.16 | -8.48 | -19.40 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.17 | -27.83 | 3 | 0.0 | -17.77 | -1.86 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.23 | -30.77 | 286 | 29.0 | -29.60 | -6.21 | -31.10 | 196 |
| 32 | Donchian 55/20 · 1h | breakout | 68.06 | -31.94 | 120 | 13.3 | -31.65 | -7.92 | -32.60 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.11 | -6.71 | -29.86 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.93 | -34.07 | 342 | 20.5 | -41.58 | -6.99 | -43.36 | 297 |
| 36 | Max aggression: 5-day momentum | meta | 65.39 | -34.60 | 34 | 35.3 | -64.34 | -3.22 | -69.97 | 24 |
| 37 | Daily: Momentum burst | daily | 65.12 | -34.88 | 40 | 15.0 | -37.03 | -5.04 | -37.87 | 32 |
| 38 | Max aggression: 1-day momentum | meta | 64.58 | -35.42 | 43 | 27.9 | -58.74 | -3.60 | -61.17 | 35 |
| 39 | Supertrend · 1h | trend | 62.98 | -37.02 | 272 | 21.7 | -37.85 | -6.49 | -38.83 | 207 |
| 40 | Bollinger breakout · 1h | breakout | 61.62 | -38.38 | 265 | 24.5 | -35.91 | -8.82 | -37.16 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.35 | -7.51 | -32.35 | 181 |
| 42 | RSI momentum · 1h | momentum | 59.85 | -40.15 | 250 | 16.8 | -38.45 | -7.69 | -38.97 | 174 |
| 43 | Stochastic reversion · 1h | reversion | 59.21 | -40.79 | 558 | 36.2 | -35.35 | -3.56 | -39.14 | 437 |
| 44 | Donchian 20/10 · 1h | breakout | 59.21 | -40.79 | 236 | 19.5 | -37.19 | -7.16 | -38.47 | 179 |
| 45 | EMA 20/50 cross · 1h | trend | 58.97 | -41.03 | 172 | 9.9 | -41.79 | -8.10 | -42.04 | 112 |
| 46 | Hold BTC | benchmark | 57.53 | -42.47 | 7 | 14.3 | -45.20 | -5.15 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.73 | -43.27 | 724 | 24.6 | -43.26 | -7.49 | -43.55 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.62 | -44.38 | 225 | 13.8 | -36.05 | -8.18 | -36.29 | 145 |
| 49 | OBV trend · 1h | momentum | 54.50 | -45.50 | 436 | 18.8 | -46.77 | -9.65 | -47.11 | 207 |
| 50 | ROC + volume · 1h | momentum | 54.27 | -45.73 | 573 | 26.9 | -40.68 | -7.10 | -41.91 | 309 |
| 51 | EMA 9/21 cross · 1h | trend | 53.62 | -46.38 | 380 | 13.4 | -39.70 | -7.66 | -41.16 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.15 | -48.85 | 693 | 32.8 | -37.42 | -5.40 | -41.02 | 186 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.29 | -10.02 | -61.67 | 661 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.49 | -8.95 | -55.46 | 589 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -39.44 | -99.13 | 5409 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.76 | -29.18 | -83.80 | 1389 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.98 | -39.25 | -93.01 | 2285 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.36 | -26.38 | -90.49 | 1829 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.45 | -30.00 | -89.48 | 2139 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.79 | -24.81 | -84.85 | 1741 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.02 | -97.83 | 3297 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -40.56 | -95.92 | 3185 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.98 | -31.20 | -92.05 | 2092 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.24 | -28.63 | -79.30 | 1491 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.10 | -99.74 | 6247 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.22 | -8.24 | -53.32 | 493 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.63 | -31.94 | -92.65 | 2414 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.85 | -93.38 | 2946 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.06 | -99.79 | 5837 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -36.19 | -92.31 | 2123 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.59 | -18.56 | -51.33 | 641 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.50 | -23.56 | -82.51 | 1771 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.87 | -11.43 | -58.87 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -47.34 | -96.80 | 3042 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.35 | -4.57 | -44.89 | 228 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.43 | -7.02 | -46.99 | 490 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.49 | -99.22 | 5071 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.67 | -21.33 | -70.68 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.35 | -37.42 | -94.36 | 2618 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.73 | -4.65 | -41.21 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.96 | -5.06 | -45.75 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.24 | -28.20 | -82.24 | 1534 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.66 | -99.76 | 6380 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.00 | -29.19 | -93.01 | 2524 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.49 | -21.18 | -86.59 | 2039 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.91 | -29.01 | -91.96 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.66 | -98.37 | 4032 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.38 | -40.92 | -90.42 | 2191 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.57 | -28.16 | -66.57 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.40 | -19.40 | -66.89 | 1069 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.71 | -16.65 | -86.87 | 1885 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.86 | -98.27 | 4400 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -86.60 | -99.91 | 7861 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.98 | -4.86 | -41.80 | 274 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T15:05 | MFI reversion · 1h | sell | DOGE-USD | 6.32 | -0.14 | stop-loss |
| 2026-12-15T15:05 | Opening range 15m | sell | ETHU | 18.41 | -0.42 | stop-loss |
| 2026-12-15T15:00 | Agent (rotation) | sell | TSLA | 7.57 | -0.05 | selected signal exited |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | buy | XRP-USD | 2.87 | — | rebalance up |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | SOL-USD | 11.37 | -0.04 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | BTC-USD | 11.21 | -0.11 | exit signal |
| 2026-12-15T15:00 | ADX DI cross · 1h | sell | XRP-USD | 16.11 | -0.23 | exit signal |
| 2026-12-15T15:00 | Gap and go | sell | TSLA | 25.31 | -0.18 | exit signal |
| 2026-12-15T14:55 | Opening range 15m | buy | ETHU | 18.83 | — | entry signal |
| 2026-12-15T14:50 | VWAP reversion · 1h | sell | META | 18.40 | 0.01 | target is flat |
| 2026-12-15T14:50 | Opening range 15m | buy | SQQQ | 18.84 | — | entry signal |
| 2026-12-15T14:45 | Agent (rotation) | buy | TSLA | 7.62 | — | entry |
| 2026-12-15T14:45 | Agent (rotation) | buy | BPRE | 3.81 | — | entry |
| 2026-12-15T14:45 | Copy: Insider buying | buy | BPRE | 1.21 | — | entry |
| 2026-12-15T14:45 | Volume breakout · 1h | sell | TSLA | 18.60 | 0.67 | target is flat |
| 2026-12-15T14:45 | OBV trend · 1h | buy | SQQQ | 13.57 | — | entry |
| 2026-12-15T14:45 | Gap and go | buy | TSLA | 25.49 | — | entry signal |
| 2026-12-15T14:40 | MFI reversion · 1h | buy | MSTR | 5.70 | — | entry |
| 2026-12-15T14:35 | Max aggression: 5-day momentum | buy | TSLA | 64.97 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 63.67 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | sell | TSLA | 63.67 | 1.59 | target is flat |
| 2026-12-15T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 87.15 | — | entry |
| 2026-12-15T14:35 | Daily: Bullish score | buy | SQQQ | 19.76 | — | entry |
| 2026-12-15T14:35 | Daily: Momentum burst | sell | META | 15.77 | -0.35 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | buy | DOGE-USD | 3.70 | — | rebalance up |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | TNA | 4.30 | -0.03 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | TECL | 4.51 | -0.24 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | MSTR | 3.83 | -0.18 | stop-loss |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | TSLA | 3.63 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | TECL | 3.79 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | PLTR | 3.27 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | MSFT | 6.61 | — | entry |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | LABU | 3.54 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | COIN | 3.12 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | BITX | 3.45 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | AMZN | 3.62 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | AAPL | 3.07 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | UPRO | 3.29 | -0.02 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 15:05:05.000168+00:00 -> 2026-12-15 15:15:05.000168+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
