JyotiSha tools and data
=======================
[![PyPI version](https://badge.fury.io/py/jyotisha.svg)](https://badge.fury.io/py/jyotisha)
[![Documentation Status](https://readthedocs.org/projects/jyotisha/badge/?version=latest)](https://jyotisha.readthedocs.io/en/latest/?badge=latest)
[![Actions Status](https://github.com/jyotisham/jyotisha/workflows/Python%20package/badge.svg)](https://github.com/jyotisham/jyotisha/actions)


## This branch: Python and the Swiss Ephemeris (adyatithi)

`adyatithi/jyotisha` is a fork of [jyotisham/jyotisha](https://github.com/jyotisham/jyotisha). Its
default branch, `swisseph`, keeps jyotisha in Python on the Swiss Ephemeris
([pyswisseph](https://github.com/astrorigin/pyswisseph)), as it was before upstream moved to astropy
(c2a1317) and began delegating to the Rust [jyotishar](https://github.com/jyotisham/jyotishar).
It starts from upstream 22818ab, the last commit before that move, and computes the
[Adyatithi panchaanga](https://adyatithi.github.io/) from adyatithi's festival rules (the `content`
branch of jyotisham/adyatithi).

- **License: GNU AGPL v3** (`LICENSE.txt`). The Swiss Ephemeris and pyswisseph are AGPL, so a work
  built on them is too (jyotisham/jyotisha#218). Upstream's code is MIT; its notice is kept in
  `LICENSE-MIT.txt`.
- **Upstream takes what it wants.** jyotisha and jyotishar can pull in any change made here from
  time to time; this branch does not send them feature PRs. Each change is kept small and listed
  below so it is easy to find and port.
- **Shraaddha tithis** have too many different rules and are not reliably computable with ease — so they are no longer computed here; the field stays on each day for writers to read.

### What goes where
- **Festival data** (what is observed and when, names, descriptions, shlokas, references, the
  shared description templates, a procedure's parameters) belongs in
  [jyotisham/adyatithi](https://github.com/jyotisham/adyatithi), branch `content`, which every
  reader shares: upstream jyotisha, jyotishar, the Hugo site and this branch. Data must stay
  readable by all of them, so a rule that needs code only this branch has waits until upstream
  agrees.
- **Computation** (the ephemeris, procedures, how festivals are assigned, reading the rules) belongs
  here.
- **One caller's own needs** (such as shraaddha tithis) stay with that caller, which passes them in
  through `Panchaanga.update_festival_details(extra_assigners=...)`.

### Changes from upstream 22818ab

| Commit | Change | Why | Upstream |
|---|---|---|---|
| `d3871af` | Composite festivals keep each verse on its own line when the rules come from Markdown | Verses ran together after adyatithi moved to Markdown | jyotisham/jyotisha#219 |
| `4e66074` | AGPL v3 licence (`LICENSE.txt`); the MIT notice moves to `LICENSE-MIT.txt` | The Swiss Ephemeris and pyswisseph are AGPL (jyotisham/jyotisha#218) | — (this branch only) |
| `91984a9` | A cached year that has to be recomputed keeps the next year's first day | Otherwise the recomputed year lost its last day (365 days for Kali 5130) | jyotisham/jyotisha#220 |
| `86c678f` | Maudhya is east or west by the graha's elongation from the Sun | The old code read rise/set times as an azimuth and always said prāk | jyotisham/jyotisha#221 |
| `ddd5373` | Shraaddha tithis no longer computed; `update_festival_details` takes `extra_assigners` | Too many differing rules; callers can add their own day-level computations at the same point in the pipeline | — (this branch only) |
| `0f06456` | Anadhyāya on both days that follow a two-day straddle | Only the first following day got it (Chennai, 2029-03-15 but not 03-16) | jyotisham/jyotisha#222 |

Keep this table current: add a row for each new change.

Intro, user-guide, contribution guide, example calendars etc. may be found [here](https://jyotisham.github.io/jyotisha/).
