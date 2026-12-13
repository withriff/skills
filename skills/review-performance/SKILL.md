---
name: review-performance
description: Review how a brand's Meta ads are doing with Riff and decide what to scale, pause or make more of. Use when the user asks how the ads are performing, wants a weekly or monthly ad review, asks which ads to kill or scale, or asks what to make next based on results.
---

# Review ad performance

Give a verdict the user can act on in a minute: what is working, what to stop, what
to make next. Numbers support the verdict; they are not the answer.

## 1. Get the numbers

1. `get_performance` with the `brandId` and a window (7, 14, 30 or 90 days). Start
   with 14 unless the user named a period. It returns totals and a row per ad.
2. `get_performance_verdicts` for the same brand. No AI involved: it scores every ad
   against the account, and when the brand has a testing and a scale campaign mapped
   it gives each testing ad a verdict: promote, kill, wait or promoted.
3. `get_creative_insights` once, for what the team already learned and decided.

If the brand has no testing and scale campaigns mapped, verdicts are limited to the
scored leaderboard. Say that plainly; do not ask the user to map campaigns first.

## 2. Read them in this order

1. **Cost per result** (lead, purchase). This decides. An ad with great click rates
   and no results is not a winner.
2. **Enough data?** An ad with little spend has no verdict yet. Say "too early" and
   give the spend so far. Do not kill on two days of data.
3. **Why it works or not**, for video: hook rate (did people stop scrolling), hold
   rate (did they keep watching), then click rate. A weak hook rate means the first
   seconds are the problem, not the offer.
4. **Concentration.** If one ad takes most of the spend, the account depends on it.
   Flag it and plan its replacement before it tires.

## 3. Report

Lead with one sentence: is the account healthy, and the one thing to do this week.
Then three short lists, each ad named with its cost per result and spend:

- **Scale**: proven, cheaper than the account's average.
- **Stop**: enough spend, clearly more expensive, or no results.
- **Too early**: leave running, with the date or spend at which you will judge.

Finish with what to make next: the angle or persona that is winning deserves more
versions; an untested persona deserves a first test. `get_account_audit` lists
untested personas if an audit has run.

## 4. Act only after a yes

- Scale a winner: `promote_ad` copies it into the scale ad set and keeps its likes
  and comments. It is created paused unless the user explicitly asked for it live.
- Stop an ad: `set_ad_status` with PAUSED. Nothing is deleted and it can be turned
  back on.
- Make more: `generate_concepts` for the winning angle, then hand the user the run.

Pausing and promoting change what the account spends. Name each ad and the action
and wait for the user's yes. Never set anything ACTIVE on your own.
