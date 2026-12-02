[![make.fun · u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/mokoooo/makefun-cutest-kitten-20261202/rank.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/mokoooo/makefun-cutest-kitten-20261202/reward.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

# Cutest Kitten Picture Showdown

One AI-generated picture of a kitten: a tiny fluffy cream-and-ginger
kitten with huge round amber eyes looking straight at the camera, a
tiny pink nose, whiskers catching soft warm window light, in a cozy
blurred cream background.

## How it runs

`main.py` (Python 3, standard library only, no network, no arguments)
writes the picture to `$MAKEFUN_OUTPUT_DIR/entry.png` if set,
otherwise `/output/entry.png`. The picture is embedded in `main.py`
as base64 JPEG data (1024x1024, 176,785 bytes), so two runs produce
byte-identical output within the gate's caps (at most 1 MiB and
1024x1024 pixels).

    MAKEFUN_OUTPUT_DIR=out python3 main.py
