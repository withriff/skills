---
name: plan-meta-test
description: Plan how to test new ads in a Meta ad account with Riff. Use when the user wants to structure campaigns and ad sets, split or move budget between angles, decide between campaign budget (CBO) and ad set budgets (ABO), set up a testing and a scale campaign, or asks where new ads should go.
---

# Plan a Meta test

The goal is a plan the user can approve line by line: which ads go where, what each
gets per day, and what will count as a winner. Read the account first. Never plan
from memory or from past spend.

## 1. Read what is there

1. `list_brands`, then `get_meta_config` for the brand: its ad account, pixel, the
   testing and scale campaigns it has mapped (if any) and its graduation thresholds.
2. `list_adsets` with the `brandId`. For every campaign it gives `budgetLevel`:
   - `campaign`: the campaign holds the budget and Meta spreads it over the ad sets
     (CBO, also called Advantage campaign budget).
   - `adset`: each ad set has its own budget (ABO).
   `budget` is in the account currency in whole units (35 = 35 euros a day). The raw
   Meta fields next to it (`daily_budget`, `bid_amount`) are in cents.
3. `get_performance` (30 days) to see which ad sets and ads actually spend and convert.

State what you found in three or four lines before proposing anything: the campaigns
that are live, who holds the budget, the daily amount, and what converts.

## 2. Work with the account's structure

Do not push one structure on every account. Ask how the team likes to work if it is
not obvious from the account.

- **Budget on the campaign (CBO).** Meta decides the split between ad sets. A new ad
  set here is not guaranteed any spend. Good for scaling proven ads, weak for testing.
  If the user wants a protected share for a new angle, it needs its own campaign or
  ad set budgets.
- **Budget on each ad set (ABO).** Every ad set gets what you give it. Good for
  testing: one ad set per angle or persona, a few ads inside each.
- **Riff's default loop.** A testing campaign (ABO) and a scale campaign (CBO).
  Winners are copied from testing into scale. `setup_campaign` creates either one,
  paused. Offer it only when the account has no structure of its own.

Inside one ad set, ads compete with each other for the same budget. That is fine for
picking the best hook of one angle. Different angles belong in different ad sets.

## 3. Write the plan

Give a table: campaign, ad set, ads, budget per day, what changes compared with now.
Keep the total daily spend the same unless the user asked to change it, and say so.
Add:

- what result decides a winner (cost per lead or purchase, not clicks), and after how
  much spend or how many days you will judge it;
- what you will pause, and that pausing deletes nothing.

## 4. Apply it only after a yes

- Places: `search_locations` gives Meta's keys for regions and cities. Belgium has three regions in Meta
  (Flemish Region, Walloon Region, Brussels-Capital Region). A country and a region inside it cannot both be included.
- New campaign: `create_campaign` (paused). Leave `dailyBudget` out so each ad set
  holds its own budget, or pass it for a campaign budget. An existing campaign cannot
  switch between the two, so a protected split under a campaign budget means a new
  campaign with ad set budgets.
- New ad set: `create_adset` with its `dailyBudget` and `geo` (paused).
- Ads into an ad set: `prepare_publish`, so the user confirms in the card. Ads are
  always created paused.
- Change what exists: `update_campaign` and `update_adset` rename, pause, set the
  daily budget, and (ad sets) change the places. A budget goes on the level that holds
  it. Changes on a live campaign take effect at once: state old and new, then wait
  for the yes.
- Bidding, audiences beyond places, and schedules are not editable from Riff. Tell the
  user exactly what to set in Ads Manager, and send it with `submit_feedback` so the
  Riff team knows it was needed.

Never turn anything active unless the user said to in so many words.
