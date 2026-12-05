# NIGHTWIRE

A Solana memecoin launch-momentum bot I run in **paper-trading mode** on my own PC, against a live market feed. I think of it as an educated scalper: it scores new launches and only takes a paper trade when the safety guard passes.

This repository is documentation only. The running code stays on my machine, locked to paper mode — no keys, wallets, signing, or real orders.

I use Grok for planning and logic, and Google Antigravity for the coding. New ideas go in one at a time, with a pass/fail test written down first.

## How it is put together

~~~mermaid
flowchart TD
  Feed[Live launch feed] --> Radar[Radar]
  Radar --> Guard[Safety guard]
  Guard -->|block| Rec[Recorder]
  Guard -->|pass| Trigger[Entry trigger]
  Trigger --> Paper[Paper fills]
  Paper --> Trip[Tripwire]
  Paper --> Exits[Exits]
  Trip --> Exits
  Exits --> Rec
  Rec --> Dash[Local dashboard]
  Health[Heartbeat and kill switch] -.-> Trigger
~~~

A live feed of new launches hits the radar. The safety guard runs a checklist; a failed check, or data it cannot confirm, blocks the coin and logs the event. If the coin passes, an entry trigger can take a paper fill, with a short confirmation window. While a position is open, a tripwire watches for trouble such as a liquidity drain or a dev sell. The exit engine handles take-profit, trailing stops, a softer stop right after entry, and a max hold time. Every trade and skip is recorded. A local dashboard shows the book, guard verdicts, and health. A heartbeat checks that the feed and the book still look sane, and a daily loss limit plus a kill switch can stop new entries.

## The safety guard

Checks include FDV and liquidity floors, top-10 holder concentration, LP lock or burn status, the dev wallet, mint and freeze authority, honeypot and sell-tax flags, and a fail-closed rule when data is unavailable.

In a November 29, 2026 snapshot, the guard blocked **2,437 of 2,787** candidates. The most common reasons were FDV (1,481) and liquidity (1,251), then top-10 holders (209), LP (180), and the dev wallet (158). A coin can fail more than one check. The on-screen "Rugs Blocked" counter counts every guard block, not confirmed rugs. That is why I want a counterfactual log: so I can see which filters help, and which ones only cost winners.

## Roadmap

Planned, not built yet:

- Fold fake-volume / fake-crowd checks into the existing volume filter, then calibrate on recorder data: high transactions per trader, very small dollars per trade, traders far above holders, and lopsided buy/sell flow
- A counterfactual log that, for each blocked coin, checks price at 15 minutes, 1 hour, and 4 hours — did it rug, or run?
- A latency meter for checks and fills
- A clearer dashboard panel under the guard, longer recording history for replay, and further rug-pattern filters added one at a time

I am not publishing paper P&L here. The point of paper mode is to learn, not to advertise a track record.

## Links

- Profile: [github.com/NoizOnTrading](https://github.com/NoizOnTrading)
- X: [@TheOnlyNoiz](https://x.com/TheOnlyNoiz)
- YouTube: [NoizOnGaming](https://youtube.com/@noizongaming)
```
