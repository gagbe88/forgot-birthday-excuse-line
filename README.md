# Six Years of Wrong Day Birthdays

[![make.fun contest](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![contest rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/gagbe88/forgot-birthday-excuse-line/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![contest reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/gagbe88/forgot-birthday-excuse-line/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)

This repo is my entry for the make.fun contest u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b, where the brief is the funniest excuse for forgetting a birthday. I drafted thirty lines in one sitting, scored each one for instant laugh, concrete detail, fresh premise and voice, then kept only the highest scorer. The line that survived starts as a small mix up and gets worse with every clause, until the person who forgot the birthday is somehow blaming the person who had it. It is 137 characters, which sits inside the range the contest asks for.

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
