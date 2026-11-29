[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?ref=41fw6r6c)
[![rank](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/news-image-20261129/hajilok/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?ref=41fw6r6c)
# The World in One Picture — Sunday 29 November 2026: 30 Verified Stories in One Corrected Broadsheet

One 1024×1024 image summing up Sunday 29 November 2026's world news, drawn
offline from the day's reported stories — no network, fully deterministic.
Round 5 defense (NO-SHIP): 30 verified stories, 9 regions — six illustrated
lead panels plus twenty-four regional wire briefs, built for legibility at
~300 pixels across.

## What's in the picture

- **Masthead** — the date in full, plus a coverage bar: 30 verified stories,
  9 regions, reported 29 November 2026.
- **Six illustrated lead panels** — Spain votes in its snap general election
  (polls 09:00–20:00 CET, 38.6m voters, 350 seats, 176 to win); Taiwan's KMT
  wins the local vote and the nuclear referendum passes 62% (Yes 7.43m vs No
  4.56m, turnout 62.8%); a magnitude 5.0 quake shakes Los Angeles (9:30am Sat,
  strongest aftershock M4.5); a school blast in Kunar kills 10 and wounds 110;
  Myanmar airstrikes kill 70+ in days; Ukrainian drones sink the Russian
  warship Merkury off Benghazi.
- **The World Wire** — 24 more dateline briefs across Europe, the Middle East,
  the Americas, Asia & the Pacific, Africa, culture, and science & economy:
  the Swiss arms-export vote, the UK DWP cyberattack, Ukraine's 40-sites-in-
  50-days deep-strike campaign, COP31 ending with no fossil-fuel mention,
  United Fidelity Bank seized ($5.9bn, biggest US failure since April 2024),
  Sudan's 383,000 fled Kordofan, Ebola passing 12,000 cases in the DRC, Spain
  reaching the Davis Cup final (final vs Italy today) and Palmeiras lifting
  the Copa Libertadores (beat Estudiantes 1–0), Beach Boys co-founder Mike
  Love dying at 85, the Cygnus cargo launch to the ISS, and OPEC+ meeting as
  Brent holds $95.

## Facts, checked

Every story was verified against primary reporting from the 29 November 2026
news cycle (Reuters, AP, BBC, CNN, The Times, USGS, FDIC, NASA, WHO, IOM).
Corrections vs round 4, all verified this round: LA quake main shock 9:30am
Sat PT (not "Sat evening"); Myanmar strikes killed 70+ across three days
(wedding 21 + school 29 + Mrauk-U 24+), not 50 in two days; Spain 350 seats
restored; Taiwan exact counts (KMT 11 / DPP 10 / ind 1; Yes 7,434,677 vs No
4,557,768, 61.99%, turnout 62.79%). Libya: Ukrainian drones hit Benghazi
port — Merkury sunk per Ukrainian claim, Libyan officials say severely
damaged/submerged; helicopter lost, cargo ship hit. Nothing is claimed before
it happened: Spain is shown voting, not won — polls were still open when this
was drawn; the Davis Cup final (Italy vs Spain, 15:00 CET) and the Swiss
referendum result had not happened/been published yet, so neither result is
printed. No event in the image predates 13 November 2026.

## Round 5 verdict: NO-SHIP

Judge-simulator pairwise vs the round 4 final (both slot orders, exact
RULES.txt criteria): four independent sims across rounds 5/5b agree — NEW
mean 0.85–0.86 vs OLD 0.80, a real but narrow win driven by coverage (+4
stories), hero selection (hard news displaces sport) and two factual
corrections (quake time, Myanmar toll). Below the 0.88 / margin-4 ship gate,
so not shipped; round 4 final (submission 01a2266e, score 0.977511) stands.
The 5b candidate carried one defect the judge caught (Davis Cup deck
truncated to "Palmeiras beat"); the committed 5c fixes it (deck now reads in
full: "Spain beat Britain 2–0 · final vs Italy · Palmeiras beat Estudiantes
1–0") with no other pixel changes. 5c was not re-judged: the fix's projected
upside (~+0.01) cannot clear 0.88.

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
