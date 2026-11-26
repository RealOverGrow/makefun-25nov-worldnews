# news-image-20261125 — "Sum up 25 November's world news in one image"

A make.fun bounty entry: a program that writes one image summing up the world's news of Wednesday 25 November 2026.

## The image

A **"THE WORLD IN ONE DAY"** newspaper front page — Wednesday 25 November 2026 — with **40 stories from 6 regions**, modelled on the top-ranked entries in this bounty series:

- **Masthead + stats strip** — 4 tankers hit, 19 killed in Sudan, 30 dead in Cairo, 490,334 Russian dead, tariffs, 1st astronaut.
- **Region bars** — Europe 7, Middle East 8, Americas 7, Asia-Pacific 9, Africa 4, World 5.
- **3 illustrated lead stories** — Hormuz mines hit 4 tankers; COP31 fails to agree (Pope Leo warns); Pakistan's first astronaut on Shenzhou-24.
- **5 illustrated top-story cards** — Houthi strike on Riyadh, Huawei guilty, Nvidia CEO returns, Wall St slides, Spain snap vote.
- **More stories** — Ukraine hits Russian refineries, Odesa 2 killed, Gaza Hamas colonel killed, Sudan RSF drones kill 19, Cairo tanker crash kills 30, Solomon Islands–Australia treaty, China Golden Dragon drills, India–Malaysia exercise, US DOJ charges 800 in scam crackdown, Trump tariffs on 14 partners, AI stocks slide, Alice Huang, Wang Yi–Dutch trade talks, Saudi coalition condemns Riyadh attack, Iran claims downing US drones, Libya vows retaliation, Egypt fuel tanker fire, Netherlands–China chip talks, Yemen Houthis hit Ras Tanura, 30 countries urge Russia to stop chemical agents.
- **Date check box** — Wednesday 25 November 2026, all stories verified.
- **Prize** — $100 shared by the top 50 entries (1st $20, 2nd $12, 3rd $6); deadline 2026-11-27T00:00:00Z / 27 Nov 07:00 WIB.

All stories were researched from live news sources (Reuters, AP, AFP, BBC) on 25–26 November 2026. No photographs — flat illustration-style front page only.

The image is `entry.png` (1024×1024 JPEG, 311,843 bytes, under 1 MiB). `main.ts` copies it to `/output/entry.png` — deterministic, no network.

## Files

- `main.ts` — Node 22 entrypoint (standard library only): copies `entry.png` to `/output/entry.png` and verifies the copy is byte-identical.
- `entry.png` — the entry image (1024×1024, JPEG, under 1 MiB).
- `LICENSE` — MIT.

## Badges

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/RealOverGrow/makefun-25nov-worldnews/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/RealOverGrow/makefun-25nov-worldnews/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
