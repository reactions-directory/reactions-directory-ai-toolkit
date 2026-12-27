---
name: tiktok-slideshow
description: Plan a TikTok slideshow or Instagram carousel with reaction faces taken as still frames from Reactions Directory clips. Use when the user wants a photo-mode slideshow, swipe post or carousel with a face on the hook slide, slide text, or frames to export.
---

# TikTok slideshow with reaction faces

A slideshow is a set of still images people swipe through: TikTok photo mode or
an Instagram carousel. The library holds video clips, so each face is a frame
the user saves from a clip. This skill plans the slides; it does not make images.

## Steps

1. **Get the idea.** Topic, audience, the one thing to remember, and the number
   of slides. Use 6 if the user does not say.
2. **Write the slides first.** One thought on each, 12 words at most:

   | Slide | Job | Face |
   |---|---|---|
   | 1 | The hook: a claim, question or surprise | The strongest reaction |
   | 2 to 4 | One step or reason on each | A face only where the mood changes |
   | 5 | The turn: result or proof | `amazed`, `impressed` or `happy` |
   | 6 | What to do next | None, or a calm smile |

3. **Find the faces** with `search_clips`, 25 at a time. Keep one creator for a
   story, or a different one on each slide for a list. Use
   `include_thumbnails: true` if the app can show images.
4. **Say which frame to save.** `get_clip` returns `peak_second`, the moment the
   reaction is strongest. If it is null, suggest the middle of the clip.
5. **Hand over the plan:** slide number, text, clip id, frame time, and where the
   text goes so that it does not cover the face.
6. **Download the chosen clips** with `get_download_links` when the user agrees.
   They pause at the given time in any video editor and export the frame. The
   thumbnails are too small to use as slides.

## Check before posting

- Do not write text that makes the person a named customer or an endorser.
- The faces are AI-generated. TikTok and Instagram have rules on labelling
  realistic AI images, so the user should check them.
