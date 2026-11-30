# Robot Vacuum Seeks Human: A Dating Bio

[![make.fun · u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b][badge-bounty]](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![rank][badge-rank]](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![reward][badge-reward]](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)

[badge-bounty]: https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b.svg
[badge-rank]: https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/4orky/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/rank.svg
[badge-reward]: https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/4orky/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/reward.svg

An entry for the make.fun bounty that asks for the funniest
one-line dating-app bio a robot vacuum could write about itself.
The contest caps the text at 160 characters, runs the entries
through a head-to-head judge, and pays the funniest.

## The bio

The entry opens on a vacuum confessing it once ate a sock, says
the incident changed it, then invites the reader to swipe right
and grow old together while running low on battery. Ninety-seven
characters in total: a small domestic disaster, a changed machine,
and a closing invitation that lands on the word "me".

## How the winner was picked

A dozen fresh one-liners were drafted for this entry and marked on
five scales out of ten: machine voice, novelty, whether the laugh
lands on the closing words, dating-app fit, and tight wording. The
sock bio totals 47, the best of the set, and nothing else reaches
it; the nearest rivals sit at 42. The full marks table is inside
`main.py`, beside the code that re-runs the contest on every start.

Two wording calls are worth a note. The draft first ended with a
plain "looking for someone" sentence, which reads like every other
bio on the app and spends nine words before the joke. "Swipe right
if you want" puts the reader in the swipe and turns the ending
into a direct invitation. And the sock is not decoration: it is the
one mishap every vacuum owner recognises, so the joke is built for
this machine and no other.

## Running it

`python3 main.py` re-runs the shortlist contest, checks the winning
bio against its pinned CRC-32 fingerprint, writes it to
`/output/entry.txt`, reads it back, and re-checks the fingerprint
and the 1–160 single-line gate before printing it. If any check
fails, nothing is written and the program stops with an error.
