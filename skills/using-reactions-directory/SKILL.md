---
name: using-reactions-directory
description: Reference for the Reactions Directory library of UGC-style reaction clips and its eight tools. Use when the user mentions reactions.directory, wants ready-made reaction videos or UGC b-roll for Facebook ads, Instagram Reels, TikTok or YouTube Shorts, or a search, preview, download or zip does not go as expected.
---

# Using Reactions Directory

Reactions Directory (reactions.directory) is a library of short, UGC-style
reaction clips for Facebook ads, Instagram Reels, TikTok and Shorts: vertical 9:16 video of one
person reacting, without on-screen text, mostly 1 to 10 seconds and mostly
silent. The clips are AI-generated and already made. The tools find and deliver
them. They do not generate, edit or publish video.

## The eight tools

| Tool | What it does | Counts toward a daily limit? |
|---|---|---|
| `get_account` | Plan status, today's usage, limits | No |
| `list_facets` | Every filter value with its number of clips | No |
| `search_clips` | Find clips | No |
| `get_clip` | All details of one clip, with a still image | No |
| `preview_clip` | Link that plays one clip | When the link is opened |
| `get_download_links` | Download links for up to 25 clips | When a link is opened |
| `list_bundles` | Zip bundles by reaction, creator and format | No |
| `get_bundle_link` | Link to one zip part | When the link is opened |

All eight only read. None can change the account.

## Searching

- Filters combine with AND, so each one narrows the result. Start with one or
  two and add more only if there are too many matches.
- `emotion` is the main reaction. `secondary` is another reaction in the same
  clip. `gesture`, `attitude` and `commercial_fit` describe how it is played
  and what it suits.
- Filter values must be exact. An unknown value returns an error that names
  similar ones; `list_facets` with a `group` returns the full list.
- `query` matches words in the description, title and labels. Every word must
  appear, so use one to three: "covers mouth", not a whole sentence.
- For "under three seconds" set `max_duration` to 2.99.
- Results come in library order, not by quality. To offer different faces,
  fetch 25 or more and choose across creators.
- `detail: "full"` adds tags, gestures and marketing uses, for up to 25 clips.

## Links

- Preview, download and zip links are private to the account and stop working
  after 15 minutes. Create them when the user is ready to open them, and make
  new ones if they expire.
- Give links only to the user, in the conversation. Do not put them in posts,
  documents, tickets, code or anything else other people can open.

## Before many downloads

Each opened download link can count toward a daily limit. Before fetching more
than five clips, say how many there are and ask. `get_account` shows what is
left today.

## When something is refused

| Message | Meaning |
|---|---|
| No active plan | The account is connected but its plan is not active. Say so. |
| Not included in this account's plan | Usually zip bundles. Offer single downloads, up to 25 per call. |
| Too many requests | Wait a minute, then continue. |
| Sign-in is not valid | The user connects again in their app. |

State what is missing in one sentence and carry on with what still works.
Do not suggest buying or changing a plan. For account questions, the user can
write to support@reactions.directory.
