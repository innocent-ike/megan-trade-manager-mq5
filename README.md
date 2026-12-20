# MEGAN Trade Management System (`TradeManager_v2.mq5`)

An MQL5 Expert Advisor for MetaTrader 5 that tracks open positions, sends Telegram alerts on trade execution/modification/closure, optionally sets a 1:2 risk-reward take profit, and enforces session-based cutoff closes.

## Features
* **Telegram Alerts:** Notifies on startup, new executions, SL/TP modifications, and position exits (with JSON-escaped payloads).
* **Auto 1:2 RR:** If a new position has a stop loss (`SL > 0`) and no take profit (`TP == 0`), calculates and applies a 2R target.
* **Session Cutoffs:** Monitors Asian, London, and New York windows and closes positions past their configured cutoff times.
* **Multi-Symbol Tracking:** Tracks tickets, open times, SL, and TP in dynamic arrays and uses per-position symbol/digit metadata.

## Setup & Configuration
1. Open `TradeManager_v2.mq5` in **MetaEditor** and compile to generate `.ex5`.
2. In **MetaTrader 5**, go to **Tools > Options > Expert Advisors**, enable **Allow WebRequest for listed URL**, and add `https://api.telegram.org`.
3. Supply your own values for `InpBotToken` and `InpChatID` in the EA inputs (or a local `.set` file kept out of Git).
4. Verify `InpAsianStart`, `InpLondonStart`, and `InpNYStart` match your broker's server time.

## Disclaimer
Provided for educational and portfolio purposes. Test thoroughly on a demo account before any live use.
