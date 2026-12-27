---
name: check-plan-and-usage
description: Report the user's Reactions Directory plan status, today's clip downloads and previews, and what is left. Use when the user asks about their plan, limits, usage or remaining downloads, or before a large download.
---

# Check plan and usage

1. Call `get_account`.
2. Answer the question that was asked first, then add only what matters:
   - **Active?** `plan.active`. If false, search and downloads do not work.
   - **Left today:** `limit` minus `used`, for downloads and previews.
     `limit: null` means no daily limit. `limit: 0` means not included.
   - **Zip bundles:** `plan.zip_bundles_included`.
   - **Resets:** `usage_today.resets_at`, which is midnight UTC. Convert it to
     the user's local time if you know it.
   - **Renews or ends:** `plan.renews_at` or `plan.ends_at`, when present.
3. If a planned job needs more than what is left, say how many clips fit today
   and suggest which to take first.

## Good to know

- Searching, reading details and thumbnails never count. Creating a link does
  not count either; opening it does.
- The same limits apply to the website and to every connected app together.
- These tools cannot change, cancel or renew a plan. The user does that on their
  account page at https://www.reactions.directory/access/.
- Report facts. Do not recommend another plan.
