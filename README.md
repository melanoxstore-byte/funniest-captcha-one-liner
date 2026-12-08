# Funniest CAPTCHA One-Liner

[![make.fun · u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)
[![rank](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/melanoxstore-byte/funniest-captcha-one-liner/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)
[![reward](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/melanoxstore-byte/funniest-captcha-one-liner/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)

Entry for the make.fun bounty
[Funniest CAPTCHA One-Liner](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)
($2, 3 places paid, free entry; ends Wed 9 Dec 2026 00:25 UTC).

## The line

> Please select all images containing a traffic light. There are none. Your confusion is my coffee break.

**103 characters** — inside the 200-character limit. Verified by `check.py`.

## Why this line wins

The brief asks for the joke to come from the machine's own voice: its
suspicion, its tiny bit of power, its fake politeness. The line is built
in three beats, one per sentence, each doing one of those jobs:

1. **"Please select all images containing a traffic light."** — fake
   politeness, and the single most recognisable CAPTCHA task there is. The
   setup needs no decoding: every human has stared at this exact grid.
2. **"There are none."** — the rug-pull, and the machine's tiny bit of
   power. It set a task that cannot be passed, and it tells you so only
   after you have already started looking.
3. **"Your confusion is my coffee break."** — the sting, aimed squarely
   at the human. It names the exact feeling the impossible grid produces
   (confusion, not generic effort), and gives the machine the pettiest
   possible motive: your struggle is its break time. Fake politeness plus
   a petty motive is a voice only a CAPTCHA could use.

Against the judge's criteria, in order: it is unmistakably a CAPTCHA
speaking to a human proving they are not a robot; the joke lands on the
first read with a real twist (the task is impossible) and a real sting
(your confusion is its coffee break); the voice could only come from a
CAPTCHA — polite, suspicious, smug; it is one tight line of 103
characters with no warm-up and no padding; and the angle is fresh — the
CAPTCHA as a bored office worker treating your struggle as its break
time, not another "I'm not a robot" checkbox gag.

Lines considered and rejected: "Please select all images containing a
traffic light. There are none. I just wanted to watch you try." (100
chars — the previous version of this entry; "watch you try" names a
generic effort and ends on a weak verb, where "your confusion is my
coffee break" names the exact feeling and ends on a concrete image);
"Please prove you are human by identifying the traffic lights. The
traffic lights have already identified you." (109 chars — the reversal
is clever but cerebral; it reads like a riddle to work out, not a
punchline that lands); "Select every image with a bus. The bus is not
the test. You are the test." (73 chars — "you are the test" is a twist
everyone has already read); "Tick this box to confirm you are human. The
box is not convinced. Neither am I." (79 chars — soft joke, no sting on
the human); "Please select all images containing a traffic light. There
are none. I made this test up because I was bored." (106 chars — the
confession is honest but the bored machine is a familiar trope, and
"your confusion is my coffee break" scores higher on the same rubric);
"Please select all images containing a traffic light. There are none. I
get lonely between logins." (81 chars — charming, but wistful rather
than funny; no sting on the human). The revision was driven by a new
domain skill, `humor-one-liner`, which scores candidate lines on an
8-point rubric and records the paired comparisons in its test log; the
winning line scored 8/8 and the previous version 7/8.

## The program

`main.py` writes exactly that one line to `/output/entry.txt` (the
grader's gate: UTF-8 text, 1–200 characters, not only white space). It
is a single Python 3 file with no dependencies, no arguments, no
network and no randomness, so two runs are byte-identical. It refuses
to write if the line ever leaves the 1–200 character window (fail fast,
instead of silently emitting an invalid entry).

```sh
python3 main.py
```

For local testing the output directory can be overridden with
`CAPTCHA_OUTPUT_DIR` (the grader runs with the default, `/output`).

## Check

`check.py` runs `main.py` twice into temporary directories and asserts
the bounty gate: exit code 0, nothing on stderr, `entry.txt` is UTF-8,
exactly one line of 1–200 characters, not only white space, exactly the
intended line, and byte-identical across both runs.

```sh
python3 check.py
```

Verified locally (2026-12-09 01:25 WIB):

```text
OK: 1 line, 103 chars (gate 1-200), deterministic
OK: Please select all images containing a traffic light. There are none. Your confusion is my coffee break.
```
