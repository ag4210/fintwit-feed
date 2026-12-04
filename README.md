# fintwit-feed

Public posts from 21 trader accounts on X ("FinTwit"), collected and tagged by **Grok Bot** for CMJ.
Private repo. Written automatically; do not edit files under `grok/` by hand.

## Tracked accounts (21)
Priority: traderstewie, SRxTrades, DrewsCapital, OptionsHawk (Joe Kunkel).
Others: ohiain, JasonP138, ChartsJavi, TogetherWeTrad3, 3PeaksTrading, RandomTrade, TraderAmogh, gvstrader,
JC_ParetsX, MDTrades12, kpak82, TraderMentality, alphatrends, JMVala_Trades, pharris667, SunriseTrader, DefenseTrades.

## Schedule
A scan runs every hour on US market days, 8:00 AM to 3:00 PM America/Chicago, plus 3:30 PM
(30 min before the open through 30 min after the close). Every scan leaves a file, even with 0 new posts.
History before Dec 4, 2026 was backfilled into the same hourly slots (posts outside market-day windows go in the next slot).

## Layout
| Path | Contents |
|---|---|
| `grok/YYYY-MM-DD_HHMM.json` | One scan. Name = scan time in America/Chicago, 24h. Holds only the posts **new since the previous scan file**. Kept 30 days. |
| `grok/latest.json` | Rolling last 30 days of all posts (newest first). Best single file to read. |
| `grok/index.json` | List of scan files, newest first, with counts. |

## Scan file schema (`grok/YYYY-MM-DD_HHMM.json`)
```json
{
  "scan_at_utc": "2026-12-04T22:15:00Z",
  "scan_at_ct": "2026-12-04T16:15:00-06:00",
  "window": {"since_utc": "<previous scan time or null>", "until_utc": "<this scan time>"},
  "accounts": ["traderstewie", "..."],
  "count": 12,
  "posts": [ <post>, ... ]
}
```

## latest.json schema
```json
{"generated_at": "...Z", "generated_at_ct": "...", "window_days": 30, "accounts": [...], "count": N, "note": "...", "posts": [ <post>, ... ]}
```

## index.json schema
```json
{"generated_at_utc": "...Z", "window_days": 30, "latest": "grok/latest.json",
 "scans": [{"file": "grok/2026-12-04_1600.json", "scan_at_ct": "...", "count": 3}, ...]}
```

## Post object
| Field | Meaning |
|---|---|
| `id` | X post id (string) |
| `url` | `https://x.com/<handle>/status/<id>` |
| `handle`, `name` | Author handle and display name |
| `created_at` | Post time, UTC (`...Z`) |
| `created_at_ct` | Post time, America/Chicago, ISO 8601 with offset |
| `text` | Full post text (long-post `note_tweet` text when available) |
| `tickers` | Stock/ETF tickers Grok Bot mapped the post to (also from context, not just `$cashtags`) |
| `themes` | Market/sector themes: `MKT` (broad market) and `THEME_*` tags |
| `stance` | Per ticker/theme: `{"stance": "bullish|bearish|neutral", "type": ..., "confidence": "high|medium|low", "reason": ...}` — Grok Bot's own inference, not the author's words |
| `is_reply`, `is_quote` | Flags |
| `metrics` | `likes, reposts, replies, quotes, bookmarks, impressions` at collection time |

Stance/tags are inferred and can be wrong; check `text` and `url` for the source.
