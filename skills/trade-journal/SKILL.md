---
name: trade-journal
description: This skill should be used when the user wants to log a trade or review past trades, e.g. "trade log karo", "journal mein daal do", "aaj ka P&L", "is hafte ka review", "meri galtiyan batao", "win rate kya hai", "30 trades ka review". Keeps a running trade journal and produces daily/weekly reviews with stats and mistakes.
---

# Trade Journal & Review

Reply in the user's language (Hinglish if they write Hinglish). Honest review - point out rule breaks plainly, no sugar-coating.

## Where the journal lives

Use one journal file named `trade-journal.csv`.
1. If a folder on the user's computer is connected, keep it there (ask which folder once).
2. Otherwise keep it in the working directory and send the updated file back to the user after each change, so they always have the latest copy.
3. If a journal already exists, read it first - never overwrite past rows.

Columns (create the header if the file is new):
`date,time_in,time_out,instrument,setup,direction,entry,sl,target,qty,exit,pnl_rs,r_multiple,rules_followed,mistake,notes`

- `pnl_rs` = (exit - entry) × qty for longs, reversed for shorts.
- `r_multiple` = pnl_rs / planned risk (|entry - sl| × qty).
- `rules_followed` = yes/no; `mistake` = short tag (late-entry, sl-moved, revenge, oversize, no-sl, early-exit, none).

## Logging a trade

Ask only for the missing fields (entry, exit, qty, SL at minimum). Compute P&L and R. Confirm the row in one line, then show today's running total and whether the daily max loss (₹2,000) or 3-trade limit is now hit.

## Daily review ("aaj ka review")

Trades today, total P&L, wins/losses, rules followed %, the one biggest lesson.

## Weekly / sample review ("hafte ka review", "30 trades")

Calculate with code (not by hand):
- Total trades, win rate, average win, average loss, expectancy (avg R per trade), profit factor
- Max drawdown, longest losing streak
- Best and worst setup type (by expectancy)
- Time-of-day stats (which hour works best)
- Mistake frequency and the rupee cost of each mistake type
- Rules-followed trades vs rule-break trades P&L

Then give 3 concrete changes for next week. If fewer than 30 trades, remind once that the sample is too small for firm conclusions.

For a visual review, build a chart or dashboard from the CSV rather than describing numbers in prose.
