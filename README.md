# KBO English

A Bluesky bot posting English-language KBO League (Korean baseball) updates.

Posts to [@kbo-english.bsky.social](https://bsky.app/profile/kbo-english.bsky.social).

> **Paused since 3 November 2026.** Naver Sports' API, the bot's main source,
> stopped answering it on 27 October, so every scheduled job is switched off. The
> rest of this file describes how the bot runs when it is on.

## Post types

- schedule — a pre-game thread: tonight's matchups and start times (KST), with
  the probable starting pitchers threaded underneath (morning).
- live — one box score per game, as soon as it goes final, each club's season
  record (W-L, as it stood after that game) after its name. Held for up to 45
  minutes for KBO to publish the crowd figure, then posted without it.
- results — a nightly final-scores digest, each club's season record after its
  name, with a compact box score threaded per game, once every game on the
  slate is final.
- standings — a daily rank / W-L / games-back table, held until the night's
  results digest has gone out so the scores always lead the table.
- leaders — a weekly season-leaders thread, top 5 in each core hitting and
  pitching stat (Mondays, a league off-day).

Data comes from Naver Sports' public JSON API and the KBO English site. Team
names use a stable 2-letter code; pitcher and leader names are romanized from the
KBO English pages and cached in kbo_roster.json. Dedup is by (mode, date) in
kbo_history.json, so each card posts at most once per day.

## During the postseason

Playoff games arrive in the same Naver feed as the regular season, told apart
only by their roundCode (kbo_ps_wd, _sp, _po and _ks for the Wild Card,
Semi-Playoff, Playoff and Korean Series). The bot handles them like this:

- Postseason field: once, the morning after the regular season's last game, the
  schedule run posts a card of the top five, their records and the round each
  enters (1st to the Korean Series, 2nd to the Playoff, 3rd to the
  Semi-Playoff, 4th and 5th to the Wild Card). The feed decides when the season
  is over, not a fixed date. If the KBO standings table is not yet populated
  that morning, the evening standings polls carry it instead.
- schedule, live and results post playoff games as usual, but the cards are
  titled with the round (on the starters card too) and carry the game number
  and series state under the date, e.g. "Game 2 · LG leads series 2-0". The
  alt text adds the same as a sentence.
- The series score is worked out from the previous finished game of the
  series. In the Wild Card the 4th seed hosts and starts a win up, so a decided
  Wild Card reads "Samsung advances" with no score rather than crediting the
  head start as a game played.
- The game that clinches the Korean Series is titled "Korean Series Champions".
- standings and leaders do not post on playoff-only nights or weeks: a playoff
  game moves neither the table nor the season leaderboards, so the final
  regular-season table is not reposted after every playoff game.

## When it posts

The launchd plists in ~/Library/LaunchAgents are the authority; this is the
shape of them. The three polling modes share a run lock, so they are spaced five
minutes apart and never queue behind each other:

    live       15:00 - 01:00, every 15 minutes, on the hour
    results    15:05 - 01:05, every 15 minutes, at :05 past
    standings  15:10 - 01:10, every 15 minutes, at :10 past

The window opens at 15:00 because the earliest start seen this season is 13:00
(March) and a fast game runs about two and a half hours; it closes at 01:00 for
extra innings. A poll past midnight looks back a day, since a night's games
belong to the date they started on, and stops once that night's roundup has
gone out.

schedule and leaders each fire once a day (11:00 daily, 11:30 Mondays), with no
poll to catch a held post the way the three above do. Since 2 September 2026 a
failed card render holds the whole post rather than degrading it to plain text
(see the note above build_card() in kbo_post.py), so each of those two now
carries a second fire 30 minutes later — 11:30 and Monday 12:00 — that is a
no-op if the first one already posted (kbo_history.json's (mode, date) key is
already set) and only does anything if it was held. One retry, not a poll: a
card render that fails twice in half an hour is treated as the same run, not
chased further.

## Scripts

- kbo_post.py <mode> — post one card; mode is schedule, results, standings or
  leaders.
- kbo_card.py — renders each post type as a monospace "ink on cream" PNG card.
  Headless Chrome does the type/image layout, Pillow crops the result to
  content. Not run standalone — imported by kbo_post.py and kbo_card_data.py.
  Needs a local Chrome/Chromium: `find_chrome()` checks the `KBO_CHROME` env
  var, then `google-chrome`/`chromium`/etc on PATH, then the standard macOS
  app paths, in that order.
- kbo_card_data.py — the adapter layer between live Naver/KBO data and
  kbo_card's plain-dict inputs, and the source of each card's alt text. Run
  directly to preview a real day's cards without posting:
  `python3 kbo_card_data.py 2026-07-18 [TEAM]`.
- kbo_lock.py — an exclusive per-run flock so overlapping scheduled runs
  (live/standings/results/leaders/roster-build) can't race on
  kbo_history.json. A run that can't take the lock inside its budget exits
  without posting rather than queueing.
- net_guard.py — gates a run on the machine actually having a working
  network path before it starts, so a Wi-Fi-associated-but-routeless machine
  fails fast with one log line rather than a traceback partway through.
- kbo_roster_build.py — refresh kbo_roster.json, the pcode-to-English-name table.
- api_call_log.py — copied byte-identical from `~/Scripts` (same pattern as
  net_guard.py). Installed in kbo_post.py's `__main__` block, it wraps
  `subprocess.run` (curl), `requests.Session.request` and `httpx.Client.request`
  (atproto's own HTTP client) so every outbound call this bot makes — Naver/KBO
  fetches and its own Bluesky posts alike — is logged with its target host to
  the shared `~/Scripts/api_calls.jsonl`.
- test_kbo_post.py — guards the posting order, the midnight look-back and the
  bounded attendance wait. Stdlib only; run with python3 -m unittest.
- test_api_call_log.py — covers api_call_log.py's three install paths and its
  fail-open logging. Stdlib only.

## Setup

    pip install -r requirements.txt

    # Bluesky app password in the macOS Keychain:
    security add-generic-password -a "kbo-english.bsky.social" -s "kbobot-bluesky" -w

Card rendering (kbo_card.py) also needs a local Chrome or Chromium install —
see "Scripts" below for how it's located.

## Usage

    python3 kbo_post.py schedule            # or results / standings / leaders
    python3 kbo_post.py results --dry-run
    python3 kbo_roster_build.py             # refresh the roster name cache

## Notes

- kbo_history.json, kbo_results_history.json and kbo_roster.json are gitignored
  (rebuildable state/cache). The Bluesky credential lives in the macOS Keychain.
- No API keys: every data source is public and unauthenticated.
- api_call_log.py assumes a `~/Scripts` directory exists on the host machine
  (it writes to `~/Scripts/api_calls.jsonl`) — a dependency shared with the
  sibling bot repos it was copied from, not specific to this one.

## License

MIT — see [LICENSE](LICENSE).
