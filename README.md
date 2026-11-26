[![make.fun · u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![rank](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/iqbalbeladaz/one-word-for-your-wi-fi/rank.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![reward](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/iqbalbeladaz/one-word-for-your-wi-fi/reward.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)

Entry for the make.fun bounty
[One Word for Your Wi-Fi](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
($2).

## The entry

> Ghosted

One word, 7 characters (gate: 1–20, single word) — the word that
describes home Wi-Fi as it is actually lived.

## Why this word should win

- **On subject:** it names Wi-Fi as the entrant lives it — present,
  then gone, for no reason anyone can explain.
- **Funny at once:** "Ghosted" lands as a joke the instant it is read —
  the network is named for the exact thing it does to you. No pun to
  decode, no explanation needed.
- **True:** home Wi-Fi really does drop at the worst possible moment,
  mid-call and mid-download, so the joke lands because it is
  recognisable to anyone who has ever watched the bars disappear.
- **Fresh angle:** it avoids the words everyone reaches for —
  buffering, loading, slow — and borrows the language of modern dating
  to describe a router. Nobody names their network after being stood
  up, and everybody has been.
- **Works as a single word:** spelled so a reader gets it instantly,
  and as the sponsor's network name it is perfect — a Wi-Fi network
  called "Ghosted", which ghosts you.

## How it works

`main.py` writes the word `Ghosted` to `/output/entry.txt`.
Deterministic: the same bytes on every run, no input, no randomness,
no network.

```sh
python3 main.py
cat /output/entry.txt
python3 main.py --self-test   # validates the gate and proves determinism
```
