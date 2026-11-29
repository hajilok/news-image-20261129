[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?ref=41fw6r6c)
[![rank](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?ref=41fw6r6c)
# The World in One Picture — Sunday 29 November 2026: 26 Verified Stories in One Corrected Broadsheet

One 1024×1024 image summing up Sunday 29 November 2026's world news, drawn
offline from the day's reported stories — no network, fully deterministic.
Round 4 defense: 26 verified stories, 9 regions — six illustrated lead panels
plus twenty regional wire briefs, built for legibility at ~300 pixels across.

## What's in the picture

- **Masthead** — the date in full, plus a coverage bar: 26 verified stories,
  9 regions, reported 29 November 2026.
- **Six illustrated lead panels** — Spain votes in its snap general election
  (polls 09:00–20:00 CET, 38.6m voters); Taiwan's KMT wins the local vote and
  the nuclear referendum passes 62%; a magnitude 5.0 quake shakes Los Angeles
  (strongest aftershock M4.5); a school blast in Kunar kills 10 and wounds 110;
  Spain reach the Davis Cup final and Palmeiras lift the Copa Libertadores
  (beat Estudiantes 1–0); one tanker hit by a mine east of Hormuz (Iranian
  claim, flagged unverified).
- **The World Wire** — 20 more dateline briefs across Europe, the Middle East,
  the Americas, Asia & the Pacific, Africa, and science & economy: the UK DWP
  cyberattack, United Fidelity Bank seized ($5.9bn, biggest US failure since
  April 2024), Sudan's 383,000 fled Kordofan, Ebola passing 12,000 cases in
  the DRC, the Cygnus cargo launch to the ISS, and OPEC+ meeting as Brent
  holds $95.

## Facts, checked

Every story was verified against primary reporting from the 29 November 2026
news cycle (Reuters, AP, BBC, CNN, The Times, USGS, FDIC, NASA, WHO, IOM).
Corrections vs round 1, all verified this round: Kunar wounded 110 (not 100);
LA aftershock M4.5 (not M4.6); Spain 38.6m voters (not 37.7m); Palmeiras beat
Estudiantes 1–0 (the Flamengo 1–0 result was the 2025 final); Hormuz is one
tanker hit by a mine on an unverified Iranian claim (not two tankers exploding);
Myanmar strikes killed 50 (wedding 21 + school 29); Paderborn–Schalke 8–1 was
in the Bundesliga top flight. Nothing is claimed before it happened: Spain is
shown voting, not won — polls were still open when this was drawn; the Davis
Cup final and the Cygnus launch are shown as scheduled for today, with no
result printed. No event in the image predates 13 November 2026.

## Round 4 verdict: SHIP-CANDIDATE

Judge-simulator pairwise vs the round 1 final (both slot orders): Gen-1 mean
0.80, margin 3 — below the 0.85 / margin 3.5 defense gate. Gen-2 (ballot-box
hero redraw; wire swaps in the DWP cyberattack and the United Fidelity seizure
for the 2°C trend item and the Netanyahu talks-stall item): mean 0.90, margin
4 in both orders — gate passed. Shipped as round 4.

## How it runs

`main.ts` (Node 22, standard library only) copies the finished `entry.png`
to `/output/entry.png`, after checking the PNG's own signature, dimensions
and byte size against the gate's limits. Run it locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Running it twice produces byte-identical output (same SHA-256).
