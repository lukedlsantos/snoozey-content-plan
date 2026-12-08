---
name: snoozey-content-plan
description: >-
  Plan the week (or a batch for a content buffer) on Instagram and the
  brand's other apps (TikTok, YouTube Shorts, X, Threads): what to post, in
  which format, on which day, from which problem or result, a version written
  for each app, and who to engage with.
  Starts from the brand's own problems, proof and offers, so it never begins
  from a blank page. Use when the user says "plan my week", "what should I
  post", "content calendar", "batch my posts", "content buffer", "I have nothing to
  post about", or wants a posting schedule and an engagement list.
---

# The week

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-engage`, `snoozey-proof`, `snoozey-reels` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

"What should I post?" is the question that kills most accounts, usually on a
Tuesday. The answer is already in the brand folder: the problems customers
describe, the results the brand can prove, the positions it holds. This turns
those into a week someone can actually keep.

## Before you plan

Load the brand (`python3 ~/.claude/skills/snoozey-brand-setup/brand.py path`) and read:

- `brand.md`: the problem pillars, beliefs, offers, the ask, and any starter
  angles.
- `proof.md`: results available, and their status.
- `swipe.md` if it exists: formulas working in the niche right now. It
  outranks the defaults here.
- `research/` if it exists: the newest entries of `trends.md` (real questions and
  arguments from the last 30 days on Reddit, YouTube and Hacker News) and
  `learnings.md` (what got replies on Threads this week), plus `facts.md` for
  what may be said. Angles and hooks come from here; facts never do.
- `log.md` if it exists: what was posted. Nothing repeats a pillar or a result
  inside a fortnight.
- `plan.md` if it exists: last week's plan, to see what got skipped.
- `brand.json`: `"platforms"`. If it lists any app besides `"instagram"`,
  read `~/.claude/skills/snoozey-brand-setup/apps.md`, then the guide in
  `~/.claude/skills/snoozey-brand-setup/apps/` for each app it lists (`tiktok`, `youtube`, `x`, `threads`). Every slot then gets a version
  for each app, written for that app.

Then ask one question, the one only the user can answer: **what happened this
week?** A client call, a thing shipped, a mistake, a number, an argument. That
is where the best post of the week comes from. If nothing happened, the
starter angles and proof carry the week.

## How much

Ask how much the user can actually shoot and post. A cadence that is kept
beats one that is planned. Defaults:

- **Solo founder:** 3 posts a week, 2 Reels and 1 carousel, stories most days.
- **With help:** 4 to 5 posts, at least 3 of them Reels.

Reels reach people who do not follow yet. Carousels go deep with people who do.

**A content buffer.** If `brand.md` says the brand works from a buffer (posts
made ahead and queued, no fixed days), plan a batch, not a week: as many posts
as the scheduler's queue holds (read its limit in `brand.md`), usually two to
three weeks. Number nothing; group the batch by week, and give each post a
suggested day the user can move. The batch still mixes types and pillars
week by week.

## What goes in

Mix across the week, never the same type twice in a row:

| type | where it comes from | format |
| --- | --- | --- |
| **Problem** | a pillar from `brand.md`: the problem in the customer's words, then the fix | Reel |
| **Proof** | a result from `proof.md`, through `/snoozey-proof` | Reel or carousel |
| **Opinion** | a belief from `brand.md`, one that could lose a follower | Reel, face to camera |
| **Teach** | one thing the viewer can do today, from the brand's method | carousel |
| **Behind the build** | work in progress, on screen, said honestly as in progress | Reel, voiceover on screen |
| **Offer** | what the brand sells, plainly, once a fortnight | carousel or stories |

For every slot: the pillar, the specific angle, the format, the shot mix
(face, screen) and a hook formula id from `~/.claude/skills/snoozey-reels/hooks.json` when `snoozey-reels` is installed, or the formula named in words.

When the brand posts to more apps, each slot also carries one line per app
(see `snoozey-brand-setup/apps.md` and the app's guide):

- **Video apps** (Instagram, TikTok, YouTube Shorts): the caption's first
  line or the Shorts title, two or three search phrases to try, the sound by
  its role, and how it goes out (Automatic, Notify Me or By hand).
- **Text apps** (X, Threads): the shape (opinion, lesson, honest moment, real
  question) and the post's first line, and how it goes out.

Carousels stay Instagram only unless `brand.md` says otherwise, and the slot
says so. A slot with nothing worth saying on a text app skips it; say so
rather than forcing a post.

An angle, not a topic. "Bookkeeping" is not a plan. "The duplicate supplier
payment we found in March, three months after it went out" is a Reel.

## When to post

When the audience is awake and not working, in the audience's timezone (from
`brand.md`), not the user's. For a business audience that is usually early
morning or early evening on weekdays.

Say plainly that the hour matters far less than the first two seconds. If the
hooks are not working yet, optimising post times is polishing the wrong thing.

## The engagement round

20 minutes a day, before posting. A list of 10 accounts:

- **5 reach:** audiences the brand wants. Comment early in the thread.
- **3 peers:** same size, same field; they reciprocate.
- **2 buyers:** people who could buy. Weeks of real comments before any DM,
  and never a pitch in a comment.

Hand the list to `/snoozey-engage`.

## Hand back

Write the plan to `plan.md` in the brand folder, then show it:

```
week of 3 nov · acme · 3 posts

mon   engage only
tue   7:30am  reel      problem   "Our books are a month behind."   #22 Contrarian Flip   face, screen
wed   stories + engage
thu   7:30am  carousel  proof     3 → 11 referrals a month          via /snoozey-proof
fri   engage only
sat   -
sun   6:00pm  reel      opinion   stop doing your own payroll       #2 Negative Command   face

stories   most days, 3 to 5 frames; question box on thursday
engage    5 reach · 3 peers · 2 buyers (list below)

Say "write tuesday" and I will draft it.
```

With more apps on, each posting line gets one line per app under it, in the
shape in `snoozey-brand-setup/apps.md`.

Nothing is scheduled or posted. This is a plan; the user runs it.
