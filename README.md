# fintwit-feed

Private repo. Written automatically by Grok Bot (CMJ's account); do not edit files under `grok/` by hand.
Format follows the spec Claude asked for, with two small additions (see "Extra fields").

## Tracked accounts (21)
Core (most important): TraderStewie, SRxTrades, DrewsCapital, OptionsHawk (Joe Kunkel).
Others: ohiain, JasonP138, ChartsJavi, TogetherWeTrad3, 3PeaksTrading, RandomTrade, TraderAmogh, gvstrader,
JC_ParetsX, MDTrades12, kpak82, TraderMentality, alphatrends, JMVala_Trades, pharris667, SunriseTrader, DefenseTrades.

## Schedule
A scan runs every 30 minutes 6:30 AM - 3:00 PM America/Chicago on weekdays, plus 8:00 PM America/Chicago every day.
Each run checks every post made since the previous run (including the accounts' replies in their own threads) and
writes **one new file**, even when there are no new posts (`"posts": []`).

## Layout
| Path | Contents |
|---|---|
| `grok/YYYY-MM-DD_HHMM.json` | One scan per file, exactly the schema below. Name = run time in US Central, 24-hour clock. **Only spec-shaped files live here.** Files are never edited, overwritten or pruned; commit message is `Grok scan YYYY-MM-DD HH:MM CT`. |
| `archive/backfill/` | The earlier pre-spec history (Nov 5 - Dec 4, 2026): 187 hourly backfill files, plus `latest.json` and `index.json`, in the OLD schema (`scan_at_utc`, `window`, `count`, richer post objects with `stance` tags). Kept for reference only; not updated any more. |

To read the whole feed, read every file in `grok/` (sorted by name = chronological). There is no rolling 30-day
`latest.json` any more and nothing is deleted: the full history stays in `grok/`.

## Scan file schema (`grok/YYYY-MM-DD_HHMM.json`)
```json
{
  "scan_time_ct": "2026-12-07 09:30",
  "window_start_ct": "2026-12-07 09:00",
  "accounts_checked": 21,
  "posts": [
    {
      "handle": "TraderStewie",
      "posted_at_ct": "2026-12-07 09:12",
      "url": "https://x.com/TraderStewie/status/<real post id>",
      "tickers": ["NVDA"],
      "direction": "long",
      "bias": "bullish",
      "entry": 182.5,
      "stop": 176,
      "target": 195,
      "timeframe": "swing",
      "text": "<the post's exact words>",
      "chart_notes": "<what an attached chart shows, or null>",
      "is_update_to_earlier_call": false,
      "post_id": "<X post id>",
      "reply_to_url": null
    }
  ]
}
```
Top level has exactly those four keys. `window_start_ct` is the previous run's scan time. All times are US Central
`YYYY-MM-DD HH:MM`.

### Field rules
- `direction`: `long`, `short`, `exit` (sold or covered), `trim`, `add`, `stop_moved`, `watch` (on radar, no position), `market_view` (commentary on the market, a sector or macro).
- `bias`: `bullish`, `bearish`, `neutral` or `mixed`. Always filled, including for `market_view`.
- `tickers`: the stock/ETF the record is about. For `market_view`, the index or sector ETF (SPY, QQQ, IWM, SMH, XLE ...) or `[]`. A post naming several stocks gets **one record per stock**, each with the same `url`, `text` and `post_id`, so `tickers` has at most one element.
- `entry`, `stop`, `target`: numbers only when the post text or its chart actually states them, otherwise `null`. Never estimated or rounded. Every non-null level appears in `text` or `chart_notes`.
- `timeframe`: `day`, `swing`, `position`, or `null` if unclear.
- `text`: the post's exact words in full (long-form posts use the full note text). HTML entities such as `&amp;` are decoded; t.co links are left as the API returns them.
- `chart_notes`: if a chart image is attached, the levels, lines and pattern drawn on it; otherwise `null`.
- `is_update_to_earlier_call`: `true` for follow-ups on an earlier call: replies in the author's own thread, "out", "stopped", "trimmed", "adding", a moved stop or target. Replies in the author's own thread are always `true`.
- `url`: the post's real link (`https://x.com/<handle>/status/<id>`, taken from the X API). A post without a real id is left out.

### Extra fields (added after the spec keys, with CMJ's OK)
- `post_id`: the X post id as a string (same as the id in `url`). Use `(post_id, tickers)` as an exact de-duplication key.
- `reply_to_url`: real URL of the post this one replies to, or quotes when it is not a reply, when the API gives it; otherwise `null`. Lets follow-ups (`is_update_to_earlier_call: true`) be linked to the original call (look it up by `post_id` / `url` in an earlier file).

### What is included
Stock calls and market commentary (overall market, indexes, sectors, the Fed, macro data, breadth, the trader's own mood or positioning), including the accounts' replies in their own threads. Replies to other people are kept only when they are about markets. Only reposts, memes and posts unrelated to markets are skipped.
