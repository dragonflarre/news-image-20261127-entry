# The Daily Compass — Friday 27 November 2026

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/c/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/dragonflarre/news-image-20261127-entry/rank.svg)](https://make.fun/c/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/dragonflarre/news-image-20261127-entry/reward.svg)](https://make.fun/c/news-image-20261127)

A one-page newspaper front page summing up the world's news of
Friday 27 November 2026, drawn fresh by `main.py` (Python + Pillow)
and written to `/output/entry.png`.

Lead story: the EU summit in Brussels ends with no deal on the
2028–2034 budget and no final decision on the €45bn Ukraine loan —
24 states back the loan, talks return in December.

Also inside: the Houthi strike on Aramco's Jazan refinery, Russia's
155-drone night over Ukraine, 10 killed in Gaza strikes, New
Zealand's hung parliament, plus Norse Atlantic, Karachi, Ebola in
Congo, Trump on Putin and the G20, and the US Army's first
"Dark Eagle" hypersonic battery.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program runs twice and writes identical bytes. If Pillow is
unavailable it falls back to the `entry.png` shipped in this repo,
which the same program drew.
