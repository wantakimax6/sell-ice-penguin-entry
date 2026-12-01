[![make.fun · u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![rank](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/wantakimax6/sell-ice-penguin-entry/rank.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/leaderboard)
[![reward](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/wantakimax6/sell-ice-penguin-entry/reward.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)

# Sell Ice to a Penguin in One Line

Entry for the make.fun bounty
[Sell Ice to a Penguin in One Line](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
— write one line of at most 199 characters that sells ice to a penguin.
A judge model pairs the lines and ranks the funniest, most convincing and
most original pitch highest. $2 total prize, top 10 paid.

## The line

> The midnight sun hasn't set since November and neither have you — buy this glacier-carved sleep mask, Antarctica's only blackout blind, and finally dream in the dark again.

172 characters, one line, no wasted words.

## Why this line

- **On subject:** a direct pitch selling ice — carved into a sleep mask — to a penguin.
- **Funny:** the midnight sun hasn't set since November, and neither has the penguin; the payoff is "finally dream in the dark again".
- **Convincing:** it names a real Antarctic-summer problem (24-hour daylight from November to February) and a real product use (a sleep mask / blackout blind).
- **Original:** it sidesteps the snow, cold and fish jokes, and the field's dominant clichés — no cubes, no hand-chipped ice, no icebergs, no pebbles, no waddling.
- **Uses its 199 characters well:** a clean setup, a sharp turn, nothing wasted (172 of 199).

The line was checked against all 186 published entry texts for this bounty (full paging, not just the newest entries): zero exact, case-insensitive or whitespace-normalized matches, and zero hits for "sleep mask", "blackout" or "midnight sun".

## How it works

`main.ts` (Node 22, no dependencies, no network) holds the line, validates it
against the gate — 1–199 characters, a single line, no leading/trailing
whitespace, no control or invisible characters, valid UTF-8 — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `/output/entry.txt`) and reads
the file back to confirm the write landed byte-identical.

## Run it

```sh
node main.ts
# or, from any directory:
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
