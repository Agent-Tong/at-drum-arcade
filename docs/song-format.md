# Song file format: lt-drum-song/1

This page shows how a song is described in a file. In version 1.4 the 73 songs are built into the game. Loading your own song file comes in version 2.0. The format is written down here so that families can see how it works.

One song is one JSON file.

```json
{
  "format": "lt-drum-song/1",
  "id": "rs1_example",
  "name": "Example Song",
  "artist": "Example Artist",
  "board": "Example Board 2024",
  "grade": 1,
  "bookNo": 3,
  "timeSig": "4/4",
  "tempo": 120,
  "grid": 16,
  "bars": 40,
  "video": { "exam": "AAAAAAAAAAA", "by": "Channel name", "title": "Exact video title", "bar1": 5.60, "bpm": 120.02, "startAt": 5.60 },
  "sections": [
    { "name": "Verse groove", "from": 1, "to": 8, "desc": "Bars 1-8: what to play." },
    { "name": "Chorus", "from": 9, "to": 32, "desc": "Bars 9-32: what to play." },
    { "name": "Ending", "from": 33, "to": 40, "desc": "Bars 33-40: what to play." }
  ],
  "unsureBars": [8],
  "freeFill": [ { "bar": 40, "fromPos": 9, "toPos": 16 } ],
  "notes": [ { "bar": 1, "pos": 1, "inst": "kick" }, { "bar": 1, "pos": 5, "inst": "snare", "rim": true }, { "bar": 9, "pos": 1, "inst": "kick" }, { "bar": 33, "pos": 1, "inst": "kick" } ]
}
```

## Fields

| field | meaning |
|---|---|
| `format` | Always `lt-drum-song/1`. |
| `id` | Letters, digits and `_`. 3 to 32 characters. Starts with a letter. Never change it later: progress is saved under this id. |
| `name`, `artist`, `board` | Text shown on the song card. |
| `grade` | A whole number from 0 to 8. Grade 0 is the first level (Debut or Initial). |
| `bookNo` | Optional. The song number in the exam book. Songs without it are listed after the songs that have one. |
| `timeSig` | `4/4` or `12/8`. A 12/8 song is played as 4 big beats per bar. |
| `tempo` | The printed tempo. |
| `grid` | How many positions one bar has: 8, 12, 16 or 24. |
| `bars` | How many bars the song has. |
| `video.exam` | The 11-character YouTube id of the video that plays with the song. |
| `video.bar1` | The second in the video where bar 1 starts. |
| `video.bpm` | The tempo measured in the video. It must be close to `tempo`. |
| `video.startAt` | Optional. Where the video starts. Default: `bar1`. |
| `sections` | 1 to 8 parts, in order, with no gaps, together covering bars 1 to `bars`. Each part becomes one stage. |
| `unsureBars` | Optional. Bars that are not fully sure. The game tells the player to check them against the book. |
| `freeFill` | Optional. Positions where the player plays a fill of their own. No notes may lie inside. |
| `notes` | One entry per note: `bar`, `pos` (1 to `grid`) and `inst`. Bar 0 is an unnumbered pickup bar and is left out of the stages. |

## Instruments

`crash`, `ride`, `hhClosed`, `hhOpen`, `hhPedal`, `snare`, `tom1`, `tom2`, `tom3`, `kick`.

Add `"rim": true` to a snare note for a cross-stick.

## Where a note falls

`beat = (bar - 1) x 4 + (pos - 1) x 4 / grid`. Beat 0 is bar 1, position 1.

## Rules

- No two notes with the same `bar`, `pos` and `inst`.
- Every section has at least one note.
- Other fields in the file are ignored.
