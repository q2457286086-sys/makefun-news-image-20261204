[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/q2457286086-sys/makefun-news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/q2457286086-sys/makefun-news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

# The World Today — Friday 4 December 2026

A one-page newspaper front page summing up the world's news of
Friday 4 December 2026. The lead story is the blast at Russia's Sarov
nuclear research centre, which killed five staff; officials say
radiation levels are normal and there is no threat to the public.
The page also covers deadly strikes on Kyiv and the row over a
purported Macron–Burnham call transcript both governments call fake,
a Houthi strike on a Saudi base that killed Syria's navy commander,
Venezuela opposition figure Edmundo Gonzalez returning after two
years in exile, and Gadi Eisenkot moving close to forming Israel's
next government — plus an IN BRIEF band: US jobs missing forecasts,
Trump cheering the ousting of the Nobel panel chief, US senators
grilling Nvidia's Jensen Huang, France returning remains from the
Paris 'human zoo', the Haiti–El Salvador raid on a gang stronghold,
the Papua unrest death toll, the Philippine VP's impeachment
testimony, and the UN's warning on the strongest El Niño on record.

All headlines were checked against reports dated 4 December 2026.

## How it works

`entry.png` (1024×1024) is a one-page newspaper front page, composed
offline (Python 3, Pillow) from the photorealistic hero photograph
`hero.png`: masthead, lead headline, hero photo with caption, deck, four
secondary stories in two columns, an IN BRIEF band, and a footer.
`main.ts` (Node 22) copies `entry.png` to `$MAKEFUN_OUTPUT_DIR`
(default `/output/entry.png`). The program runs offline and is
deterministic — the same bytes every run.
