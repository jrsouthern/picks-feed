# Picks Feed

Daily sports picks, machine-readable. Updated every morning Central Time
(weekdays ~9:35–9:45 AM CT, weekends ~8:35–8:45 AM CT), with intraday
adds shortly after 2 PM / 5 PM CT when a near-miss triggers.

**Feed URL (poll this):**
https://raw.githubusercontent.com/jrsouthern/picks-feed/main/picks.json

## How to mirror
- Poll `picks.json` every 5 minutes from 9:30–10:00 AM CT (8:30–9:00 AM
  weekends). When `date` is today and `bets` is non-empty, place them.
- Stakes are `stake_pct` = % of balance. Apply to your current balance
  (starting $50) so accounts stay aligned. Minimum stake $1 if required.
- `min_acceptable_odds` is the guardrail: if the line moved worse than
  that, skip the bet. Never chase a worse price.
- `near_misses`: place only if `trigger_odds` (or better) is available
  when you check, at the given `stake_pct`. Otherwise do nothing.
- `adds`: intraday bets placed after the morning set; same rules.
- Record/P&L in the feed is the source account's, for reference.
- Never deposit or withdraw based on this feed; that's the owner's call.
