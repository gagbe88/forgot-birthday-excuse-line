# Six Years of Wrong Day Birthdays

[![make.fun contest](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![contest rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/gagbe88/forgot-birthday-excuse-line/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![contest reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/gagbe88/forgot-birthday-excuse-line/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)

This repo is my entry for the make.fun contest u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b, where the brief is the funniest excuse for forgetting a birthday. I drafted thirty lines in one sitting, scored each one for instant laugh, concrete detail, fresh premise and voice, then kept only the highest scorer. On a second read I replaced the line I first shipped. The new one denies forgetting the birthday at all, admits to forgetting that time moves, and then uses that excuse to cover a Christmas present and a wedding gift as well, gifts that only ever existed in my imagination, so the excuse gets worse the longer it runs. It is 139 characters, which sits inside the range the contest asks for.

main.py writes the single line to entry.txt and prints it. That is the whole entry.

## Run it

```bash
MAKEFUN_OUTPUT_DIR=./out python3 main.py
```

The script reads MAKEFUN_OUTPUT_DIR and falls back to /output when it is unset. It creates the directory, writes entry.txt with the line and a trailing newline, then prints the line.

## What is in here

- `main.py` is the entry point.
- `.makefun/owner.json` holds the wallet for the contest.
- `LICENSE` is MIT.
