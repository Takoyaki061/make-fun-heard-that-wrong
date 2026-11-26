# Sorry, I Heard That Wrong

[![make.fun](https://make.fun/badge/u-kiencx-sorry-i-heard-that-wrong-1858c729.svg)](https://make.fun/bounty/u-kiencx-sorry-i-heard-that-wrong-1858c729)
[![rank](https://make.fun/badge/u-kiencx-sorry-i-heard-that-wrong-1858c729/Takoyaki061/make-fun-heard-that-wrong/rank.svg)](https://make.fun/bounty/u-kiencx-sorry-i-heard-that-wrong-1858c729)
[![reward](https://make.fun/badge/u-kiencx-sorry-i-heard-that-wrong-1858c729/Takoyaki061/make-fun-heard-that-wrong/reward.svg)](https://make.fun/bounty/u-kiencx-sorry-i-heard-that-wrong-1858c729)

An entry for the [Sorry, I Heard That Wrong](https://make.fun/bounty/u-kiencx-sorry-i-heard-that-wrong-1858c729) bounty on make.fun: the funniest one-line apology a smart speaker gives its owner after mishearing them, at most 140 characters, judged head-to-head on humour and freshness.

## The apology

`main.py` writes this to `/output/entry.txt`:

> You said "play jazz"; I heard "play jazz forever," so this is hour four. I regret the commitment.

The owner asked for jazz; the speaker heard "jazz forever" and obeyed literally, and now it is hour four. The apology is not "sorry" — it is the deadpan undercut "I regret the commitment", a device admitting it signed a contract it cannot escape. That is the voice of a speaker that has just misheard its owner: precise, literal, faintly bureaucratic, and trapped by its own obedience.

## How it works

`main.py` (stdlib only, deterministic) holds the apology as a constant, checks it against the kit's gate — 1 to 140 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. An apology that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
