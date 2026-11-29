# Provenance: Missouri 2026 Regular Session

This repo is the archive of one finished legislative session: **Missouri 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-07 to 2026-05-15). It holds only that session's folder:

    country:us/state:mo/sessions/2026/

| | |
|---|---|
| Bills | 3,208: 3,161 from the source commit below + 47 from the July 2026 archive |
| Files | 16,669 |
| Bills with roll-call votes | 647 |
| OpenStates' count when copied | 3,177 (API 2026-11-28) |
| Added from the July 2026 archive | 47 bills OpenStates stopped returning mid-session, from [`govbot-history/mo-legislation`](https://github.com/govbot-history/mo-legislation/tree/a8881bd3528080bdbb84401892bb62427dafc312) @ `a8881bd3` (2026-07-15): HCSSS#2SB1233, HCSSSSCSSB1087, S36, SB1348, SB1390, SB1478, SCSSB1001, SCSSB1003, SCSSB1012, SCSSB1015, SCSSB1023, SCSSB1029, SCSSB1142, SCSSB1383, SCSSB1442, SCSSB1534, SCSSB1586, SCSSB1652, SCSSB836, SCSSB838, SCSSB905, SCSSB916, SCSSB944, SCSSB959, SCSSB970, SCSSB998, SCSSBs1410&853, SCSSBs907,1154&1272, SCSSBs971&906, SCSSJR111, SS#3SB1062, SS#3SB888, SSSB1000, SSSB1032, SSSB834, SSSB889, SSSB914, SSSB937, SSSB975, SSSCSSB878, SSSCSSB890, SSSCSSB903, SSSCSSB973, SSSCSSB974, SSSCSSBs1066&1088, SSSCSSBs835&1111, SSSCSSJR95 |
| Copied from | [`govbot-history/mo-legislation-data`](https://github.com/govbot-history/mo-legislation-data) (until 2026-11-27: `govbot-data/mo-legislation`) |
| Source commit | [`a88dfd433690d16423e7bbb6bb0850ae6c0af909`](https://github.com/govbot-history/mo-legislation-data/tree/a88dfd433690d16423e7bbb6bb0850ae6c0af909) (2026-11-25T17:56:31-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/mo-legislation-scraper`](https://github.com/govbot-history/mo-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/mo-legislation-data.git src
    git -C src checkout a88dfd433690d16423e7bbb6bb0850ae6c0af909
    diff -r src/country:us/state:mo/sessions/2026 country:us/state:mo/sessions/2026   # no output: identical; "Only in" lines for the 47 July-archive bills

**The 47 July-archive bills** were in the old one-file-per-entry layout. They were converted
the way every live repo was on 2026-11-25: `backfill_logs.py` replayed the raw scrapes in
`govbot-history/mo-legislation-scraper`, so **`first_seen` = the date of the first scrape that had the item**,
then `convert_logs.py` folded the old log files into `action_logs.jsonl` / `vote_event_logs.jsonl`.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
