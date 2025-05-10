# Algorithmic Trading Backtesting Engine with Microstructure Modeling

## Project Description

This project implements a flexible backtesting engine designed to evaluate algorithmic trading strategies on historical market data. A key focus of this engine is to incorporate realistic market microstructure effects, specifically **bid-ask spread** and **market impact**, to provide more accurate performance assessments than basic backtesters that assume trades execute at a single price without cost.

The engine is designed to be **strategy-agnostic**, allowing for the evaluation of different algorithmic approaches, including the Factor-Based and Machine Learning-Based strategies being developed separately (links to those repos can be added here once created).

By simulating trades with realistic transaction costs and market impact, this backtesting engine aims to bridge the gap between theoretical strategy performance and expected real-world trading outcomes.

## Features

* **Historical Data Simulation:** Processes historical market data chronologically.
* **Multi-Asset Support:** Capable of handling backtests across a universe of assets.
* **Strategy-Agnostic Design:** Clear interface for plugging in various trading strategies (e.g., technical indicator-based, factor-based, ML-driven).
* **Realistic Order Execution:** Simulates trade execution considering the following microstructure effects:
    * **Bid-Ask Spread:** Accounts for the cost of crossing the spread when buying (executing near Ask) and selling (executing near Bid).
    * **Market Impact:** Models the price movement caused by the strategy's own order size relative to market liquidity.
* **Portfolio Management:** Tracks cash, asset positions, and calculates overall portfolio value over time.
* **Performance Analysis:** Generates key trading performance and risk metrics (Total Return, Annualized Return, Volatility, Sharpe Ratio, Maximum Drawdown, etc.) *after* accounting for simulated transaction costs.
* **Visualization:** Plots the strategy's equity curve and key performance indicators.

## Microstructure Modeling Approach

To simulate realistic transaction costs without requiring full tick or Level 2 order book data (which is often difficult to obtain historically), this engine employs simplified models for bid-ask spread and market impact.

* **Bid-Ask Spread:**
    * **Assumption:** A simplified approach assumes a fixed percentage spread or a spread estimated from daily OHLC data (e.g., using methodologies like Corwin-Schultz if daily data is used).
    * **Implementation:** When an order is executed at a price `P`, the effective price is adjusted:
        * Buy Order: `Effective Price = P * (1 + Simulated Spread % / 2)`
        * Sell Order: `Effective Price = P * (1 - Simulated Spread % / 2)`
* **Market Impact:**
    * **Assumption:** Market impact is estimated based on the order size relative to recent trading volume (e.g., Average Daily Volume - ADV) and potentially volatility. A common simplified approach uses a power-law model (e.g., square root).
    * **Implementation:** The price impact `Impact` for an order of size `Q` for an asset with average volume `V_avg` and volatility `σ` might be estimated using a formula like:
        `Impact = k * (Q / V_avg)^α * σ` (where `k` and `α` are calibration constants, often `α=0.5` for square root impact).
        This impact is added to the effective price for buys and subtracted for sells *after* the spread adjustment.
* **Slippage:** The combined effect of spread and market impact contributes to the total simulated slippage.
* **Note:** The specific parameters and formulas used for spread and impact modeling are simplifications. Accurate microstructure modeling is a complex research area, and these models provide a more realistic backtest than assuming zero costs but are not a perfect representation of real-world execution in all market conditions. The models can be refined with higher-frequency data or more sophisticated calibration methods.

## Project Structure


