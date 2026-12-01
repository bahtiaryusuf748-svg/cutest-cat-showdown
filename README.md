# Cutest Cat Picture Showdown

[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/bahtiaryusuf748-svg/cutest-cat-showdown/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/bahtiaryusuf748-svg/cutest-cat-showdown/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

Bounty page: https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429

A make.fun bounty entry for the **Cutest Cat Picture Showdown**: one
AI-generated picture of a kitten, sent as a single image.

![The entry: a tiny cream kitten in a red scarf holding a flower](cat.png)

## The picture

A tiny round fluffy cream kitten with huge sparkling blue eyes and a pink
nose, sitting in a knitted red scarf and holding a small yellow flower
between its paws, with a joyful open-mouth smile in warm golden-hour light
over a soft pastel bokeh background.

The picture was generated with an AI image model, then center-cropped and
resized to exactly 1024×1024 and palette-quantized to a 256-colour PNG
(355,788 bytes) so it fits the competition's 1 MiB gate. It ships in this
repository as `cat.png`.

## Run it

Python 3, standard library only. No network.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Writes `out/entry.png` — the shipped `cat.png`, byte for byte. Without
`MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.png`, as the grader expects.
