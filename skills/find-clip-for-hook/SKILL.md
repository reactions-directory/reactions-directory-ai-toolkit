---
name: find-clip-for-hook
description: Match a hook line to UGC-style reaction clips from Reactions Directory. Use when the user has a hook, headline, script opening or idea for a UGC ad, Facebook ad, Instagram Reel, TikTok or Short and wants a shocked, skeptical, laughing or other face for the first seconds.
---

# Find a clip for a hook

A hook works when the face answers the line. Decide what the viewer should
feel first, then search for it.

## Steps

1. **Read the hook.** Name the feeling it needs and the moment it lands. If the
   user gave only a topic, ask for the line, or write two and let them choose.
2. **Choose the reaction.** Use this table as a start, not a rule.

   | The hook says | Try `emotion` | Also useful |
   |---|---|---|
   | A price, number or result that surprises | `shocked`, `amazed` | `commercial_fit: "price shock"` |
   | "You have been doing it wrong" | `skeptical`, `confused` | `commercial_fit: "product skepticism"` |
   | "I did not believe this until..." | `disbelief`, `skeptical` | `secondary: "impressed"` |
   | Something annoying everyone knows | `eye-rolling`, `bored` | `attitude: "unbothered"` |
   | An embarrassing story | `cringing`, `facepalm` | `gesture: "covering face"` |
   | A before and after | `surprised` | `commercial_fit: "before-and-after shock"` |
   | A happy ending or relief | `happy`, `smiling` | `commercial_fit: "satisfied customer"` |

3. **Search** with `search_clips`: the reaction, `max_duration` of 4 unless the
   user says otherwise, and `limit` 25. If fewer than five clips match, drop
   the narrowest filter and say so.
4. **Offer three to five** with different creators. For each: the id, creator,
   length, what happens, and one short reason it suits this line.
5. **Preview on request** with `preview_clip`. Opening the link counts as one
   preview.
6. **Download** the chosen clip with `get_download_links`.

## Keep it honest

Judge fit from the descriptions, and say that you have not watched the clips.
Do not write a line that presents the person in the clip as a real customer or
as endorsing a named product.
