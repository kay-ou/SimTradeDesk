# SimTradeDesk

**English** | [简体中文](./README_CN.md) | [Deutsch](./README_DE.md) | [繁體中文（台灣）](./README_TW.md) | [繁體中文（香港）](./README_HK.md)

SimTradeDesk is the dedicated desktop edition of SimTradeLab, delivering a fast, secure, and fully local environment for strategy development, backtesting, simulation, and broker-side deployment. It builds on the open-source SimTradeLab core while offering a refined, commercial-grade desktop experience.

> **No Python. No environment setup. Just download, install, and start building strategies.**

## Features

- **PTrade-compatible API** — 46 core APIs; strategies run identically on PTrade and locally
- **Strategy editor** — autocompletion and syntax highlighting for PTrade API
- **Backtesting** — A-share historical data with real-time log streaming
- **Parameter optimizer** — hyperparameter search with walk-forward validation (optimization period + holdout period)
- **Results visualization** — equity curves, drawdown charts, trade history, and key metrics
- **Backtest comparison** — overlay NAV curves with time-axis alignment and side-by-side metric tables
- **Version history** — automatic strategy snapshots with diff view and one-click restore
- **CSV / PNG export** — export data tables and charts
- **Built-in terminal** — integrated command-line panel for quick debugging
- **Multi-language UI** — Simplified Chinese / English / German / Traditional Chinese (Taiwan, `zh-TW`) / Traditional Chinese (Hong Kong, `zh-HK`)
- **Cross-platform** — Windows, macOS, Linux

## Demo

[![Workspace preview](screenshot/workflows/en/strategy-flow.gif)](screenshot/workflows/en/strategy-flow.gif)

[Try the interactive workspace ↗](https://simtrade.cc.cd/#workflow) · [Download SimTradeDesk](https://github.com/kay-ou/SimTradeDesk/releases/latest)

## Practical workflows

### From idea to backtest

Choose a regional example → edit its parameters → save and run → inspect returns, drawdown and trade records.

| Build a strategy without code | Replay a trade |
| :---: | :---: |
| [![Build a strategy without code](screenshot/workflows/en/lowcode-flow.gif)](screenshot/workflows/en/lowcode-flow.gif) | [![Replay a trade](screenshot/workflows/en/trade-replay.gif)](screenshot/workflows/en/trade-replay.gif) |
| Choose a stock universe, set filters and ranking, configure positions and risk, then review and backtest. | Open the trade table and click a record to inspect its candlestick chart, buy/sell markers and volume. |

The low-code and trade-replay examples use A-shares. All demonstrations use illustrative data.

Keep refining:

- [Optimization and holdout validation](screenshot/optimizier.png)
- [Save, compare and restore versions](screenshot/verion_diff.png)

## Screenshots

Screenshots use the current desktop interface with illustrative data. Click an image to view it at full size.

[![Strategy workspace](screenshot/main.png)](screenshot/main.png)

| Low-code strategies · A-shares | Performance & risk |
| :---: | :---: |
| [![Low-code strategies · A-shares](screenshot/lowcode.png)](screenshot/lowcode.png) | [![Performance & risk](screenshot/results.png)](screenshot/results.png) |

| Dark workspace | Parameter optimization |
| :---: | :---: |
| [![Dark workspace](screenshot/dark_mode.png)](screenshot/dark_mode.png) | [![Parameter optimization](screenshot/optimizier.png)](screenshot/optimizier.png) |

<details>
<summary>More workspace views</summary>

| Compare backtests | Trade details |
| :---: | :---: |
| [![Compare backtests](screenshot/NAV_overlay.png)](screenshot/NAV_overlay.png) | [![Trade details](screenshot/trade_details.png)](screenshot/trade_details.png) |

| Data management | Version comparison |
| :---: | :---: |
| [![Data management](screenshot/data_management.png)](screenshot/data_management.png) | [![Version comparison](screenshot/verion_diff.png)](screenshot/verion_diff.png) |

| Settings & markets | Sign in |
| :---: | :---: |
| [![Settings & markets](screenshot/user_settings.png)](screenshot/user_settings.png) | [![Sign in](screenshot/Login.png)](screenshot/Login.png) |

[![Integrated terminal](screenshot/terminal.png)](screenshot/terminal.png)

</details>


## Download

Pre-built installers are available on the [Releases](https://github.com/kay-ou/SimTradeDesk/releases) page.

| Platform | File                                             |
| -------- | ------------------------------------------------ |
| Windows  | `SimTradeDesk-Setup-x.y.z.exe`                 |
| macOS    | `SimTradeDesk-x.y.z.dmg`                       |
| Linux    | `SimTradeDesk-x.y.z-linux.AppImage` / `.deb` |

## Product Tiers

| Feature                        | Basic | Premium |
| ------------------------------ | :---: | :-----: |
| Strategy editing & backtesting |  ✓  |   ✓   |
| Backtest history & restore     |  ✓  |   ✓   |
| Version history & diff         |  ✓  |   ✓   |
| Multi-language & themes        |  ✓  |   ✓   |
| Parameter optimizer            |      |   ✓   |
| Backtest comparison            |      |   ✓   |
| Trade detail table             |      |   ✓   |
| Data export (CSV / PNG)        |      |   ✓   |
| History search                 |      |   ✓   |
| Built-in terminal              |      |   ✓   |

New users receive a **30-day Premium trial** upon registration.

## Referral Program

Share your referral code with friends. They get **¥10 off** their first month, and you earn commission on every subscription payment — automatically credited to your account balance toward your next renewal.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## Feedback & Issues

Found a bug or have a feature request? Please open an [Issue](https://github.com/kay-ou/SimTradeDesk/issues).

## License

Proprietary. All rights reserved — contact kayou@duck.com.
