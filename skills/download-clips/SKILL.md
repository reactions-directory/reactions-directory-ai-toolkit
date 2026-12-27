---
name: download-clips
description: Download UGC-style reaction clips the user has chosen from Reactions Directory, or a set by reaction, creator or format, as vertical MP4 files or zips. Use when the user says download, save, export or get the files for a Facebook ad, Instagram Reel, TikTok or Short, or asks for all clips of a kind.
---

# Download clips

## Decide between files and a zip

- **Chosen clips:** `get_download_links`, up to 25 ids per call.
- **A whole reaction, creator or format:** `list_bundles` shows the number of
  clips and parts and whether zips are included for this account. If they are,
  `get_bundle_link` returns one part at a time.
- **Zips not included:** offer the best matches as single files instead.

## Ask before a large download

For more than five clips, or any zip, tell the user first:

- how many files, or how many zip parts and clips;
- what it uses of today's limit, from `get_account`;
- the choice to take fewer.

Continue only after a clear yes. "Download all shocked clips" can mean hundreds
of files.

## Deliver

1. Create the links when the user is ready. They stop working after 15 minutes.
2. In a chat app, show each link with its file name.
3. In a coding tool, save to the folder the user names, or ask for one. Use the
   returned `filename`, download one after another, and check that each file is
   larger than zero bytes. Do not write the links to a file, a log or a commit.
4. Two zips can download at the same time. Wait for one before starting a third.
5. Finish with what was saved, where, and anything that failed.

If a link has expired, request a new one. If ids come back in `unknown`, list
them and offer to search again.
