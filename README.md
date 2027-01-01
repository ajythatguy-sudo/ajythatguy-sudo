![Ash “AJ” Yaw · Full-Stack Software Engineer](https://raw.githubusercontent.com/ajythatguy-sudo/ajythatguy-sudo/main/assets/profile.svg)

**Los Angeles area** · [Connect on LinkedIn](https://www.linkedin.com/in/ashyaw/) · [Try a live demo](#browser-demos)

I’m a software engineer and futures trader. I build trading platforms, payment systems and video editing tools.

I led engineering on a futures evaluation platform, where I designed payout retries to prevent duplicate transfers. I also shipped a desktop trading app for Windows and macOS with React, TypeScript and Electron. To investigate position mismatches, I built a tool that replays broker events offline.

## Featured projects

### [Open Options Platform](https://github.com/ajythatguy-sudo/open-options-platform)

`TypeScript` `Python` `SQLite`

I built a white-label options simulator that prices multi-leg trades and checks buying power before each fill. Each workspace has its own branding, risk limits and positions.

**What if the same order arrives twice?** The [concurrency test](https://github.com/ajythatguy-sudo/open-options-platform/blob/main/backend/test_desk.py#L65-L68) submits the same order 12 times across five workers. The ledger records one position.

[Run the simulator](https://github.com/ajythatguy-sudo/open-options-platform#launch) · [Order ledger](https://github.com/ajythatguy-sudo/open-options-platform/blob/main/backend/app/ledger.py#L43-L69) · [Margin calculator](https://github.com/ajythatguy-sudo/open-options-platform/blob/main/backend/app/services/margin/calculator.py)

### [AI Clip Engine](https://github.com/ajythatguy-sudo/ai-clip-engine)

`Python` `FFmpeg` `faster-whisper`

This pipeline finds highlights in long recordings and exports vertical clips with timed subtitles. It can transcribe audio locally or use an existing transcript.

**What if the model invents a quote?** The engine checks each proposed opening against the transcript before cutting video. In the [validation test](https://github.com/ajythatguy-sudo/ai-clip-engine/blob/main/test_engine.py#L36-L41), it accepts two suggestions and rejects a third because the speaker never said the opening line.

[Run the offline demo](https://github.com/ajythatguy-sudo/ai-clip-engine#run-the-demo) · [Transcript validator](https://github.com/ajythatguy-sudo/ai-clip-engine/blob/main/scoring.py#L332-L400) · [Video renderer](https://github.com/ajythatguy-sudo/ai-clip-engine/blob/main/engine.py#L133-L149)

## Browser demos

Each demo runs with simulated data. No sign-in required.

| Open a demo | What to try | Code |
| --- | --- | --- |
| [Kiteframe](https://ajythatguy-sudo.github.io/white-label-trading-desk/) | Buy four more contracts, advance four minutes and check which risk rule locked the account. | [Order engine](https://github.com/ajythatguy-sudo/white-label-trading-desk/blob/main/engine.mjs) |
| [WhiteCharts](https://ajythatguy-sudo.github.io/whitecharts/) | Place a paper order, then switch symbols. The ticket resets and the original position stays open. | [Order tests](https://github.com/ajythatguy-sudo/whitecharts/blob/main/engine.test.js) |
| [Risk limits](https://ajythatguy-sudo.github.io/risk-limit-reconnect/) | Disconnect, change the position and reconnect. Compare the saved limit with the one the app enforces. | [Playwright tests](https://github.com/ajythatguy-sudo/risk-limit-reconnect/blob/main/limits.spec.ts) |

## Earlier work

[Baskin](https://github.com/ajythatguy-sudo/fs-monterey) was my team’s 2023 senior project at UC Santa Cruz. I worked on the marketplace’s Next.js interface, GraphQL services and PostgreSQL data layer.
