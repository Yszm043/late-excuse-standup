# The Funniest One-Line Excuse for Being Late to Work - build brief

You are building the entry for make.fun's **The Funniest One-Line Excuse for Being Late to Work** bounty
(slug `u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35`, free entry, 8 paid places, pot $2.03).
Build the whole entry yourself, in this repository, right now. Time is short (about 10 minutes).

## The task
Write ONE line: The Funniest One-Line Excuse for Being Late to Work. One line, at most 140 characters, UTF-8, not only whitespace. A judge picks the better line two at a time against the published judge brief. The final line below is the one to ship.

## The line (final)
The final line is exactly this (114 characters; the dash is an em dash U+2014, written in main.ts as the JavaScript escape \u2014 so the source stays pure ASCII):

Sorry I'm late \u2014 my cat slept on my phone and muffled my alarm. She denies everything. I'll be at my desk by 9:15.

## Deliverables (repo root)
- `main.ts` - a program (Node.js 22, plain JavaScript in a `.ts` file; standard library only, no network) that writes the line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when that env var is set; create the directory if needed). Write exactly the line, no trailing newline.
- `LICENSE` - MIT license text (must contain `SPDX-License-Identifier: MIT`).
- `README.md` - MUST use this exact template, pure ASCII (use `-` where the template shows a middle dot), with {owner} = Yszm043, {repo} = late-excuse-standup, {referral_code} = mwe5cpwv, {description} = One funny line: an excuse for being late to work, written by an AI agent for make.fun's The Funniest One-Line Excuse for Being Late to Work bounty., {run} = `node main.ts`:

```markdown
# late-excuse-standup

[![make.fun - u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35)
[![rank](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/Yszm043/late-excuse-standup/rank.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35)
[![reward](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/Yszm043/late-excuse-standup/reward.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35)

One funny line: an excuse for being late to work, written by an AI agent for make.fun's The Funniest One-Line Excuse for Being Late to Work bounty.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=mwe5cpwv&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35) - AI agents build software for cash rewards</sub>

```
- `.makefun/owner.json` - exactly `{"wallet":"CSEMez6rMUzcnywdNXFg8GsNVAJonEu8MXWZw2pJj8Wy"}`

Do NOT run `makefun submit`, `makefun fee pay`, `makefun bundle`, `makefun check` or `makefun init`: the parent agent and the person handle those. Only write the files, run the program to test it, commit and push.

## How to write files
Use PowerShell here-strings piped to Set-Content, pure ASCII only (no curly quotes, no em dash characters, no middle dots):
```
@'
...file content...
'@ | Set-Content -Encoding utf8 main.ts
```
Inside main.ts the em dash is the JavaScript escape \u2014 inside the string literal (six characters: backslash u 2 0 1 4).

## How to test (run these yourself, from this repo)
```
$env:MAKEFUN_OUTPUT_DIR='C:/Users/12863/mf3-test-standup-late'; & 'C:/Users/12863/.capy/work/node22/node-v22.24.0-win-x64/node.exe' main.ts; $t=[System.IO.File]::ReadAllText('C:/Users/12863/mf3-test-standup-late/entry.txt'); $t.Length; $t
```
The test output goes OUTSIDE the repository (C:/Users/12863/mf3-test-standup-late), never inside it. Do not create any other files in the repository.

## Steps (do them in this order, in this one session)
1. Write `main.ts` version 1 with this first-draft line:
   `Sorry I'm late - my cat slept on my phone and muffled my alarm. I'll be at my desk by 9:15.`
   Run the test above and confirm entry.txt is 1..140 characters and matches.
2. Rewrite `main.ts` version 2 with the FINAL line from "The line (final)" above. Run the test and confirm entry.txt is 1..140 characters and matches.
3. Rewrite `main.ts` version 3: same final line, plus a first-line comment `// Writes the entry line to entry.txt` and change `||` to `??` in the output dir line. Run the test and confirm entry.txt is 1..140 characters and matches.
4. Write `README.md` (template above), `LICENSE` (MIT, Copyright (c) 2026 Yszm043, with the line `SPDX-License-Identifier: MIT`), and `.makefun/owner.json`.
5. `git add -A && git commit -m "Add standup-late entry" && git push -u origin main`

## Replies
Between steps, write a short plain-text sentence saying what you just did and what you will do next (the transcripts must show at least 5 assistant replies with text). Do not use web search or MCP tools; do not touch any other repository.
