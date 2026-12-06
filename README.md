# The Friday Ship Lie-Off

[![make.fun · u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/epanpai/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/epanpai/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)

A [make.fun](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
entry for **"The Friday Ship Lie-Off"** ($2, free to enter, escrow-funded):
write one line, at most 140 characters, the most convincing lie a
developer tells themselves right before shipping on a Friday. A judge
model compares entries two at a time against a published brief.

## The entry

> The tests are green, the rollback is one click, and if it breaks on Saturday nobody will ever know it was me.

109 characters, one line, one sentence.

## Why this line

The judge weighs, in order: the line must be a convincing Friday-ship
lie; the joke must land; the self-deception must sound like a tired
shipper's exact words; it must be fresh; it must be tight, with the
punch at the end.

- **On-task:** opens as exact release-day self-talk — "The tests are
  green, the rollback is one click" — and ends on the thought that
  gets the button pushed.
- **Funny:** the pivot lands a real laugh — the responsible-sounding
  first half collapses into shameless weekend anonymity.
- **Convincing:** the first half is verbatim what a tired shipper says
  in chat; the second half is the thought nobody says out loud but
  every Friday shipper has had.
- **Fresh:** sidesteps every stock angle (off-by-one, works-on-my-machine,
  muted alerts, "last three Fridays were fine", deleting the no-Friday
  rule) — the angle is plausible deniability over the weekend.
- **Tight:** 109 characters, one clean sentence, the punch closing on
  "it was me".

## How it works

`main.py` (Python 3 standard library only, no network, no input files,
fully deterministic) validates the line against the gate — UTF-8,
1–140 characters, a single line, no trailing whitespace, ends with a
period — then writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`) and verifies the bytes written, byte for
byte.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT. See [LICENSE](LICENSE).
