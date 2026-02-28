# Tradingview

Current strategy script:

- `ULTIMATE_SMC_BOS_Trendline_Prop_v2.pine`

## Current version notes (Stable High-PnL + ACAD exit + progressive partial TP + add-on on retrace)
- Core strategy remains unchanged for entries:
  - BOS + trendline breakout core,
  - volume filter,
  - session filter,
  - ATR-buffer stop + RR take-profit.
- Added optional checkbox-controlled exit filter based on ACAD logic from higher timeframe:
  - `Use ACAD 4H Exit Signal` (default OFF),
  - `ACAD Exit Timeframe` (default `240`).
- Added "soft" ACAD exit mode for gentler behavior:
  - `Use Soft ACAD Exit (partial)` (default ON),
  - `Soft Exit Qty %` (default 50%),
  - `Min R Profit For ACAD Exit` (default 0.5R).
- Added progressive partial take-profit scale-out (default ON):
  - closes 20% at +1% from entry (`Partial TP1`),
  - then closes 30% of the remaining position at +2% from entry (`Partial TP2`),
  - then closes configurable share at +3% from entry (`Partial TP3`),
  - all TP distances and close percentages are user-configurable in Inputs for manual tuning,
  - works for both LONG and SHORT.
- Added optional add-on (position increase) after TP1 pullback:
  - `Use Add-On After TP1 Retrace` (default OFF),
  - `Add-On Retrace % from TP1` (default 2.1%),
  - `Add-On Qty % of Initial Entry` (default 30%).
  - Add-on quantity is calculated from the initial entry size captured when the position opens.
  - Added add-on anti-whipsaw controls and dedicated fast exits:
    - `Add-On Min Bars After TP1` (delay before add-on),
    - `Add-On Min Bars After Base Entry` (prevents add-on too close to base entry),
    - `Use ATR% Filter For Add-On` + `Add-On Max ATR%` (skip add-on in high-volatility spikes),
    - `Add-On Fast TP %` and `Add-On Fast SL %` (separate risk/target profile for add-on entries).
  - Add-on state is reset at each new base entry to avoid stale TP1/add-on flags leaking across trade flips.
- Added direction guard on base entries to avoid accidental same-direction stacking when pyramiding is enabled for add-ons:
  - LONG base entries only when flat/short (`position_size <= 0`),
  - SHORT base entries only when flat/long (`position_size >= 0`).
- Added optional Hybrid green/white HTF regime controls for A/B testing:
  - `Use Hybrid Green/White HTF Filter For Entries` (entry gating by HTF green-vs-white RSI regime),
  - `Use Hybrid Trend Flip Soft Exit` (partial close on confirmed HTF regime flip),
  - `Block Add-On Against Hybrid HTF Trend` (prevents retrace add-ons against HTF regime).
  - Supporting parameters: `Hybrid HTF Filter Timeframe`, green/white lengths, `Hybrid Min Gap`, `Hybrid Hold Bars`, and `Hybrid Soft Exit Qty %`.
- Exit behavior when checkbox is ON:
  - if ACAD prints a bullish TP signal on confirmed HTF close -> close/trim SHORT,
  - if ACAD prints a bearish TP signal on confirmed HTF close -> close/trim LONG.
- Preserved defaults tuned for current best profile: `swing=66`, `trendline=6`, `slope=0.5`, `volume=2`, `ATR=2`, `ATR buffer=7.0`, `RR=2.2`, session `00:00-20:30`.
- Current tuned defaults also enable:
  - ACAD soft exit (`Use ACAD 4H Exit Signal=ON`, `Soft Exit Qty %=20`, `Min R Profit For ACAD Exit=1.25`),
  - progressive TP (`TP1/TP2/TP3 distances=1/5.7/7.8`, close percents `5/5/5`),
  - add-on retrace (`Use Add-On After TP1 Retrace=ON`, `Add-On Qty %=35`, `Add-On Min Bars After TP1=3`, `Add-On Min Bars After Base Entry=4`, `Add-On Max ATR%=0.7`, `Add-On Fast TP%=5.7`, `Add-On Fast SL%=0.8`),
  - post add-on partial lock (`Use Post Add-On Partial Lock=ON`, `Post Add-On Trigger %=2.0`, `Post Add-On Close %=90`).
- Properties defaults for realistic 150$ / 2x profile: `initial_capital=150`, `USD`, `strategy.percent_of_equity qty=100%` (base entry notional ≈ 150 at 150 equity and grows with compounding), `margin_long=50`, `margin_short=50` (2x), `commission=0.1%`, `slippage=10`.
- With these safer defaults and `Add-On Qty % of Initial Entry=35`, add-on notional is ~52.5 when base is ~150 (i.e. ~100% + 35% of equity notional under the 2x model), reducing margin-call probability.

- Added preset script `ULTIMATE_SMC_BOS_Trendline_Prop_v2_PRESET_600_45_60.pine` with locked defaults from the screenshoted high-performance profile: `initial_capital=600`, `default_qty=45.333%`, `pyramiding=2`, `Add-On Qty=60`, `Add-On Min Bars After Base Entry=4`, `Post Add-On Trigger=3`, `Post Add-On Close=60`.
- Marked this preset as the **"боевой вариант"** (live candidate) for upcoming real-capital testing.
