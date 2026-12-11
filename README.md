# MNQ ATR Calculator

A strategy-specific, paper-trading risk calculator for Micro E-mini Nasdaq-100 (MNQ) futures. The app combines a manually entered ATR(14) reading with fixed strategy parameters and a lightweight opening-session bias check to display planned dollar risk, a 3R target value, and the 1R breakeven threshold.

[![Open the live app](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://mainpy-om9wfdxwdwsbyzj3bv8ckc.streamlit.app)

> **Prototype and decision-support tool.** It does not place orders, guarantee fills, or replace independent checks of market data and risk. The current implementation displays dollar risk/reward values; it does **not** accept an entry price or calculate exact stop-loss and take-profit price levels.

## What it does

- Accepts a manually supplied MNQ ATR(14) value.
- Applies the strategy's fixed **8-contract** position size, **0.75× ATR stop**, and **2.25× ATR target**.
- Displays the resulting modeled stop-loss amount, target amount, and 1R breakeven threshold in dollars.
- Shows a **TRADE** or **WAIT** state based on whether the ATR is within the configured risk limit and the opening-session bias is LONG or SHORT.
- Calculates a maximum acceptable ATR from the strategy's **$450 modeled risk cap**.

## Strategy parameters and math

The calculator is intentionally tied to one MNQ strategy configuration:

| Parameter | Value |
| --- | ---: |
| Contracts | 8 MNQ |
| MNQ point value | $2.00 per index point, per contract |
| Stop distance | 0.75 × ATR(14) |
| Target distance | 2.25 × ATR(14) |
| Target-to-risk ratio | 3:1 |
| Breakeven threshold | 1R, equal to modeled initial risk |
| Maximum modeled risk | $450 |
| Maximum permitted ATR | 37.50 points |

For an ATR value (A):

- **Stop distance:** (0.75A) points
- **Target distance:** (2.25A) points
- **Modeled stop risk:** (0.75A 	times $2 	times 8 = $12A)
- **Modeled target value:** (2.25A 	times $2 	times 8 = $36A)
- **1R breakeven threshold:** ($12A)
- **Maximum ATR at the configured risk cap:** ($450 / $12 = 37.50) points

### Worked example

At **ATR(14) = 30.00**:

- Stop distance: **22.50 points**
- Target distance: **67.50 points**
- Modeled stop risk: **$360**
- Modeled target value: **$1,080**
- 1R breakeven threshold: **$360**
- State: **WAIT** unless the opening-session bias qualifies as LONG or SHORT

The live app was checked with ATR 30.00 and displayed the $360 stop-risk amount, $1,080 target amount, and $360 breakeven threshold. These are arithmetic outputs under the stated assumptions, not realized or guaranteed trading results.

## Opening-session bias

The app retrieves one-minute MNQ futures data for `MNQ=F` through `yfinance`, using a seven-day request and a 20-second Streamlit cache. It converts timestamps to U.S. Eastern Time and evaluates the current day's bars labeled **9:30–9:58 a.m. ET**.

The bias combines five directional checks: net opening-window movement, the last close relative to a volume-weighted typical-price reference, linear close-price slope, up-candle versus down-candle volume, and rising versus falling closes. A score of at least +3 produces LONG; at most −3 produces SHORT; otherwise the result is WAIT. The app requires at least 27 non-null bars and a bar timestamp at or after 9:58 ET. Missing data or calculation errors result in WAIT.

A **TRADE** state requires both a qualifying LONG/SHORT bias and an ATR greater than zero and no greater than 37.50. The bias is a simple prototype filter; it has not been independently validated as a predictive signal.

## Why it was built

AI-accelerated backtesting of the strategy suggested that ATR-based stops could be a more robust variation than the prior stop approach. Applying ATR distances and risk limits quickly during a live futures session involved repeated arithmetic, so this calculator was built to make the strategy's fixed sizing and risk rules easier to check in real time.

The backtesting rationale is the project's origin story, not a claim of guaranteed profitability. The historical dataset, full backtest workflow, and reproducibility package are not included in this repository.

## Current limitations

- **No price-level output:** The app has no entry/current-price input. It reports dollar risk, dollar target value, and the breakeven threshold, not exact stop, target, or breakeven prices.
- **ATR is manual:** The app does not calculate ATR(14) from candles. The user enters the value to evaluate.
- **Fixed configuration:** Contract count, point value, stop/target multiples, and risk cap are constants in the source code.
- **External market data:** Bias depends on Yahoo Finance data accessed through `yfinance`. Availability, completeness, timing, and suitability for live execution are not guaranteed.
- **Opening-window dependency:** Before the 9:30–9:58 ET window is complete, or when the data requirements are not met, the app should show WAIT.
- **Modeled risk only:** Calculations exclude commissions, fees, slippage, spread, gaps, liquidity, and execution effects. Actual losses can exceed the displayed amount.
- **Not an execution or validation system:** No broker connection, order placement, position management, historical performance report, or formal statistical validation is included.
- **Minimal project verification:** The repository does not currently include an automated test suite or CI workflow.

## Run locally

Requires Python 3.9 or later.

```bash
git clone https://github.com/braylonsutton3/ATR-CALC2.git
cd ATR-CALC2

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

python -m pip install -r requirements.txt
streamlit run main.py
```

The app opens at the local URL printed by Streamlit, usually `http://localhost:8501`. An internet connection is needed for the Yahoo Finance data request used by the bias check. The current app code does not require user API keys or broker credentials.

## Deploy with Streamlit Community Cloud

1. Connect the GitHub repository `braylonsutton3/ATR-CALC2` to Streamlit Community Cloud.
2. Select the `main` branch and `main.py` as the application entry point.
3. Deploy with `requirements.txt` as the dependency list.

The published app is available at [mainpy-om9wfdxwdwsbyzj3bv8ckc.streamlit.app](https://mainpy-om9wfdxwdwsbyzj3bv8ckc.streamlit.app).

## Repository contents

| File | Purpose |
| --- | --- |
| `main.py` | Streamlit interface, opening-session bias, and strategy risk calculations |
| `requirements.txt` | Python dependencies |
| `README.md` | Project overview, math, operating notes, and limitations |

## Development plan

1. Add an entry-price input and display direction-aware stop, target, and breakeven price levels while preserving the existing strategy rules.
2. Make the ATR(14) input and MNQ contract count configurable. Automatically recalculate the stop and target distances, modeled dollar risk and target value, 1R breakeven threshold, maximum ATR permitted under the $450 risk cap, and TRADE/WAIT result from the selected inputs and the existing strategy multiples.
3. Add unit tests for ATR bounds, configurable sizing, risk/target arithmetic, and LONG/SHORT price calculations.
4. Improve market-data freshness and continuity checks, and make feed failures visible to the user.
5. Package the backtesting data and methodology needed to reproduce the ATR-stop comparison and validate the opening-bias filter.

## Disclaimer

For educational and paper-trading research use. Futures trading involves substantial risk. A displayed risk estimate is not a guarantee that a stop will execute at its intended price or cap realized loss.
