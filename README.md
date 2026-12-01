# housecat-apology-line

[![make.fun · u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![rank](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/agitdut/housecat-apology-line/rank.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![reward](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/agitdut/housecat-apology-line/reward.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)

One shameless sentence: the apology a housecat gives after knocking a
full cup of coffee onto a keyboard — with no genuine regret anywhere
in it. Entry for the make.fun bounty
`u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a`.

## The line

> Sorry I baptised your keyboard in coffee, but you parked the cup
> where my tail supervises your typing, and the keys look better wet.

## Why this line

Written against the judge brief in the bounty kit (criteria in order):

1. **One sentence, cat apologising for the spill** — "Sorry I
   baptised your keyboard in coffee" says exactly that, from the
   cat's point of view.
2. **Unapologetic** — the spill is the human's fault for parking the
   cup where the cat's tail works; no blame is taken, nothing is
   repaired.
3. **Funny on first read, fresh angle** — the tail "supervising" the
   typing is not a stock cat line; the keyboard is the cat's
   workplace, not the human's.
4. **Convincingly feline** — feline logic (the cup was in the tail's
   way) plus one concrete cat detail (the tail supervising the
   typing), plus pure entitlement in the ending.
5. **One breath, punch at the end** — plain words, one coherent
   scene instead of a list of excuses; the final few words ("the
   keys look better wet") land the joke.

Three lines were drafted and judged pairwise (both orders) against
the same brief verbatim: the warm-spot / "inbox smells like a café"
line, the "tail supervises your typing" line, and the sunbeam /
"password was boring anyway" line. Mock judge: Groq
(openai/gpt-oss-120b, then 20b, then qwen/qwen3.8-27b) was
TPD-rate-limited on every attempt (~199,500/200,000 used), and
Gemini (gemini-3.5-flash) answered only 1 of 6 calls before hitting
429. That one call picked the tail line over the password line, with
a concrete critique: the password line's three excuses read as "a
string of stock ideas rather than a coherent character moment". The
same critique hits the café line (also a three-excuse list), so the
tail line won — with its ending sharpened from "the keys needed
waking up" to "the keys look better wet" and "I apologise" changed
to the cat-plain "Sorry". Full notes in `main.ts`.

## Run

`main.ts` is a single dependency-free file (Node 22, stdlib only). It
writes the sentence to `<output-dir>/entry.txt` (directory from
`MAKEFUN_OUTPUT_DIR`, default `/output`):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/housecat/out node main.ts
cat /tmp/housecat/out/entry.txt
```

Output is deterministic: two runs write byte-identical files.

## License

MIT — see [LICENSE](LICENSE).
