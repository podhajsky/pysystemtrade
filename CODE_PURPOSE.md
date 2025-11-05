# pysystemtrade - Code Purpose and Overview

## Project Summary

**pysystemtrade** is an open-source Python framework for systematic trading, created by Rob Carver. It implements the trading system framework outlined in his book ["Systematic Trading"](http://www.systematictrading.org) and is actively developed on [his blog](http://qoppac.blogspot.com).

**Version:** 0.29.0
**License:** GNU GPL v3
**Author:** Rob Carver
**Primary Use Case:** Futures trading backtesting and production automation

## Core Purpose

pysystemtrade serves two primary purposes:

### 1. Backtesting Engine
- Provides a complete backtesting environment for systematic trading strategies
- Implements optimization and system design principles from "Systematic Trading"
- Works "out of the box" for examples in Chapter 15 of the book
- Allows traders to test strategies against historical data before risking capital

### 2. Production Trading System
- Designed to evolve into a fully automated futures trading system
- Integrates with Interactive Brokers for live trading
- Uses the [IB insync library](https://ib-insync.readthedocs.io/api.html) for broker connectivity
- Handles regularly updated market data and automated execution

## Architecture Overview

The codebase is organized into modular components:

### Core Modules

- **syscore/** - Core functionality and algorithms (volatility calculations, utilities)
- **sysdata/** - Data management and storage layer for prices, instruments, and configurations
- **systems/** - System components that orchestrate trading rules, position sizing, and portfolio construction
- **syssims/** - Simulation and backtesting framework

### Trading Operations

- **sysprices/** - Price data handling and management
- **sysbrokers/** - Broker connectivity (Interactive Brokers integration)
- **sysproduction/** - Production trading system components for live trading
- **syslogdiag/** - Logging and diagnostics for monitoring systems
- **sysinit/** - Initialization and configuration utilities

### Supporting Components

- **data/** - Historical market data in CSV format (38+ instruments including futures on commodities, bonds, equity indices, FX, and volatility)
- **examples/** - Example implementations and use cases
- **docs/** - User guides and documentation
- **private/** - Private configuration files (YAML)

## Key Features

1. **Trading Rules**: Implements various technical trading rules (e.g., EWMAC - Exponential Weighted Moving Average Crossover)
2. **Risk Management**: Position sizing based on volatility targeting
3. **Portfolio Construction**: Handles diversification across multiple instruments
4. **Data Pipeline**: CSV-based data storage with support for multiple price types (adjusted, multiple prices, FX prices, roll calendars)
5. **Carry Trading**: Built-in support for carry strategies in futures markets
6. **Configuration-Driven**: Uses YAML configuration files for system parameters
7. **Extensible Framework**: Designed for traders to implement their own strategies

## Supported Instruments

Covers major asset classes:
- **Agricultural**: Corn, Soybeans, Wheat, Lean Hogs, Live Cattle
- **Fixed Income**: US Treasuries (2Y, 5Y, 10Y, 20Y), European bonds (Bund, Bobl, BTP, OAT), Korean bonds
- **Equity Indices**: S&P 500, NASDAQ, STOXX, CAC, AEX, SMI, KOSPI
- **FX**: EUR, GBP, JPY, AUD, NZD, MXP
- **Commodities**: Gold, Copper, Platinum, Palladium, Crude Oil, Natural Gas
- **Volatility**: VIX, V2X
- **Short-term Interest Rates**: Eurodollar

## Technical Requirements

- Python 3.6+
- Key dependencies: pandas, numpy, scipy, matplotlib, PyYAML, ib_insync
- Not available on PyPI (install via git clone)

## Use Cases

1. **Quantitative Researchers**: Backtest systematic trading strategies
2. **Algorithmic Traders**: Implement automated futures trading systems
3. **Portfolio Managers**: Design diversified multi-asset portfolios
4. **Students/Learners**: Study systematic trading implementation in production-quality code

## Design Philosophy

- **Systematic Approach**: Rule-based, repeatable trading decisions
- **Modularity**: Clean separation between data, rules, risk management, and execution
- **Transparency**: Open-source code allows full understanding of system behavior
- **Extensibility**: Framework designed for customization and enhancement
- **Production-Ready**: Includes logging, diagnostics, and error handling for live trading

## Important Caveats

As stated by the author:
- No warranty or guarantee of profitability
- All financial trading involves risk of loss
- Leveraged futures trading can result in losses exceeding initial capital
- Backtested results don't guarantee future performance
- Use at your own risk
- Author is not a registered financial advisor

## References

- Blog: http://qoppac.blogspot.co.uk/p/pysystemtrade.html
- Book: "Systematic Trading" by Rob Carver (www.systematictrading.org)
- GitHub: https://github.com/robcarver17/pysystemtrade
- Examples Repository: https://github.com/robcarver17/pysystemtrade_examples

---

*This document provides an overview of the pysystemtrade codebase structure and purpose. For detailed usage instructions, see the [introduction](docs/introduction.md) and [user guide](docs/userguide.md).*
