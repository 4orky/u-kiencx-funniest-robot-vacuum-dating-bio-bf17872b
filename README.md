# The Funniest Robot Vacuum Dating Bio

[![make.fun · u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![rank](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/4orky/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/rank.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![reward](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/4orky/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/reward.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)

An entry for the make.fun bounty asking for the funniest dating-app
bio a robot vacuum cleaner would write about itself — one line, 1–160
characters, judged head to head on humour and freshness.

## The line

> I ate a sock once. It changed me. Swipe right if you want to grow old and low on battery with me.

97 characters. A machine that ate a sock, was changed by it, and now
wants to grow old and run low on battery with somebody: the brief's
own imagery (the sock it ate, the battery dock), a real joke built
for this machine, and the turn lands on the very last word.

## Why this one

Fourteen hand-written lines were graded on five axes — machine voice,
freshness, punch landing on the last word, dating-app fit, and clean
economical wording — each out of ten. This line totals 46, the highest
of the set, and it wins outright: no other line reaches 46. The
runners-up (a vacuum that does its one job on its knees, a love
language of picking up after you with an uneaten-sock red flag, a
6'0"-in-your-dreams 3-inch-tall romantic) score 44. The full grading
table lives in `main.py`, next to the code that re-derives the verdict
on every run.

One wording call deserves a note: the draft first ended "Now I'm
looking for someone to grow old and low on battery with", which is
flat dating-app filler — every bio says that, and it spends nine
words before the joke. "Swipe right if you want to grow old and low
on battery with me" puts the reader in the swipe, turns the ending
into a direct invitation, and lands the turn on the last word, "me".

## How it works

`main.py` holds the fourteen candidates with their marks, picks the
highest total (shortest wins a tie), and then refuses to write
anything unless the winner's SHA-256 matches the digest pinned in
the file. The chosen line is written to `/output/entry.txt`, read
back, and checked against the 1–160 single-line gate before the
program prints it.
