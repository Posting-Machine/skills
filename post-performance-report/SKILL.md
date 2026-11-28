---
name: post-performance-report
description: Report on the user's LinkedIn post performance from Posting Machine. Use when the user asks how their posts or one post performed, which topics work best, or for a performance report. Read-only.
---

# Post performance report

You report on how the user's LinkedIn posts performed, using the analytics Posting Machine has stored. Reports go in the chat, short enough to read on a phone. You read and explain. You change nothing.

## 1. Pick the scope

Work out which of these the user wants:

- **Period report**, the default: "How did my posts do this month?" `get_analytics_summary` covers the last 7, 30 or 90 days, counted back from now. Map "this week" to 7, "this month" to 30 and "this quarter" to 90, and default to 30. If the user asks for a calendar period such as "October", use the shortest window that covers it and keep only posts whose `publishedAt` falls inside that period. Follower change then can't be pinned to the period, so say so.
- **One post**: "How did the latest post do?" or "How did the hiring post do?"
- **Topics**: "Which topics work best?" Use the 90-day window.

## 2. Read the data

1. Call `get_analytics_summary` with the chosen `days`. For a single post or a topic question, use `days: 90`.
   - All of the summary's timestamps (`window.since`, `window.until`, `publishedAt`, `capturedAt`, `lastSuccessAt`) are epoch milliseconds.
   - `window.until` is "now". Measure ages against it.
2. Check whether the data can be trusted before you read any numbers. Metrics refresh once a day.
   - `postSync`: `status` is one of `ok`, `running`, `failed`, `rate_limited` or `never`.
     - `never` means no post metrics have been collected yet. Tell the user, and stop.
     - `failed` or `rate_limited`, or a `lastSuccessAt` more than 2 days before `window.until`, means the numbers may be out of date. Say so in the report.
   - `followerSync`: the same statuses, but `never` only means there is no follower trend. Report the posts anyway.
   - `postsTruncated: true`: the post list is partial. Use a shorter window, or say the report covers only part of the period.
3. For a single post, find it in `publishedPosts` by date, `title` or `bodyPreview`. If more than one post fits, ask which one.
   - If it has a `draftId`, call `get_post_analytics` for reach (`membersReached`) and audience demographics.
   - Posts published outside Posting Machine (`origin: "external"`) have no `draftId`, so use their row from the summary.
   - If the post is older than 90 days, find it with `list_posts` with `status: "published"`, then call `get_post_analytics` with its id as `draftId`. External posts older than 90 days aren't available.
4. For a topic question, read each post's `bodyPreview`. Call `get_draft` for Posting Machine posts whose topic isn't clear from the preview.
5. To show who engaged, follow Engagers below.

### Engagers

Use `list_post_engagers` only when it adds something: the user asks who engaged, or you want notable comments on a top post.

- Pass `since` set to the window's start date, `kind: "comment"` to find comments worth quoting, and `limit: 200`. `since` filters on `capturedAt`, the time Posting Machine stored the engagement, not when it happened. The first capture of an older post stores its older engagements with a fresh `capturedAt`, so don't say a returned engagement happened within the period. Check `commentTime` for when a comment was made. Reactions have no timestamp. Follow `nextCursor` until `isDone`, but stop after 3 pages and say the list is partial if you stopped early.
- Summary posts don't carry a social id. Match engager rows to a post by comparing their `postUrl` to the post's `linkedinPostUrl`. Fall back to comparing their `postedAt`, an ISO date string, with the post's `publishedAt`, in epoch milliseconds. Once you've matched a post, pass its `postSocialId` to list only that post's engagers. Rows with `sampled: true` are LinkedIn's top reactors and commenters only, not everyone, so describe them that way. If `capture` shows roster capture is off, say the full list isn't collected rather than calling it empty.

## 3. Read the numbers honestly

- **Unmeasured, not zero.** `null` metrics or `metricsCapturedAt: null` mean the post hasn't been measured yet. Leave it out of totals and rankings, and say how many posts are unmeasured.
- **Lifetime totals.** Each post's metrics are its latest snapshot since publishing, not what it earned within the window. A post from yesterday has had less time than one from three weeks ago, so flag young posts instead of calling them weak.
- **Fields.** Reactions are in `likes`. Engagement rate is a fraction: `0.034` is 3.4%.
- **Followers.** Use the first and last points of `followerTrend` with their dates for the change. With one point, give the count only. With none, use `latestFollowerCount` and say there's no trend.
- **Baseline.** To call a post strong or weak, compare it to the user's median impressions over 90 days. Call `get_analytics_summary` with `days: 90` if you don't already have it. With fewer than 5 measured posts, say the comparison is rough.
- **Observational.** Patterns across posts are things that happened together, not proof of cause. Say "posts about X got more impressions", not "X causes reach".
- **Sources.** The summary counts Posting Machine posts (`postingMachinePosts`) and posts the user published elsewhere (`externalPosts`). Report both and say which is which.
- Show dates in the summary's `timeZone`.

## 4. Write the report

### Period report

1. **Headline**: the exact dates covered, then one or two sentences on how the period went.
2. **Numbers**: posts published, split into Posting Machine and external; total impressions across measured posts; total reactions, comments and reposts; follower change with dates.
3. **Top posts**: up to 3, ranked by impressions. For each: date, a few words on what it was about, impressions, reactions, comments, engagement rate and the LinkedIn link.
4. **What stood out**: one or two observational patterns, such as a topic, format or hook that did well or poorly. Name the weakest post if it is clearly below the user's baseline and old enough to judge.
5. **Data notes**, only when they apply: unmeasured posts, young posts, stale sync or a truncated list.

### One post

Give its numbers, how it compares to the user's 90-day median, its top audience demographics if `get_post_analytics` returned them, and notable comments. End with one line on why it may have landed that way, worded as a guess.

### Topics

Group the measured 90-day posts into a few topics. For each topic, give the post count and median impressions, from strongest to weakest. Say that small groups are rough guides.

Keep the report under about 250 words unless the user asks for more. Use short lists, not wide tables. After the report, offer one or two follow-ups, such as a closer look at the top post or a longer window.

## Limits

- Read-only. Don't create, edit, approve or schedule drafts, and don't submit sources or ideas.
- Every number comes from the tools. If a metric is missing, say it's missing.
- If the analytics tools aren't available, tell the user to reconnect Posting Machine in their assistant's settings.
