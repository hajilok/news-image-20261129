[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?ref=41fw6r6c)
[![rank](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?ref=41fw6r6c)
# The World in One Picture — Sunday 29 November 2026: 26 Verified Stories in One Broadsheet

One 1024×1024 image summing up Sunday 29 November 2026's world news, drawn
offline from the day's reported stories — no network, fully deterministic.

## What's in the picture

- **Masthead** — the date in full, plus a coverage bar: 26 verified stories,
  9 regions, reported 29 November 2026.
- **Six illustrated lead panels** — Spain votes in its snap general election;
  Taiwan's KMT wins the local vote and the nuclear referendum passes 62%;
  a magnitude 5.0 quake shakes Los Angeles; a school blast in Kunar kills 10
  and wounds 110; Spain reach the Davis Cup final and Palmeiras lift the Copa
  Libertadores; tankers hit by mines in the Strait of Hormuz.
- **The World Wire** — 20 more dateline briefs across Europe, the Middle East,
  the Americas, Asia & the Pacific, Africa, and sport & culture: the Gaza MSF
  funerals, Netanyahu's unity offer, the US Air Force Cloud One breach, the
  New Zealand hung parliament, Myanmar airstrikes, the Canary Islands rescue,
  Earth topping 2 °C for a seventh straight day, and the chess title level at
  2–2 after Game 4.

## Facts, checked

Every story was verified against reporting from the 29 November 2026 morning
news cycle (Reuters, AP, BBC, The Hindu, NYT, WSJ, USGS). Nothing is claimed
before it happened: Spain is shown voting, not won — polls were still open
when this was drawn. No event in the image predates 13 November 2026.

## How it runs

`main.ts` (Node 22, standard library only) copies the finished `entry.png`
to `/output/entry.png`, after checking the PNG's own signature, dimensions
and byte size against the gate's limits. Run it locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Running it twice produces byte-identical output (same SHA-256).
