# India Trading Desk

An intraday trading assistant for Indian markets (NSE/BSE stocks, Sensex and Nifty 50 options) that works in English or Hinglish. It scans the market, finds setups, sizes positions under a fixed risk rule, reads option chains and keeps a trade journal.

**Signal-only: this plugin never places, modifies or cancels orders.** Every signal is AI-generated for your own decision. It is not investment advice, and you place and are responsible for every order yourself. Trading in equities and derivatives carries a real risk of loss.

## Skills

| Skill | Say something like | What it does |
|---|---|---|
| morning-scan | "morning scan karo", "pre-market checklist" | 4-step pre-market checklist (NASDAQ/Dow, India VIX, advances/declines, GIFT Nifty), Sensex 30 scan, news check on every finalist |
| gap-up-hunter | "gap up wala trade dhundo", "any good intraday setup?" | Opening gap-up/gap-down hunt, then opening-range breakout, VWAP pullback and 52-week-high setups through the day |
| trade-check | "ye trade lun?", "what quantity for this trade?" | Checks a planned trade against the rules and sizes it at 1% risk → TAKE / WAIT / SKIP |
| index-options | "Sensex option chain", "Nifty mein kaunsa strike" | Sensex + Nifty 50 option chains: PCR, OI support/resistance, max pain, Greeks; picks the better strike and lot count (option buying only) |
| trade-journal | "trade log karo", "weekly review" | CSV trade journal with daily and weekly stats, win rate, expectancy and mistake costs |

## Example prompts

1. "Morning scan karo" - runs the full pre-market checklist and returns the top 5 Sensex 30 setups with trigger, stop loss, target and news.
2. "Tata Steel long at 152, SL 150.8, target 154.4 - ye trade lun?" - returns a TAKE / WAIT / SKIP verdict with exact quantity and rupee risk.
3. "Sensex aur Nifty dono ka option chain dekho, kaunsa behtar hai?" - compares both chains and suggests one strike with entry, SL, target and lots, or WAIT.
4. "Aaj ka trade log karo: Reliance long 1250 exit 1262 qty 80 SL 1243" - adds the row to the journal and shows the day's running P&L.

## Default rules (you can change them)

Capital ₹1,00,000 · risk 1% (₹1,000) per trade · daily max loss ₹2,000 · max 3 trades a day · reward:risk at least 1.5 · no new entries after 14:30 IST · intraday (MIS) positions out by 15:15 IST · options buying only. Tell Claude your own capital and risk % and it scales every figure. Full list: `skills/trade-check/references/rules.md`.

## Requirements

- The **INDmoney** connector connected in Claude, for live quotes, candles, option chains, Greeks, market movers and stock news.
- Web search turned on, for global markets, GIFT Nifty, index constituents and news.

## What it reads, sends and stores

- It reads market data through the INDmoney connector and public web pages through Claude's web search. It sends no data to any other service and contains no scripts, hooks or MCP servers of its own.
- The trade journal (`trade-journal.csv`) is kept only where you choose: a folder on your computer that you connect, or the conversation's working files, which are sent back to you. Nothing is uploaded anywhere else.
- It does not read Claude's memory or chat history.

## Running scans through the day

Plugins don't run by themselves. For repeated intraday scans, ask Claude to create a scheduled task (for example hourly from 10:00 to 14:00 IST on weekdays) that runs the gap-up-hunter skill. Claude asks before creating it.

## Troubleshooting

- "No data" or tool errors: check that the INDmoney connector is connected and signed in.
- Stale constituents or expiry: the skills look these up live each time; if a lookup fails they say they are using a fallback.
- Outside market hours, live candles are empty; the scans then use the previous session.

## Support

Open an issue at https://github.com/vickychauhan905354-netizen/india-trading-des/issues

## License

MIT - see `LICENSE`.
