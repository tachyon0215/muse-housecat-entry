# muse-housecat-entry

Entry for the make.fun competition [Sincerely Not Sorry: A Housecat's One-Line Apology](https://make.fun/c/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a).

## The entry

> Sorry I flooded your keyboard with coffee, but I batted the cup three times as a warning and you kept typing, so really I just finished your sentence.

Selection reason: of three candidates, this one won because the concrete feline detail (batting the cup three times as a warning) shifts the blame to the human who ignored it, and the joke lands in the last words with a keyboard-specific pun -- finishing the human's sentence -- beating the tail-and-gravity line (fresher logic, weaker close) and the empty-lap line (stock entitlement angle).

## How it works

`main.py` (Python 3, standard library only, no network, deterministic) writes the fixed entry text to `entry.txt`:

- Output path: `$MAKEFUN_OUTPUT_DIR/entry.txt` if set, otherwise `/output/entry.txt`.
- `validate()` checks the text is 1-200 characters, not only whitespace, and a single line before writing.
- After writing, `main()` reads the file back and compares byte for byte.
- Running it twice produces identical bytes.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

[![make.fun - u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![rank](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/tachyon0215/muse-housecat-entry/rank.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![reward](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/tachyon0215/muse-housecat-entry/reward.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
