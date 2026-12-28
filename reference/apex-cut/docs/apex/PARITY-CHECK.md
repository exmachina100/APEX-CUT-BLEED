# Side-by-side check: CapCut and VN

Checked 2026-12-28. Apex Cut made ten reference edits in the real app through its commands, exported each one, and the
files were looked at. CapCut and VN did not run on the build computer: their columns are from their own pages and from
reviews, so this is a check of features and results, not a race.

| # | Reference edit | CapCut | VN | Apex Cut | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | Velocity edit: 8 clips, cut on the beat, slow hits, zoom and flash | Yes | Partial: speed curves and beat marks | Yes | Good |
| 2 | Picture in picture with a green screen | Yes | Yes | Yes | Good; the key color must be picked from the picture |
| 3 | Talking head: silence cut, word captions, music lower | Yes | Partial: captions | Yes | Fixed: a caption held the end of one sentence and the start of the next |
| 4 | 16:9 to 9:16, the subject stays in the picture | Yes | No | Yes | Good |
| 5 | Split screen in a tall video | Yes | No | Yes | Fixed: three parts were narrow columns, now they are rows |
| 6 | Photo show with music, title and transitions | Yes | Yes | Yes | Fixed: text began in the middle; five photos needed five commands |
| 7 | Lyrics on the beat | Yes | No | Yes | Good |
| 8 | Template: other clips and words, same cuts | Yes | Yes | Yes | Good |
| 9 | Color look, heart mask, blurred background, adjust layer | Yes | Partial | Yes | Good |
| 10 | Reverse, freeze, slow motion at 60 fps, GIF | Yes | Partial | Yes | Good |

All ten: a song that is longer than the picture gives a black end. The export page now says so.

## What they have and the app does not show yet

- **Edit by words** (CapCut: transcript-based editing). The engine has it (`transcript.extract`, `removeFillers`,
  `removePauses`). It needs a screen: Page 2, `WitnessWords`.
- **Find words in the media** (CapCut: smart search). The engine finds spoken words (`transcript.search`). It needs a
  screen: Page 2, `WitnessWords`. To find objects and people it needs a vision model: not planned yet.

Left out on purpose: a stock library, cloud projects, a login, retouch of faces and bodies (P2), HDR export (P2).
