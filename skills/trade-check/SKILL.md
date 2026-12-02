---
name: trade-check
description: This skill should be used when the user wants to check a planned intraday trade against their rules, size a position, or asks "ye trade lun?", "quantity kitni", "position size", "stop loss kahan", "should I take this trade", "risk check". Applies a fixed 1% risk rule (₹1,000 on ₹1 lakh) and returns a clear TAKE / WAIT / SKIP verdict with quantity.
---

# Trade Check & Position Sizing

Check a planned trade against the user's rules and calculate quantity. Reply in the user's language (Hinglish if they write Hinglish). Never place, modify or suggest placing an order through any tool - the user places every order themselves. In the first reply of a conversation, add one short line: these are AI-generated signals for the user's own decision, not investment advice, and the user is responsible for every order. Do not repeat it on every later reply.

## The rules (defaults - the user can change them)

If the user has not said their capital, use the defaults and mention once that they can give their own capital and risk %; then scale all rupee figures as `references/rules.md` describes.

Read `references/rules.md` for the full rule set. Core numbers:

- Capital: ₹1,00,000 (intraday, MIS)
- Risk per trade: 1% = ₹1,000 maximum loss if stop loss hits
- Daily max loss: ₹2,000 (2 losing trades) - stop trading for the day after this
- Max trades per day: 3
- Minimum reward:risk = 1.5 (prefer 2)
- No new entries after 14:30 IST; all MIS positions out by 15:15 IST
- Every trade must have a stop loss decided BEFORE entry

## Workflow

1. **Collect inputs.** Need: instrument, direction (long/short), entry, stop loss, target. If only the instrument is given, propose entry/SL/target from the chart (step 3) and label them as proposals.
2. **Resolve the instrument** with `lookup_ind_keys` (use `IN_STOCKS_FNO` for options/futures). Never guess an ind_key.
3. **Get live context.** Call `get_indian_stocks_details` (add `news` segment) and `get_indian_stocks_ohlc` with `5minute` / `1d`. Note LTP, day high/low, VWAP proxy (average of typical price over the session), and whether price has already moved past the entry.
4. **Size the position.**
   - Cash stock: `qty = floor(1000 / |entry - SL|)`. Then check `qty × entry` fits within MIS buying power (assume 5x leverage → ₹5,00,000 exposure max unless the user says otherwise). If it does not fit, reduce qty to fit and report the actual rupee risk.
   - Options: risk per lot = `|premium entry - premium SL| × lot size` (lot size from `segment_meta_data`). `lots = floor(1000 / risk per lot)`. If even 1 lot risks more than ₹1,000, verdict is SKIP or suggest a tighter SL / cheaper strike.
   - Always round DOWN.
5. **Check every rule** and the setup quality:
   - R:R ≥ 1.5?
   - SL at a logical level (below swing low / above swing high / beyond VWAP), not an arbitrary %?
   - Time window OK?
   - Daily loss / trade-count limits not already hit (ask if unknown, or read today's journal if available)?
   - Any big news in the last 24h that makes the move unpredictable (results, block deal, regulatory action)?
   - Spread / liquidity OK (for options check bid-ask from the option chain)?
6. **Give the verdict** in this exact shape:

```
VERDICT: TAKE / WAIT / SKIP
Instrument: ...   Direction: ...
Entry: ₹...   SL: ₹...   Target: ₹...   R:R = ...
Quantity: ... shares / ... lots   → Risk ₹...   Reward ₹...
Capital used: ₹...
Rules: ✅ / ❌ list (one line each)
Reason (2-3 lines Hinglish)
WAIT hai to: kis level / kis condition par entry valid hogi
```

7. Offer to log it in the journal (trade-journal skill) once the user confirms they took it.

## Never
- Never raise risk above 1% because a setup "looks strong".
- Never move a stop loss further away to make quantity bigger.
- Never say a trade is guaranteed or "pakka".
