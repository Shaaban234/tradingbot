# Live bot changelog (for the weekly report)

## Week of 2026-11-23
- 2026-11-24 01:47 PKT: went live on the user's Binance account. Budget $20, max 2 coins, rules = paper bot v6.2.
- 2026-11-24 01:55 PKT: full paper-bot parity: 29-strategy score for the 24h-extend rule and runner mode, Reddit danger veto, risk-based sizing (stop-out loses ~1.5% of balance, min $6).
- 2026-11-24 02:05 PKT: paper bot made quiet (comparison only until the 30 Nov review, then switched off).
- 2026-11-24 02:45 PKT: whale watcher fix (both bots): busy coins returned only the last 1000 trades (~2 min on BTC), so "last hour" was really a few minutes and noisy (BTC showed "dumping" on 2 min, not on 14 min). Now pages back up to 6000 trades; most coins get the full hour.
- 2026-11-24 03:09 PKT: FIRST LIVE TRADE: bought $6.00 of USUAL at $0.01109 (paper bot bought the same coin at $0.01105 the same hour). OCO stop $0.01045 / target $0.01237 live on Binance. Research: no red flags.
- 2026-11-24 03:25 PKT: Discord report now shows cash left, money in trades and the Binance USDT balance; trade events listed right after the header (user request).
- 2026-11-24 07:09 PKT: LIVE TRADE: bought $12.04 of JST at $0.14504 (stop -2.5% / target +5%; paper-rule size: 1.5% risk at a 2.5% stop = $12). Paper bot didn't buy it only because it already held 2 coins. Research: no red flags (Tron DeFi gov token, buyback & burn ongoing).
- 2026-11-24 11:46 PKT: budget raised $20.00 -> $20.15 at the user's request (use the whole USDT balance; fees come out of the coins received, so no cash cushion is needed).
- 2026-11-25 01:45 PKT: improvement tests (user asked how to improve). 151-day backtest, 119 coins, both halves. NO RULE CHANGED, every variant lost to the current rules (+24.4% full, +4.7%/+19.5% halves):
  - Longer holds (36h, 48h, extend on any profit, 72h cap): -8% to -36%. The paper trades still rising at 24h were the exception, not the rule.
  - Tighter stops (max 5% / 4.5% / 4%, 2.0xATR): -18% to -45%; the coins this bot buys need room.
  - Time-stops for trades going nowhere (exit after 8h/12h, or tighten to -2.5%/-3%): worse in the 1st half, better in the 2nd: inconsistent, rejected.
  - Robustness warning: nearby hold times swing a lot (22h -4%, 24h +24%, 26h -47%). With only 2 slots, one different exit changes every later trade, so backtest % are noisy; the real edge is smaller than +24% suggests. Keep the budget small until 50+ live trades.
- 2026-11-25 01:55 PKT: "how to make more money" tests (151d backtest, both halves). NO RULE CHANGED.
  - Backtester now has the exact live sizing rule (risk 1.5%, $6 floor, capped at cash / free slots). With it the live rules score +16.7% (dd 18.5%; halves -0.6% / +18.1%), not the +24% quoted before (that used an uncapped size the bots never ran).
  - Account size: at $20 the $6 minimum distorts sizing -> -11.7% (dd 36%); from $30 up results match the design (+16.7%). Biggest lever is balance, user's choice.
  - 3 or 4 coins at once: worse (-9% to -27%). Risk 2% per trade: worse in 1st half (-15%), rejected. Risk 1%: worse.
- 2026-11-25 01:55 PKT: momentum test (user asked why we can't catch the top gainers). Buying coins already pumping, 151 days, 119 coins, 6% stop / 12% target / 24h, after fees: up 25% in 24h -0.74%/trade (30% win); up 8-15% with 2-3x volume about 0.00%; best (up 5% in 1h, 3x volume) +0.23%/trade, only +0.06% in the 1st half. Not worth adding; rejected.
- 2026-11-25 02:30 PKT: 21 new entry-signal ideas tested vs the live rules (151d, live sizing, pass = better in full AND both halves, drawdown no more than 2 pts worse). NONE PASSED, no change:
  - Stricter/broader dip definitions (3 of 4; 2/3/4 of 8 incl. stochRSI, connorsRSI2, dip ladder, VWAP): -37% to +3.9% vs +16.7%.
  - Bounce confirmation (MACD / Heikin-Ashi / SAR turning up): too few trades, +4.5% at best.
  - Only strong coins (30d momentum, daily trend, 4h trend, vs-BTC strength): -12% to -0.4%; 4h-trend filter great in 2nd half (+25%) but -30% in 1st.
  - Falling-knife filters (skip dips >4% / >6%): worse; the deepest dips are the best trades.
  - No buys at all when BTC is down: +1.4% (1st half better, 2nd worse). Ranking or filtering by the 29-strategy score: worse.
  - Bigger bets (risk 2% / 3% / 5% per trade, live sizing): +12.8% / -16.8% / -16.8% with bigger drawdowns (29-34%) vs +16.7% / 18.5% now.
- 2026-11-25 02:45 PKT: 25 well-known aggressive spot strategies tested (user request; 151d, 114 coins, 2 slots, fees+slippage; paper/bt_wild.py). Buy-and-hold: BTC -0.3%, avg alt +5.0%. Live rules: +16.7%, dd 18.5%.
  - 21 of 25 lost money: breakouts (Donchian, Turtle, Bollinger, MACD) -86% to -95%; top-gainer chasing -70% to -89%; momentum rotations -43% to -97%; all-in one coin -51% / -99%; RSI2 / Bollinger / RSI14 reversion -44% to -64%.
  - Apparent winners were luck: EMA 9/21 cross +72% (dd 65%, 18% win), but neighbours 8/21 +157%, 9/26 -92%, 12/26 -90%, 7/21 -71%. Grid -3%/+3% +58% (dd 45%) but -2/+2 +0.5%, -5/+5 -40%, and only +1.2% in the 2nd half. DCA martingale +13% (dd 57%, -38.5% in 2nd half).
  - None adopted. The live rules give the best return per unit of risk of everything tested.
- 2026-11-25 03:00 PKT: 22 "whale / fund" spot strategies tested (paper/bt_whale.py, bt_whale2.py). 18 lost money or failed one half: accumulation/OBV, Wyckoff spring, stop-hunt wicks, absorption, VWAP reversion, squeeze breakouts, range trading, stat-arb reversal, whale-volume breakouts, Asia-open and weekend seasonality, CTA vol-targeting, risk parity, dual momentum, BTC trend switch, BTC/ETH 50-50, large-cap momentum, equal-weight top 10.
  - ONE CANDIDATE: BTC lead-lag (when BTC jumps >=1.5-2% in an hour, buy an alt that hasn't moved yet, trailing stop, max 6-24h). Positive in both halves at 1.5% and 2.0% thresholds for every exit setting tried (+6.9% to +17.3%, drawdown 3.5-11%), but only 20-42 trades in 5 months. Next: test it combined with the live rules (shared 2 slots) before any paper trial. Not live.
- 2026-11-25 03:10 PKT: BTC lead-lag combined with the live rules (backtest.py now supports it; paper/bt_combo.py). Sharing the 2 slots: +15.2% to +16.8% vs +16.7%; only 2-4 extra trades in 5 months because the slots are usually full, and every version was slightly worse in the 1st half. Reserving a 3rd slot for it: -4.7% to -10.2% (splitting money 3 ways hurts the dip buys). Lead-lag alone: +10.1%, dd 6.9%, 22 trades. Verdict: no gain from combining; not added. Could run as its own small bot if the balance grows.
- 2026-11-25 03:20 PKT: new-listing sniping study (user asked; paper/snipe_study.py). All 135 Binance USDT pairs listed in the last 12 months, 15-min candles, 0.2% costs. Buying after the 1st 15 minutes loses on average for every hold: 1h -0.7%, 4h -1.1%, 24h -1.6%, 7d -4.1% (win 33-40%); with a 10% trailing stop -1.1%. Only a perfect buy at the listing's very first trade averages +26% at 1h, but the median is +0.4% (a few huge pops carry the average) and that fill needs millisecond, co-located speed the bot can't have (it runs every 15 min). Not added.
- 2026-11-25 03:45 PKT: PAPER listing-sniper started (user request; paper/snipe.py, no real money). Every 15-min check it looks for brand-new Binance USDT pairs, paper-buys $10 at the ask when it first sees one, and records what selling after 1h / 4h / 24h / 7d and a 10% trailing stop would make. Discord gets a line on each paper buy and result. Expect ~2-3 new listings a week; summary in each weekly report.
- 2026-11-25 03:09 PKT: LIVE TRADE CLOSED: sold USUAL at $0.011598 after the 24h max hold (29-score 0.11 < 0.20, no extension): +$0.27 (+4.48%). Paper bot sold the same coin the same hour: +4.45%.
- 2026-11-25 03:09 PKT: LIVE TRADE: bought $7.61 of MEGA at $0.0421 (RSI, Keltner, z-score oversold; stop -4.0% / target +8.1%, OCO live). Paper bot bought MEGA the same hour. Research: no red flags; MegaETH L2 token, ~$51M cap, KPI-based unlocks = dilution risk.
- 2026-11-25 07:09 PKT: LIVE TRADE CLOSED: sold JST at $0.14725 (max hold 24h; score 0.02 < 0.20 so no extension): +$0.17 (+1.42%). Live closed so far: 2 trades, both wins, +$0.44. Paper bot still holds JST until its own 24h mark (it entered on a later hourly check).
- 2026-11-25 10:09 PKT: LIVE TRADE: bought $8.41 of SENT (Sentient) at $0.01911 (stop -3.6% / target +7.3%, OCO live). Paper bot bought the same coin at $0.01912 one run earlier (parity). Research: no red flags in 7 days; supply-overhang risk noted.
- 2026-11-25 12:39 PKT: LIVE TRADE CLOSED: MEGA stop-loss at $0.04036: -$0.33 (-4.32%). Paper bot stopped out of the same coin 1 hour earlier (-4.3%; its stop sat slightly higher). Live closed so far: 3 trades, 2 wins, net +$0.11.
- 2026-11-25 16:09 PKT: LIVE TRADE: bought $6.00 of SHELL (MyShell) at $0.0243 (stop -5.7% / target +11.4%, OCO live). Paper bot did not take it only because it was already full (SENT + NIGHT). Research: no red flags in 7 days; small cap, continuous vesting (~3.5M SHELL/week).
- 2026-11-25 19:39 PKT: LIVE TRADE CLOSED: SENT take-profit at $0.0205: +$0.59 (+7.06%) (stop had been moved to breakeven at 18:39). Paper bot hit the same target (+7.1%). Live closed so far: 4 trades, 3 wins, net +$0.70.
- 2026-11-25 19:39 PKT: LIVE TRADE: bought $6.00 of DODO at $0.04151 (stop -6.0% / target +12.0%, OCO live). Paper bot bought SHELL that hour instead (live already held SHELL, so it took the next signal). Research: no red flags in 7 days; old DEX token, fully circulating supply.
- 2026-11-26 18:09 PKT: LIVE TRADE CLOSED: sold SHELL at $0.02554 (max hold; it had been extended past 24h while score stayed >=0.20, then score fell to 0.199 at 26h so the bot sold): +$0.29 (+4.87%). Paper bot sold its own SHELL earlier at take-profit (+10.7%; it entered lower at $0.02309). Live closed so far: 5 trades, 4 wins, net +$0.99.
- 2026-11-26 18:09 PKT: LIVE TRADE: bought $12.55 of JST at $0.14524 (stop -2.5% / target +5.0%, OCO live). Paper bot bought JST at $0.14589 1.5h earlier (parity; live was full until SHELL sold). Research reused from paper (11:43Z): no red flags; large-cap Tron DeFi token, buyback & burn; whales net selling.
- 2026-11-26 19:09 PKT: SAFETY GUARD: loss limit triggered (equity $20.81, 3.4% below 24h high $21.54, mostly unrealized DODO/JST dips + SHELL giving back gains). New buys paused 6h until 01:09 PKT Nov 27; open positions still managed with OCO protection. Working as designed, no override.
- 2026-11-26 19:39 PKT: LIVE TRADE CLOSED: sold DODO at $0.04028 (max hold 24h; score 0.17 < 0.20 and trade was down, so no extension): -$0.19 (-3.19%). Paper bot never held DODO. Live closed so far: 6 trades, 4 wins, net +$0.80.
- 2026-11-26 19:50 PKT: exit tests (user asked why a hard 24h sell, and why DODO wasn't protected at +7.6%; paper/bt_improve3.py, same 151d data, both halves). NO RULE CHANGED; all 13 variants lost to live rules (+24.4% full, +4.7% / +19.5% halves):
  - Soft 24h exit (at 24h keep winners/all trades with a 2-3% trailing stop, up to 36-48h): -8.9% to -35.4% full; every one negative in the 1st half.
  - Earlier profit protection (breakeven at 1.0R or 0.75R, trailing from 1.5R, tighter 0.5R gap): -27.7% to +2.6% full; best ones only +2-3% vs +24%.
  - Combinations: -4.5% to +0.0%.
  - Why: these coins swing a lot after a dip; early breakeven/trailing stops get shaken out of trades that later hit the +2R target, and holding past 24h mostly gives back gains. DODO (+7.9% peak, then -3.2%) is the cost of that trade-off.
- 2026-11-27 01:24 PKT: SAFETY GUARD re-triggered right after the first pause ended (equity $20.89, 3.0% below the 24h high $21.54 that is still inside the 24h window until ~09:24 PKT). New buys paused until 07:24 PKT; JST still managed. Working as designed, no override.
- 2026-11-27 05:55 PKT: pre-trade prediction tests (user asked: dry-run each setup and predict if it will pay, incl. 10,000-path Monte Carlo per coin; paper/bt_forecast.py, bt_fc_power.py, bt_montecarlo.py; no look-ahead, same 151d data, both halves). NO RULE CHANGED; none can predict the outcome:
  - 4,511 past setups replayed with the live rules: raw average -0.10%, win 46%. The live edge comes from the filters and the deepest-dip ranking, not from every setup.
  - History forecasts (this coin's own record of the setup over 14-60 days; similar setups across all coins): correlation with the real result -0.01 to +0.05 (zero). As a buy filter: -22.8% to +8.3% vs +24.4% for the live rules.
  - Monte Carlo (10,000 simulated 24h paths per setup from the coin's last 3 or 7 days of candles, live stop/target, fees): correlation +0.03 / -0.01; the setups it rated worst actually did as well as the ones it rated best. As a buy filter: -24.5% to +16.3%; "EV > 0" was better in the 1st half (+17.5%) but lost in the 2nd (-2.0%), so it fails.
  - Why: re-sampled paths reproduce a coin's volatility, not its next move; the chance of hitting the stop vs the target is set mostly by their distance, which the live rules already size from ATR.
- 2026-11-27 07:39 PKT: SAFETY GUARD 3rd pause: first run after pause #2 ended, equity $20.73 still 3.7% below the 24h high $21.54 (that high leaves the 24h window ~09:24 PKT). New buys paused until 13:39 PKT; JST (-1.6%) still managed with OCO protection. Working as designed, no override. Note for the weekly report: back-to-back pauses come from one old high staying inside the 24h window while JST drifts; no new losses were taken during them.
- 2026-11-27 14:09 PKT: LIVE TRADE: bought $8.23 of ENSO at $0.388 (stop $0.373 -3.8% / target $0.418 +7.6%, OCO live). First buy after pause #3 ended; PROM skipped 3 runs in a row for whale dumping. Paper bot bought the same setup at $0.388 12 min earlier (parity). Research: no red flags (no hack, delisting, lawsuit or team news). Enso: Polychain-backed cross-chain DeFi execution/API layer, ~$40M cap, ~90% below its Oct 2025 high, near all-time lows. Risk: ~68% of supply still locked; no cliff unlock, but daily linear vesting means steady sell pressure. Live cash now $0.18 (2 positions: JST + ENSO).
- 2026-11-27 18:24 PKT: LIVE JST held past 24h (rule: extend up to 48h when score >= 0.20 and trade is up > 0.3%): score 0.31, bid $0.14658 (+0.9%). Stop $0.1416 / target $0.15251 OCO still live; now sells at stop, target, or when the extension condition fails (latest 13:09Z Nov 28). Live equity $21.35 (best since Nov 26 15:00Z).
- 2026-11-27 18:39 PKT: JST SOLD at $0.14578 (max-hold rule): +$0.02 (+0.16%). The 18:24 extension was real (that run was 24h15m after entry; score 0.31, +0.9%), but the rule is re-checked every run: at 18:39 the score had fallen to 0.16 (< 0.20), so it sold. (Fixed 20:10 PKT: an earlier version of this line wrongly said the 18:24 run was still inside 24h; that was the 18:09 run, 88 ms short.) Live closed so far: 7 trades, 5 wins, net +$0.82.
- 2026-11-27 18:39 PKT: LIVE TRADE: bought $12.65 of WLFI at $0.0403 (4/4 oversold votes, -3.1% vs 1h; stop $0.0392 -2.5% / target $0.0424 +5.0%, OCO live). Paper bot did not take it (full with ENSO + PROM). Research: no hack or delisting news in the last 7 days. World Liberty Financial: DeFi / USD1-stablecoin governance token linked to the Trump and Witkoff families, ~$1.3-1.6B cap, far below its 2025 launch. Risks (older than 7 days, so not a block under the news rules): late-Oct reports of a Circle shareholder lawsuit and a dYdX proposal to close its WLFI market, team deposits of 156M WLFI to exchanges, large locked supply and contested unlock votes. Ongoing buybacks. Not overridden; OCO stop protects the position.
- 2026-11-27 19:30 PKT: Daily unlock refresh (missed on Nov 26): JTO Dec 7 corrected to 3.15% of supply (~$16.2M, final investor unlock) — was 2.08% / $2.5M; already inside the skip rule, so no behaviour change. No other new Dec 1-8 2026 unlocks found beyond the existing list (P, STO, KITE, ENA, GRAM, JTO, SOL). Sentiment is shown in reports only, no rule impact.
- 2026-11-27 19:39 PKT: LIVE TRADE CLOSED: WLFI hit its stop at $0.0392 (stop-loss, 1h after entry): -$0.37 (-2.92%). Live closed so far: 8 trades, 5 wins, net +$0.45. PKT Nov 27 so far: -$0.35 (JST +$0.02, WLFI -$0.37), under the $1 alert line. Equity $20.76, 2.8% under the 24h high ($21.35), close to the 3% loss-limit pause. Unlock refresh deploy (7dde1ed) confirmed: runs advancing, no errors.
- 2026-11-27 19:54 PKT: SAFETY GUARD 4th pause: equity $20.69, 3.1% below the 24h high $21.35 (set at 13:24Z today), after the WLFI stop-out. New buys paused 6h until 01:54 PKT Nov 28; ENSO (+1.3%) still managed with OCO protection. Working as designed, no override. Note: the 24h high leaves the window ~18:24 PKT Nov 28, so another back-to-back pause is possible if equity stays below $20.71.
- 2026-11-27 20:40 PKT: RULE CHANGE v6.1 -> v6.3: MAX_POS 2 -> 1 (one open trade at a time). User asked for tests ("go ahead"). Evidence (paper/bt_losslimit.py + log; same 151d data, live rules, live $6 minimum order, $20.15 start):
  - 2 positions (old): -26.0% full, -28.0% 1st half, -26.6% 2nd half, max drawdown 40.7%; by start date (0/20/40/60/80 days): -26.0, -1.1, +34.3, +34.2, -24.6%.
  - 1 position (new): +70.1% full, +28.3% / +46.0% halves, max drawdown 17.9%; by start date: +70.1, +49.1, +55.0, +56.2, +7.2% (positive in every case).
  - Why: at ~$20 the $6 minimum order means two slots force oversized, uneven positions (the 2nd buy takes what cash is left), so a single stop-out hits the account harder and trips the 3% loss limit. At $25+ the two settings behave like the $1000 backtest (+24%), so this is a small-account fix, not a re-tune. Revisit if the balance grows past ~$40.
  - Sim test (tests/sim.py) passes. Effect now: ENSO is the one open trade, so no new buys until it closes (and the loss-limit pause runs to 01:54 PKT anyway).
- 2026-11-27 20:40 PKT: tested, NOT changed:
  - Loss-limit variants (4%/5% below 24h high, 3h pause, pause on closed losses only, no limit): at $1000 the live 3%/6h rule won (+24.4% vs -10.5% to -33.4%); at $20 the results swung widely with no variant winning both halves. Keep the live rule.
  - Stricter whale filter (block when big sells >= 1.5x big buys): no historical trade-by-trade data to backtest it. On our 18 paper+live trades with whale numbers it would have blocked 4 (avg -0.74%, 2 wins) vs +2.86% for the rest. Only 4 trades, too few to act on; keep collecting and re-check at the weekly report.
- 2026-11-28 02:24 PKT: SAFETY GUARD 5th pause: equity $20.69, 3.1% below the 24h high $21.35 (set 13:24Z Nov 27), first runs after pause #4 ended while ENSO (+1.3%) drifted. New buys paused 6h until 08:24 PKT Nov 28; ENSO still managed with OCO protection. Working as designed, no override. No new losses taken; with MAX_POS=1 no buy was possible anyway until ENSO closes.
- 2026-11-28 08:24 PKT: SAFETY GUARD 6th pause: first run after pause #5 ended, equity $20.59, 3.6% below the 24h high $21.35 (set 13:24Z Nov 27, leaves the window ~18:24 PKT Nov 28). New buys paused 6h until 14:24 PKT Nov 28; ENSO (~0.0%) still managed with OCO protection. Working as designed, no override. No new losses taken; with MAX_POS=1 no buy was possible anyway until ENSO closes (24h max hold ~14:09 PKT).
- 2026-11-28 10:54 PKT: LIVE TRADE CLOSED: ENSO hit its stop (OCO filled at $0.372, stop-loss, ~20h45m after entry): -$0.36 (-4.32%). Broad alt sell-off overnight (Fear&Greed 13, BTC trend down, WLFI -29%); paper bot stopped out of the same ENSO setup at $0.3731 (-4.0%) the same hour = parity. Live closed so far: 9 trades, 5 wins / 4 losses, net +$0.09. PKT Nov 28 so far: -$0.36, under the $1 alert line. Equity $20.25 (all cash, no open trades); loss-limit pause #6 keeps new buys off until 14:24 PKT.

2026-11-28 14:39 PKT: SAFETY GUARD 7th pause: equity $20.25, 5.1% below the 24h high $21.35 (set 18:24 PKT Nov 27). New buys paused until 20:39 PKT Nov 28; no override. That high leaves the 24h window ~18:24 PKT, so this should be the last pause from it. Paper bot meanwhile sold PROM at max hold (-0.67%).

2026-11-28 19:25 PKT: Daily unlock refresh: re-checked the next-7-day calendar (FF/GRVT/GUN/HYPE Nov 29, KMNO Nov 30, P Dec 1, STO Dec 2, KITE Dec 3 still on it; no new 2026 events found), dropped events older than Nov 27, bumped updated_utc. Copied to the paper bot's unlocks.json.

2026-11-28 20:54 PKT: LIVE BUY: ERA $8.35 at $0.0675 (rsi+keltner+zscore oversold, -3.7% vs 1h avg), first buy after pause #7 ended. OCO live on Binance: stop $0.0650 (-3.6%), target $0.0725 (+7.3%). Research (posted via action=research): no hack/delisting/lawsuit news; Caldera = Founders Fund-backed rollup-as-a-service gas/governance token, ~$12M cap, near its Sep 2026 all-time low; monthly unlocks on the 17th (~2.4% of supply; Nov 17 done, next Dec 17) = steady dilution. Added ERA Dec 17 unlock to unlocks.json (live + paper).

2026-11-28 21:09 PKT: SAFETY GUARD 8th pause: equity $20.20, 3.2% below the 24h high $20.86 (ERA open, slightly under water at $0.0672). New buys paused until 03:09 PKT Nov 29; ERA still managed by its OCO. No override.

- 2026-11-29 03:24 PKT: SAFETY GUARD 9th pause: equity $19.97, 3.7% below the 24h high $20.74 (ERA open, bid $0.0654 vs stop $0.0650). New buys paused until 09:24 PKT Nov 29; ERA still managed by its OCO. No override.

- 2026-11-29 13:09 PKT: LIVE SELL: ERA at $0.0676 (breakeven stop $0.0677 via OCO; peak $0.0717, target $0.0725 not reached): -$0.004 (-0.05%). Running totals: 10 closed, 5W/5L, net +$0.09; cash $20.25 (budget $20.15). No open position; new buys allowed (pause #9 ended 09:24 PKT).

- 2026-11-29 14:09 PKT: LIVE BUY: DODO $8.27 at $0.03953 (rsi+keltner+bollinger oversold, -4.2% vs 1h avg). OCO stop $0.03807 (-3.7%), target $0.04244 (+7.3%). Research: no new hack/delisting news; fully circulating supply (no unlocks); risk = Binance Monitoring Tag since May 2026. Second DODO trade (prior: -3.19% max-hold Nov 26).
- 2026-11-29 15:40 PKT: tested, NOT changed (user asked after ERA: "update target/stop from RSI and other indicators"). paper/bt_dynexit.py + log, same 151d data, live v6.3 rules, $20.15 and $1000, full + both halves. Baseline: +70.1% / +28.3% / +46.0% at $20.15 (dd 17.9%); +27.9% / -3.6% / +32.7% at $1000.
  - Sell on overbought (RSI/Bollinger/Keltner/StochRSI) once up 0.5R/1R/1.5R: +3.9% to -37% at $20; best (2 votes, 1R) +50.5% full but -0.9% 2nd half. Worse everywhere at $1000.
  - Sell when Supertrend turns down after 1R/1.5R: -23.7% / +42.9%. Sell on bearish score while in profit: +49.9% / +62.0%.
  - Re-aim the target each hour from ATR (close + 2-3 ATR): +25.4% / +31.4% (worse at $1000: -12.5% / -5.7%). Fixed 1.5R target: -16%.
  - No breakeven move: +72.9% full at $20 but worse 2nd half (+39.6%) and worse at $1000 (+23.1%), so not robust. Lock +0.5R instead of breakeven: +36.5%. Breakeven at 1R: -7.2%.
  - Why: these are dip buys; overbought readings come early in the bounce, so indicator exits cut the winners that go on to 2R, which pay for the losers. Keep fixed 2R target + breakeven at 1.5R + trail from 2R + runner mode. Re-check at the weekly report with more live trades.
  - Note: ERA (Nov 28-29) was closed by the breakeven stop (peak +6.2%, 1.7R; target +7.3%), not by the 24h rule.
- 2026-11-29 17:10 PKT: tested, NOT changed (user asked: stop re-buying the same coins; follow BTC). paper/bt_cooldown.py, bt_btc.py + logs; same 151d data, live v6.3, $20.15 and $1000, full + halves. Baseline +70.1% / +28.3% / +46.0% ($20), +27.9% / -3.6% / +32.7% ($1000).
  - Longer skip after a loss on that coin (1/3/5/7/14 days vs live 6h): +63.0 / +55.8 / +59.8 / +41.5 / +41.4% at $20, all worse. Skip after ANY trade (1/3/7 days): +52.9 / -6.1 / -20.6%. Repeats are not the problem: the backtest trades 73 different coins in 163 trades; most-repeated JST (8x) is a profitable repeat.
  - Stricter BTC rules (live already blocks coins in their own downtrend while BTC's 4h trend is down): no BTC filter +28.6%; no buys at all while BTC trend down +28.0%; skip if BTC -1% in 4h -15.7%; -2% in 4h +71.2% (~same as live, 1 trade different); -1% in 1h +69.8%; buy only after a green BTC hour +7.2%.
  - Closest candidate: skip buys if BTC fell >3% in the last 24h: +76.1% / +30.9% / +54.4% at $20 (dd 14.1% vs 17.9%), but worse at $1000 (+21.6% vs +27.9%, 1st half -9.7% vs -3.6%). Fails the "both sizes" rule, likely luck from ~5 trades. Watch it; re-test at the weekly report.
- 2026-11-29 17:25 PKT: deeper test of "skip buys if BTC fell >X% in last N hours" (user: "test it more, if it works we implement it"). paper/bt_btc2.py, bt_btc3.py + logs. Result: NOT implemented.
  - Sweep at $20.15 (18 settings, 2-5% over 12/24/48h): results jump around between neighbours (24h: -2% +66.8%, -2.5% +91.7%, -3% +76.1%, -3.5% +73.9%; 1st half of -2%/24h only +17.3% vs +28.3% baseline). No stable sweet spot = noise, not an edge.
  - Start dates (0/20/40/60/80 days in): at $20 better in 4 of 5 but +0.1% vs +7.2% in the last; at $50, $100, $1000 worse in 4 of 5.
  - Trades it changes at $20: removes 18 (avg -1.07%) but the freed slot takes 13 others (avg -0.49%) - small net effect from ~30 trades.
  - Many-slot check (5 and 10 slots, 600-1000 trades, so nearly every signal is taken): rule makes the average trade worse or equal (-0.06% -> -0.11%/-0.19%; -0.26% -> -0.28%). The $20 gain comes from which trades happened to fill the single slot, not from BTC drops predicting losses.
  - Keep the live BTC rule (when BTC 4h trend is down, only buy coins still in their own uptrend; worth +70% vs +29% without it).
- 2026-11-29 17:24 PKT: SAFETY GUARD 10th pause: equity $20.03, 3.05% below the 24h high $20.67 (set ~07:54 PKT Nov 29 while ERA was up). DODO open at bid ~$0.0389 (-1.6%). New buys paused 6h until 23:24 PKT Nov 29; DODO still managed by its OCO. With MAX_POS=1 no new buy was possible anyway while DODO is open. Working as designed, no override.
- 2026-11-29 19:25 PKT: daily unlock refresh. Web check (coinstats Dec 2026 calendar) found no new unlocks beyond the list (GRVT/GUN Nov 29, P Dec 1, STO Dec 2 already in). Dropped past events (W Nov 27). Copied to paper.
- 2026-11-29 21:54 PKT: LIVE SELL: DODO stop-loss via OCO at $0.03802 (entry $0.03953, peak $0.03968): -$0.332 (-4.01%). Paper bot stopped out of the same DODO setup at $0.03764 (-4.30%) the same hour = parity. Running totals: 11 closed, 5W/6L, net -$0.24; cash $19.91 (budget $20.15). PKT Nov 29: -$0.34 (under $1 alert). No open position; pause #10 keeps new buys off until 23:24 PKT.
- 2026-11-29 23:39 PKT: SAFETY GUARD 11th pause: first run after pause #10 ended, equity $19.91 (all cash, no open trade), 3.6% below the 24h high $20.67 (set ~07:54 PKT Nov 29, leaves the window ~07:54 PKT Nov 30). New buys paused 6h until 05:39 PKT Mon Nov 30. No open trades to manage. Working as designed, no override.
- 2026-11-30 05:39 PKT: SAFETY GUARD 12th pause: first run after pause #11 ended, equity $19.91 (all cash), still 3.6% below the 24h high $20.67 (leaves the window ~07:54 PKT). New buys paused 6h until 11:39 PKT Mon Nov 30. No open trades. Working as designed, no override.
- 2026-11-30 11:54 PKT: SAFETY GUARD 13th pause: first run after pause #12 ended, equity $19.91 (all cash), 3.2% below the 24h high $20.57 (set ~12:39 PKT Nov 29 while ERA was up; leaves the window ~13:39 PKT). New buys paused 6h until 17:54 PKT Mon Nov 30. No open trades. Working as designed, no override. Note for weekly report: pauses #10-#13 all came from one stale high while flat.
- 2026-11-30 15:00 PKT: WEEKLY REPORT 1 (Nov 24-30) delivered as a doc. Live: 11 closed, 5W/6L, net -$0.24 ($20.15 -> $19.91). Paper same week +$0.54 (14 trades); matched same-coin trades within 0-0.3% (except SHELL exit timing); gap = different coins (1 vs 2 slots, live pauses). Re-tests on fresh data to Nov 30 (paper/bt_week2.py, bt_week2b.py + logs; hist2/bt_cache2): BTC -3%/24h skip REJECTED (-12.1% vs +13.9% at $20.15, -7.8% vs +14.2% at $1000). Loss-limit "no new pause while flat" (backtest opt-in brk_flat): +60.8%/+21.6%/+61.5% vs +13.9%/-19.1%/+38.2% at $20.15, dd 16.8% vs 43.8%; at $1000 +22.9%/+0.9%/+22.0% vs +14.2%/+1.0%/+13.4%; start-date sweep at $100/$1000 better 2 of 5, dd lower 5 of 5. Fails the both-sizes/both-halves rule by 0.1 pt -> PROPOSED only, not implemented; re-test with next week's data. Paper bot (trader.py) switched off as planned; listing sniper keeps running. Next weekly report Mon Dec 7 15:00 PKT.
- 2026-11-30 18:09 PKT: LIVE BUY: OPG (OpenGradient) $5.99 at $0.1441 (rsi+keltner+zscore oversold, -9.8% vs 1h avg), first buy after pause #13 ended (no pause #14: the stale high left the 24h window). OCO live: stop $0.1354 (-6.0%), target $0.1614 (+12.0%). Research: no hack/delisting/lawsuit news; decentralized-AI compute token, ~25% of supply unlocked, monthly unlocks on the 21st (~0.8% supply; next Dec 21, outside the skip window). OCO kept. Cash $13.92.
- 2026-11-30 19:25 PKT: Daily unlock refresh: web check found no new Dec 1-7 2026 unlocks beyond the list (search results were 2025 calendars); kept SUI/P Dec 1, STO Dec 2, KITE Dec 3, ENA Dec 5, GRAM Dec 6, JTO/SOL Dec 7. OPG next monthly unlock Dec 21 (~0.8%, below the 1% rule). Bumped updated_utc; copied to paper.
- 2026-12-01 18:09 PKT: LIVE SELL: OPG max hold 24h at $0.1514 (entry $0.1441, peak $0.1556; score 0.11 < 0.20 so no extension): +$0.282 (+4.71%). Running totals: 12 closed, 6W/6L, net +$0.04. PKT Dec 1: +$0.28.
- 2026-12-01 18:09 PKT: LIVE BUY (same run): LISTA (Lista DAO) $5.99 at $0.0855 (rsi+keltner+zscore oversold, -6.9% vs 1h avg; whales net selling $3k). OCO live: stop $0.0803 (-6.0%), target $0.0958 (+12.0%). Research: no hack/delisting/lawsuit news; BNB Chain DeFi (slisBNB, lisUSD, Lista Credit), ~$30-35M cap, near Jul 2026 ATL. Monthly unlocks on the 20th; next Dec 20 (~33M LISTA, ~3.3% of supply, investors/team/treasury) added to unlocks.json (live + paper), so new LISTA buys skip Dec 13-21. OCO kept. Cash $14.20, equity ~$20.18.
- 2026-12-01 19:30 PKT: Daily unlock refresh: web search found no new Dec 2-9 2026 unlocks beyond the list (results were mostly 2025 calendars; the coinstats Dec 2026 calendar matches P/STO already in). List already covers STABLE/WPAY Dec 8, RAIN Dec 10, APT Dec 11. Dropped 5 past events (before Dec 1); 25 left. Bumped updated_utc; copied to paper.
- 2026-12-02 08:39 PKT: LISTA breakeven move: stop raised $0.0803 -> $0.0857 (new OCO) once the price passed 1.5R (peak $0.0938).
- 2026-12-02 09:13 PKT: LIVE SELL: LISTA take-profit via OCO at $0.0958 (entry $0.0855): +$0.709 (+11.82%). Recorded by a manual run at 09:16 PKT (user asked to run now). Running totals: 13 closed, 7W/6L, net +$0.75; cash ~$20.91 (budget $20.15). PKT Dec 2: +$0.71. No open position.
- 2026-12-02 09:35 PKT: PAPER daily bots started (user said yes): paper/daily_bots.py runs the two best long-history strategies on paper, $20.15 each, 0.1% fee + 0.1% slippage, fills at the daily close: breakout55 (close > prior 55-day high; exit close < prior 50-day low; up to 3 coins) and trend20 (close > 20-day avg and 30-day return > 0; exit close < 20-day avg; up to 3, best 30-day return first). Both only hold coins while BTC closes above its 50-day avg. Universe: all Binance USDT spot pairs except stablecoins, >= $300k daily volume (519 coins today). Checked from the 15-min loop; acts once per UTC day after 00:00 UTC (05:00 PKT); Discord note only when it trades. Day 1 (Dec 1 close): BTC $59.7k is 17.7% below its 50-day avg ($72.5k), so both stay in cash. Live dip-buying bot unchanged (user does not want to pause it). Compared in weekly reports.
- 2026-12-02 11:09 PKT: LIVE BUY: USUAL $9.69 at $0.0109 (rsi+keltner+zscore oversold, -2.8% vs 1h avg; whales flat). OCO live: stop $0.01054 (-3.2%), target $0.01161 (+6.5%). Research: no hack/delisting/lawsuit news; USD0 stablecoin-protocol governance token, small cap near ATL; UIP-13 simplified token structure; continuous emissions, no cliff unlock found (nothing added to unlocks.json). OCO kept. Cash $11.22, equity ~$20.89.
- 2026-12-02 19:35 PKT: Daily unlock refresh: web search found no new Dec 2026 unlocks beyond the list (results were 2025 calendars). Kept SUI/P Dec 1 (skip window runs to 1 day after) and STO Dec 2; nothing dropped, 25 events. Bumped updated_utc; copied to paper.
- 2026-12-02 20:24 PKT: LIVE SELL: USUAL stop-loss via OCO at $0.01054 (entry $0.0109, peak $0.0111): -$0.339 (-3.50%). Running totals: 14 closed, 7W/7L, net +$0.41. PKT Dec 2: +$0.37 (under $1 alert).
- 2026-12-02 20:24 PKT: LIVE BUY (same run): NIGHT (Midnight) $7.49 at $0.04741 (rsi+keltner+zscore oversold, -4.5% vs 1h avg; whales $13k in / $14k out). OCO live: stop $0.04546 (-4.1%), target $0.05131 (+8.2%). Research: no new hack/delisting news; Cardano-linked privacy L1, 24B supply. Glacier Drop thaw ends Dec 4 2026 in random rolling 90-day tranches (no single cliff, not added to unlocks.json). Past risks: Wanchain bridge incident, Jul 2026 290M-token sale to ATL. OCO kept. Cash $13.08, equity ~$20.55.
- 2026-12-03 13:24 PKT: LIVE SELL: NIGHT stop-loss via OCO at $0.04539 (entry $0.04741, peak $0.04894; never reached the 1.5R breakeven move): -$0.334 (-4.45%). Running totals: 15 closed, 7W/8L, net +$0.08. PKT Dec 3 so far: -$0.33 (under $1 alert). No open position.
- 2026-12-03 13:24 PKT: SAFETY GUARD 14th pause (same run): equity $20.23 (all cash) is 3.5% below the 24h high $20.96 (set ~14:29 PKT Dec 2 while NIGHT/USUAL were up; leaves the window ~14:29 PKT today). New buys paused 6h until 19:24 PKT Thu Dec 3. Working as designed, no override. Note for the Dec 7 re-test: the drop happened while holding NIGHT, but the pause fired right after the sale with the account flat, so check whether the 'no new pause while flat' guard would have skipped it.
- 2026-12-03 19:35 PKT: Daily unlock refresh: added HYPE Dec 6 (9.92M HYPE cliff, ~2% of released supply, team; Tokenomist) and WET Dec 9 (~192.5M WET cliff expected Dec 3-9, dated at the end of the window so the skip covers it). Dropped SUI/P (Dec 1). 25 events. Copied to paper. Pause #14 ended 19:24 PKT (the 19:24 run started 0.07s before the end so still logged the pause); buying resumes from the 19:39 PKT run; no pause #15 expected (24h high now ~$20.74, threshold ~$20.12 < $20.23).

## 2026-12-03 19:52 PKT — LIVE BUY OPG (first buy after pause #14)
- 14:39Z: bought $6.00 of OPG at $0.1395 (dip -7.8% vs 1h avg; rsi/keltner/bollinger/zscore oversold; no whale flow). OCO stop $0.1311 (-6.0%), target $0.1563 (+12.0%).
- Research: no hack/delisting/lawsuit news; OpenGradient AI-compute L1, ~$35M cap, ~25% unlocked. Monthly unlocks on the 21st (~3.8% of mcap) -> added OPG 2026-12-21 to unlocks.json (live+paper, 26 events). Previous live OPG trade Nov 30: +4.7%.
- Cash $14.23, equity $20.22; runs=938, no errors.

## 2026-12-03 21:54 PKT — SAFETY GUARD 15th pause (while HOLDING OPG)
- 16:54Z run: equity $20.06 was 3.3% below the 24h high $20.74 (high set ~04:54Z Dec 3). New buys paused 6h, until 22:54Z (03:54 PKT Fri).
- Fired while holding OPG (entry $0.1395, mark $0.1357, unrealised ~ -$0.16); OPG OCO stop $0.1311 / target $0.1563 stays live. No override.
- Context for the Dec 7 re-test: most of the gap to the 24h high is the realised NIGHT loss (-$0.33) plus earlier drift; OPG's open loss tipped it over.

## 2026-12-03 23:22 PKT — LIVE SELL OPG + USER PAUSE (BTC crash)
- OPG stop-loss filled at $0.1311 (entry $0.1395): -$0.373 (-6.21%). BTC -13% in 24h (~$51.7k, low $50.9k); OPG -17.5%.
- Totals: 16 closed, 7W/9L, net -$0.29. PKT Dec 3 (ends 19:00Z) -$0.71 (under $1).
- 18:20Z: USER asked to stop buying (BTC crashing) -> /api/control action=pause (paused_by_user). Flat, all cash.
- USER: "Start buying when bitcoin starts pumping." Resume rule I use: BTC/USDT last price >= 3% above its crash low AND above its 12-hour average (hourly closes); checked every 15 min; then action=resume. Loss-limit pause #15 also runs until 22:54Z.

## 2026-12-04 02:19 PKT — USER PAUSE LIFTED (BTC recovery rule met)
- 21:18Z: btc_pump.py -> BTC $52,690, +3.6% above crash low $50,855 and above its 12h average ($52,682) -> PUMP=YES.
- Called /api/control action=resume per the user's instruction ("start buying when bitcoin starts pumping"). Flat, cash $19.86.
- Bot's own loss-limit pause #15 still blocks new buys until 22:54Z (03:54 PKT); first possible buy is the 23:09Z run.

## 2026-12-04 02:34 PKT — SAFETY GUARD 16th pause (while FLAT)
- 21:24Z run: equity $19.86 is 4.2% below the 24h high $20.74 (set ~04:54Z Dec 3). New buys paused 6h, until 03:24Z Dec 4 (08:24 PKT). pause_until_ms 1796354669474.
- Fired while FLAT (all cash) — the exact case the Dec 7 'no new loss-limit pause while flat' re-test is about. The $20.74 high stays in the 24h window until ~04:54Z, so another pause at the 03:24Z run is likely (to ~09:24Z / 14:24 PKT). No override.
- User pause had been lifted at 21:19Z per the BTC-recovery rule; buying is now blocked only by this guard.

## 2026-12-04 04:57 PKT — USER PAUSE (new rule: resume only above BTC $55k)
- User: "Start your buying if BTC crosses 55k else it should be paused." -> /api/control action=pause (paused_by_user=true). Flat, cash $19.86.
- New resume rule (replaces the 3%-bounce rule): resume when BTC/USDT last price > $55,000. Checked every 30 min while flat; if BTC drops back under $55k after resuming, pause again.

## 2026-12-04 08:34 PKT — SAFETY GUARD 17th pause (while FLAT, re-fire)
- 03:24Z run: equity $19.86 is 4.2% below the 24h high $20.74 (set ~04:54Z Dec 3). New buys paused until 09:24Z (14:24 PKT). pause_until_ms 1796376269625.
- Second back-to-back flat pause (#16 then #17) from the same 24h high; the high leaves the window ~04:54Z, so no #18 expected. User pause ($55k BTC rule) also active.

## 2026-12-04 19:36 PKT — daily unlock refresh
- Added CRO 2026-12-16 (~1.17B, ~2.25% of released supply, Cronos Strategic Reserve) and IRYS 2026-12-25 (~6% of circulating, first monthly release). Dropped STO (Dec 2). 27 events.
- Bot still user-paused ($55k BTC rule; BTC ~$51.9k), flat, cash $19.86.

## 2026-12-04 18:15Z — BTC $55k gate built into the bot; quiet while paused (user request)
- User (23:09 PKT): "stop sending messages on claude and disco when buying is paused".
- New `btc_gate` (control action `btcgate`, note=price): each 15-min run reads BTC; above the gate → resume buying,
  below → pause. Only lifts pauses the gate set (a manual `pause` holds). Loss-limit pause is untouched.
- While buying is paused and nothing is held: no Discord check report and no daily summary. Errors and the
  gate's own resume/pause line still go out. Normal reports come back as soon as buying resumes or a trade is open.
- Claude's 30-min chat check loop is stopped; the bot now applies the $55k rule itself. Tests: tests/sim.py (gate/quiet block).

## 2026-12-05 00:10Z — Daily unlock refresh
- Dropped KITE (Dec 3, past). No new events found (PUMP, WET, HYPE, PIEVERSE, CRO, ARB, ZRO, IRYS already listed). BTC $44.8k (low $42k): bot stays paused by the $55k gate, flat, quiet.

## 2026-12-07 00:10Z — Daily unlock refresh
- Dropped ENA (Dec 5, past); nothing new found. BTC $46.5k: bot still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-07 10:30Z — Weekly report 2
- Week Nov 30-Dec 7: 5 live trades, 2W/3L, -$0.054. Totals 16 closed, 7W/9L, -$0.29; equity $19.86, flat, paused by the $55k gate (BTC ~$48.1k).
- Re-test on fresh data (hist3/bt_cache3, 118 coins, 3956h): "no new loss-limit pause while flat" FAILS ($20.15 2nd half 28.9 vs 29.4; $1000 worse in all periods, dd 17.4 vs 15.1). Not implemented. "BTC -3%/24h skip" fails at $1000 again.

## 2026-12-08 00:10Z — Daily unlock refresh
- Dropped GRAM, HYPE (Dec 6, past); nothing new found. BTC $47.5k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-09 00:10Z — Daily unlock refresh
- Dropped JTO, SOL (Dec 7, past); nothing new (STABLE, PUMP, APT already listed). BTC $47.4k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-10 00:10Z — Daily unlock refresh
- Dropped STABLE, WPAY (Dec 8, past); added M (MemeCore) and UB (Unibase) Dec 12 (BeInCrypto/Tokenomist weekly). BTC $50.3k: still paused by the $55k gate, flat, quiet, no errors. Sniper (paper) bought COSTB, XIAOMIB, ZHONGJIB.

## 2026-12-11 00:10Z — Daily unlock refresh
- Dropped WET (Dec 9, past); nothing new. BTC $46.9k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-12 00:10Z — Daily unlock refresh
- Dropped RAIN (Dec 10, past); added ARB Dec 16 (CoinGabbar lists Dec 16; kept Dec 15 too). BTC $47.3k: still paused by the $55k gate, flat, quiet, no errors. Sniper (paper) bought PREDICT.

## 2026-12-13 00:10Z — Daily unlock refresh
- Dropped APT (Dec 11, past); nothing new. BTC $47.7k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-14 00:10Z — Workspace reset; daily refresh
- The cloud workspace was replaced: the paper bots (snipe.py, daily_bots.py, btc_pump.py), their state files and the Discord webhook file were lost. The live bot on Vercel is unaffected (no errors; $55k gate still paused, BTC $47.7k). Repo re-cloned; control token file restored. Paper bots cannot run until rebuilt.
- Unlocks: dropped PUMP, M, UB (Dec 12, past).

## 2026-12-15 00:10Z — Daily refresh
- Unlocks: dropped events before Dec 14. BTC $45.8k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-16 00:10Z — Daily refresh
- Unlocks: dropped PIEVERSE (Dec 14, past). BTC $44.3k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-17 00:10Z — Daily refresh
- Unlocks: dropped Dec 15 events (ARB, SEI, STRK). BTC $44.0k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-18 00:10Z — Daily refresh
- Unlocks: dropped Dec 16 events (CRO, ARB). BTC $45.1k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-19 00:10Z — Daily refresh
- Unlocks: dropped ERA (Dec 17, past); added STRK Jan 15, ONDO Jan 17, LIT Jan 28 2027. BTC $45.8k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-22 00:10Z — Daily refresh
- Unlocks: dropped Dec 20 events (LISTA, ZRO). BTC $45.0k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-23 00:10Z — Daily refresh
- Unlocks: dropped Dec 21 events (MORPHO, OPG). BTC $47.9k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-26 00:10Z — Daily refresh
- Unlocks: dropped MON (Dec 24, past); no new Jan 2027 events beyond ONDO/STRK/LIT. BTC $49.9k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-27 00:10Z — Daily refresh
- Unlocks: dropped Dec 25 events (XPL, IRYS). BTC $49.3k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-29 00:10Z — Daily refresh
- Unlocks: dropped LIT (Dec 27, past). BTC $49.1k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-30 00:10Z — Daily refresh
- Unlocks: added Jan 2027 events TRUMP Jan 1, ENA Jan 5, ARB Jan 16, ONDO Jan 18 (some trackers say 17; both kept), ZRO Jan 20, XPL Jan 25, EIGEN Jan 30 (Phemex/cryptonews calendars). BTC $48.1k: still paused by the $55k gate, flat, quiet, no errors.

## 2026-12-31 00:10Z — Daily refresh
- Unlocks: dropped FF (Dec 29, past). BTC $50.1k: still paused by the $55k gate, flat, quiet, no errors.

## 2027-01-02 00:10Z — Daily refresh
- Unlocks: dropped Dec 2026 events. BTC $47.3k: still paused by the $55k gate, flat, quiet, no errors.
