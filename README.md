# Ash “AJ” Yaw

I’m a software engineer and futures trader in the Los Angeles area. I build trading platforms, payment systems and the tools I use to test them.

## WhiteCharts · Options simulator

[**Open WhiteCharts**](https://ajythatguy-sudo.github.io/whitecharts/) · [Source](https://github.com/ajythatguy-sudo/whitecharts) · [Execution engine](https://github.com/ajythatguy-sudo/whitecharts/blob/main/engine.js) · [Tests](https://github.com/ajythatguy-sudo/whitecharts/blob/main/engine.test.js)

What should happen to an order ticket when you switch symbols? Select an ask in the options chain, place a paper order, then change markets. The ticket resets for the new instrument while the original position stays in the account.

I built this standalone demo with fictional prices and in-memory orders. Its tests cover stale quotes, partial closes and repeated close requests. No sign-in or market feed is needed.

## Kiteframe · Futures trading desk

[![Kiteframe · Open the interactive futures simulator](https://raw.githubusercontent.com/ajythatguy-sudo/white-label-trading-desk/main/preview.svg)](https://ajythatguy-sudo.github.io/white-label-trading-desk/)

[**Launch the desk**](https://ajythatguy-sudo.github.io/white-label-trading-desk/) · [Source](https://github.com/ajythatguy-sudo/white-label-trading-desk) · [Order engine](https://github.com/ajythatguy-sudo/white-label-trading-desk/blob/main/engine.mjs) · [Automated tests](https://github.com/ajythatguy-sudo/white-label-trading-desk/tree/main/tests)

**What happens when the market gaps through a trader’s loss limit?** I built a simulator so you can replay that exact moment. It tracks open lots, reserves capacity for working orders and records each risk decision. Three fictional workspaces share one engine, each with its own branding, limits and trading state.

Try buying four more contracts on the opening screen, then step forward four minutes. Open the event log to see the exit price and the rule that locked the account. All prices and accounts are synthetic.

## Testing a reconnect

**Which loss limit is active?**

[Try the interactive demo](https://ajythatguy-sudo.github.io/risk-limit-reconnect/) · [Read the Playwright tests](https://github.com/ajythatguy-sudo/risk-limit-reconnect/blob/main/limits.spec.ts) · [View the repository](https://github.com/ajythatguy-sudo/risk-limit-reconnect)

A trader saves a $1,000 limit while the strategy is still enforcing $650. Disconnect the app, change the position while it’s offline, then reconnect. Three TypeScript browser tests check what the trader sees and when it’s safe to apply the change. The demo uses synthetic data and runs without a trading account.

If an order partially fills and the app restarts, canceling the rest should still leave a stop protecting the contracts that filled. That’s one of the recovery cases I’ve tested with a simulated broker.

## Other engineering work

I shipped a Windows and macOS desktop app using React, TypeScript and Electron. I built an offline replay tool to compare broker events with open positions and trace discrepancies.

I also led engineering on a futures evaluation platform, where I designed payout retries to prevent duplicate transfers.

## Where I started

[Baskin · UC Santa Cruz senior project, 2023](https://github.com/ajythatguy-sudo/fs-monterey)

I wrote code and tests by hand across our team’s marketplace, from the Next.js interfaces and GraphQL services to the PostgreSQL data layer. The project is a snapshot of my work in college. The interactive demos above show how I approach testing today.

[LinkedIn](https://www.linkedin.com/in/ashyaw/)
