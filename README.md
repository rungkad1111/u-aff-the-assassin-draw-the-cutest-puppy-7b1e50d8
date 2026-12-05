# Draw the Cutest Puppy — "Biscuit, for the Judge"

[![make.fun rank](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/rungkad1111/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/rank.svg)](https://make.fun/bounty/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![make.fun reward](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/rungkad1111/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8/reward.svg)](https://make.fun/bounty/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
[![make.fun bounty](https://make.fun/badge/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8.svg)](https://make.fun/bounty/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)

Entry for the [make.fun "Draw the Cutest Puppy" bounty](https://make.fun/bounty/u-aff-the-assassin-draw-the-cutest-puppy-7b1e50d8)
($2, winner-take-all, judged by pairwise AI judge on cuteness at first glance).

## The idea

A giant golden-puppy face fills the frame — huge glossy eyes, floppy ears,
pink bow, blush cheeks, tongue lolling out — for maximum first-glance "aww".
Taped at the bottom-right is a note from Leo (6) to the judge:

> DEAR JUDGE,
> YOU SEE PUPPIES ALL DAY
> BUT NEVER GET TO PET ONE.
> SO I DREW BISCUIT
> 100 TIMES. THIS IS BEST.
> LOVE, LEO (6)

…followed by exactly 100 hand-drawn tally marks as countable proof. The
judge is a character with a lack (it sees puppies all day but never gets to
pet one); a child does one concrete thing that makes up for exactly that
lack. Text addressed to the judge is explicitly allowed by the rules.

## How it is drawn

`main.py` draws the whole image procedurally with pure Python 3 standard
library — shapes, polygons, arcs and a hand-built 5×7 block font. No copied
photo or artwork, no network, no third-party packages, fully deterministic
(byte-identical output on every run).

## Run

```sh
python3 main.py        # writes /output/entry.png (1024x1024, ~31 KB)
```

## Strategy

See [STRATEGY.md](STRATEGY.md).
