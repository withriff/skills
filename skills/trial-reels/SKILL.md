---
name: trial-reels
description: Post Instagram trial reels with Riff and read their results. Use when the user wants to test a video with non-followers first, schedule a trial reel, post a video file they already have as a Reel, check how trial reels performed, or decide which trial to share with followers.
---

# Trial reels

A trial reel is shown to people who do not follow the account. Followers do not see
it in their feed or on the profile. It is a cheap way to try several hooks and only
share the one that works.

## 1. Get the video into Riff

- Made in Riff: use the video's URL from `get_video`.
- A file on the user's computer: `create_upload_url`, upload the file to the returned
  `uploadUrl` with a PUT request, then use the returned `publicUrl`. MP4 or MOV, up
  to 50 MB; the upload link works for two hours.

## 2. Schedule it

`manage_social_post` with the video, a caption and `trial`:

- `manual`: the user decides later whether to share it with followers.
- `auto`: Instagram shares it with followers by itself when it performs well.

Rules Riff enforces: a trial is Instagram only (no Facebook placement), video only,
and the trial setting cannot be changed after the post is created. Pick a future
`scheduledAt`. Use `postNow` only when the user said to post now.

When testing hooks, schedule two to four versions of the same video with different
first seconds, a day apart, all as trials. Use `generate_social_caption` for captions
in the brand's voice.

## 3. Read the results

Give a trial at least 24 hours, better 72, before judging.

`get_social_insights` with `trialOnly` lists the trials of the last 7 days with
views, reach, likes, comments, shares, saves, average watch time and skip rate.

Read them in this order:

1. **Skip rate and average watch time.** They show whether the first seconds work.
   The version people watch longest wins, even with fewer views.
2. **Shares and saves** over likes. They show the video was worth keeping.
3. **Views** last. Reach on a trial depends on Instagram's own sampling.

Compare trials only with each other, not with normal Reels: the audience differs.

## 4. Decide

Name the winner and say why in one line. Then:

- A `manual` trial that won: tell the user to share it with followers in the
  Instagram app (Riff cannot press that button).
- A clear winner is also an ad candidate: `publish_external_video_ad` puts the same
  video in an ad set, paused, after the user picks the ad set and copy.
- Losers need no action. They stay hidden from followers.

The numbers need the Instagram insights permission. If Riff says it is missing, the
user reconnects once under Settings, Meta login.
