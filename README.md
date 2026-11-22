# Risk Tool

Built for the Palantir design team, Lens B (make it click), by Boris Nala.

The Global Risk Portal, rebuilt for a phone. A risk manager away from the desk sees who moved overnight, decides
pending withdrawals, checks a client in Client 360 and reads alerts, with one thumb.

Live at https://lab.borisnala.com/risktool-prototype/. It works best added to the Home Screen, where it opens full
screen without the browser bars. On a computer it shows inside a phone frame, with a QR code to open it on a phone.

All data is demonstration data. No real client, group or value.

## Screens
- **Morning Digest**: the profit change since the last snapshot, the largest moves, algorithm catches.
- **Risk Management**: Top 10, Watchlist, Open Lots, Growth, Catches, News, Risk Analysis, CRA and Promotion.
- **Liquidity Management**: CLTL, PG Markups, Manual Level, Group Spread, Book View.
- **WD Approvals** and **WD Check**: pending withdrawals with the reasons they were flagged.
- **Client 360**: one client's P&L, trading, risk and account, in client or broker view.
- **Notifications**, behind the bell.

## Run it
```
npm install
npm run dev        # http://localhost:3000
npm run check      # lint, typecheck, build
```
`npm run build` writes static files to `out/`.

## Code map
`bash scripts/map.sh` builds a graphify map of the code (also runs when a Claude Code session starts).
Then `graphify explain "ClientView"` shows where a component is and what it uses.

## Credits
Started from [ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) (MIT).
