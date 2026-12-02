# Trading Rules (single source of truth)

All skills in this plugin follow these rules. The numbers below are defaults for ₹1,00,000 capital. If the user states a different capital or risk %, scale every rupee figure (risk per trade = capital × risk %, daily max loss = 2 × that) and use their numbers for the rest of the conversation.

| Rule | Value |
|---|---|
| Capital | ₹1,00,000 |
| Product | Intraday MIS (cash) + Sensex/Nifty options buying |
| Risk per trade | 1% = ₹1,000 |
| Daily max loss | ₹2,000 → stop for the day |
| Max trades per day | 3 |
| Min reward:risk | 1.5 (prefer 2+) |
| No entries before | 09:20 IST (let the opening spike settle), except a planned gap-up ORB trade after the first 5-min candle closes |
| No new entries after | 14:30 IST |
| MIS exit by | 15:15 IST |
| Options | Buy only (no naked selling). Avoid options with < 1 day to expiry after 13:00 on expiry day |
| Orders | Signal-only. The user places every order himself |

## Stop-loss placement
- Long: below the most recent 5-min swing low, or below the opening-range low for ORB trades, plus a small buffer (0.1%).
- Short: mirror image.
- If the logical SL is more than 1.2% away for a cash stock, size will be small - flag it.

## Things that make a setup SKIP
- Price already ran more than 1R past the planned entry.
- Results / major event for that stock today.
- Stock in upper/lower circuit or within 1% of the circuit limit.
- India VIX spiking > 10% intraday (whipsaw risk) - prefer WAIT.
- Bid-ask spread on an option wider than 1% of premium.
