---
name: build-shortlist
description: Turn a creative brief into a varied shortlist of UGC-style reaction clips from Reactions Directory. Use when the user wants options, a mood board or a set of reactions for UGC ads, Facebook ads, Instagram Reels, TikToks or Shorts, or clips for a team or client to choose from.
---

# Build a shortlist

## Steps

1. **Get the brief.** You need the number of clips, the reactions, the longest
   length, and anything to avoid. Ask once for what is missing, then use
   sensible values: 8 clips, up to 5 seconds.
2. **Search widely.** Run `search_clips` for each reaction with `limit` 25 or
   more. Use `detail: "full"` when gestures, setting or marketing use matter.
3. **Choose for variety.** At most two clips from one creator. Mix gestures and
   settings, and leave out near-duplicates with almost the same description.
4. **Show a table:**

   | # | Clip | Creator | Reaction | Length | What happens | Why it is here |
   |---|---|---|---|---|---|---|

5. **Let the user cut it.** Accept answers such as "keep 1, 4 and 6" or "more
   like 3". For "more like 3", call `get_clip` on it and search with its
   reaction and main gesture.
6. **Then create links,** for the clips they kept and no others.

## Stills

Set `include_thumbnails: true` if the app can show images. Thumbnails do not
count toward a limit, but they stop loading after 15 minutes.

## Sharing it with others

A shortlist for a team or client carries clip ids and descriptions, never
links: links are private and expire. The user downloads the clips and shares
the finished video.
