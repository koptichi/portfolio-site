# Design — portfolio in the Yoda style

## Colours
| Token | Hex | Use |
| --- | --- | --- |
| Blue | `#0F5FD6` | Hero and contact backgrounds, links, primary buttons |
| Navy | `#03173A` | Text, footer background, dark buttons |
| Orange | `#FF9B52` | Highlights behind key words, numbers, « Open to work » badge. Text on orange is always navy. |
| Tint | `#E1F3FF` / `#EEF5FF` | Light blue chips and panels |
| Page background | `#F7F9FC` | Light sections |
| Muted text | `#5B6B85` | Secondary text |
| Lines | `#DCE4F0` | Card borders, separators |

Blue backgrounds carry thin concentric rings drawn from the top-right corner:
`repeating-radial-gradient(circle at 100% 0%, rgba(255,255,255,0.07) 0 2px, transparent 2px 30px)`.

Never use WhatsApp green (`#25D366`).

## Fonts (Google Fonts)
- **Bricolage Grotesque** 800 — headings, numbers, card titles.
- **Mona Sans** 400–700 — everything else. Body text 16 px minimum.

## Components
- **Nav pill** — white, fully rounded, centred at the top of the blue hero, four links.
- **Orange highlight** — key words of the hero and contact titles sit on an orange rounded band.
- **Ticket card** — the photo card in the hero: white, rounded 28 px, slightly rotated (2°), dashed line near the bottom with a round notch on each side (the Yoda signature shape).
- **Project card** — white, 1 px border, radius 24 px, logo in a 56 px rounded square, title, tag chips, description, link with an arrow.
- **Experience row** — 56 px logo square, role, dates in blue on the right, company, one line.
- **Buttons** — fully rounded, 52 px high: white on blue, outline on blue, blue on white.
