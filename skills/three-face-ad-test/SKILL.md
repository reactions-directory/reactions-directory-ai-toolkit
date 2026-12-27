---
name: three-face-ad-test
description: Plan a UGC ad creative test that keeps one hook and changes only the face, using three Reactions Directory clips. Use when the user wants to test ad creatives or hooks for Facebook ads, Instagram ads, TikTok ads or YouTube Shorts, compare faces or reactions, or refresh an ad that has stopped working.
---

# Three-face ad test

Same words, same edit, same offer, three faces. If only the face changes, a
difference in results can be put down to the face.

## Steps

1. **Fix what stays the same.** Write down the hook line, the length of the
   opening, what follows it, the call to action, the audience and the budget.
   Ask for what is missing.
2. **Choose what to vary.** Pick one:
   - **Face:** one reaction and gesture, three creators.
   - **Reaction:** one creator, three reactions. Check with `search_clips`
     that this creator has all three.
   Do not vary both in one test.
3. **Find the clips.** Use `search_clips` with the same filters for each. Keep
   lengths within half a second of each other, and settings similar.
4. **Write the plan:**

   | Version | Clip | Creator | Reaction | Length | On-screen text |
   |---|---|---|---|---|---|
   | A | | | | | same line |
   | B | | | | | same line |
   | C | | | | | same line |

5. **Say how to read it.** Name one measure before the test starts, normally
   the share of people still watching after three seconds. Give each version
   the same budget and time. Small differences on few views mean nothing yet.
6. **Download the three clips** with `get_download_links` when the user agrees.

## What not to promise

Do not predict which face will win or quote typical results. The library has no
performance data.
