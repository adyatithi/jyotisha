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
- **Fixes go upstream too**, where they apply to upstream's code.
- **Shraaddha tithis** have too many different rules and are not reliably computable with ease — so they are no longer computed here; the field stays on each day for writers to read.

Intro, user-guide, contribution guide, example calendars etc. may be found [here](https://jyotisham.github.io/jyotisha/).
