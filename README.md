# Free chess puzzles dataset: 1,209,465 chess.com tactics

1,209,465 chess tactics puzzles from chess.com, free to download as JSON or CSV.
Every puzzle has its position (FEN), the solution moves, a rating and a pass
rate, and 79% also have the average solve time. Use it to practise at your rating, build a puzzle
trainer, or as training data.

**Download:** [latest release](https://github.com/IchNukeDichWeg/chess.com-puzzles/releases/latest)
(`puzzles-json.zip` or `puzzles-csv.zip`). If you want to see the format first,
`puzzles_sample.json` and `puzzles_sample_by_fen.csv` in this repo hold 1,000
puzzles each.

## Why

Chess.com gives free accounts 3 puzzles per day and puts the rest behind
Premium. The puzzles come from games people played, and the ratings come from
the people who solve them. I don't think that belongs behind a paywall, so I
collected them through the same API the puzzle pages use.

This release contains the rated tactics set only. The daily puzzles (which
chess.com publishes for free anyway, and can be found [here](https://github.com/samuraitruong/chess.com-daily-puzzle))
are not included, so every entry here has a numeric id, a rating, and a solution
in the same encoding.

## Files

Same content in two shapes:

| file | size | keyed by |
|---|---|---|
| `puzzles.json` | ~1.30 GB | puzzle id |
| `puzzles_by_fen.csv` | ~967 MB | position (`fen3`) |

Each is zipped in the release: `puzzles-json.zip` (~297 MB) and
`puzzles-csv.zip` (~268 MB).

CSV columns:

```
fen3,id,rating,initialFen,tcnMoveList,colorOfUser,pgn,passRate,averageSeconds,gameLiveId,gameId
```

A JSON entry looks like this:

```json
"1322993": {
  "id": 1322993,
  "fen3": "2r3k1/p4ppp/3p4/8/1P1qpP2/P6P/3B2P1/3Q1RK1 w -",
  "initialFen": "2r3k1/p4ppp/3p4/8/1P1qpP2/P6P/3B2P1/3Q1RK1 w - - 1 23",
  "tcnMoveList": "fnCunm6cdculgpBDowDnmnl{",
  "colorOfUser": "black",
  "rating": 3554,
  "passRate": 27.3,
  "averageSeconds": 85,
  "attemptCount": 1411,
  "gameLiveId": 12572304173,
  "gameId": null,
  "pgn": "[Event \"?\"]\n..."
}
```

The 256,567 puzzles added in v3 come from Puzzle Rush, which sends less data.
They have no `averageSeconds`, `gameLiveId` or `gameId`. Their `passRate` is
not comparable with the older puzzles: for the same puzzle, Puzzle Rush usually
reports a higher value.

Three things to know before parsing:

- `fen3` is the first three fields of a FEN: the board, side to move, and
  castling rights. No en passant square, no move counters. To look a position
  up, cut your FEN down to its first three fields
  (`fen3 = " ".join(fen.split()[:3])`).
- `tcnMoveList` is chess.com's TCN move encoding, not SAN or UCI. Two
  characters per move; decoder below. The full PGN is in the `pgn` column if
  you'd rather parse that instead.
- The `pgn` field contains real newlines. Any proper CSV parser handles the
  quoting; `split("\n")` does not.

## Loading it

```python
import json

puzzles = json.load(open("puzzles.json"))   # dict keyed by id, as a string
p = puzzles["1322993"]
print(p["initialFen"], p["rating"], p["passRate"])
```

The JSON is about 1.3 GB, so loading it whole needs a lot of memory. The CSV can
be streamed a row at a time instead:

```python
import csv

with open("puzzles_by_fen.csv", newline="") as f:
    for row in csv.DictReader(f):
        if 1500 <= int(row["rating"]) < 1600:
            print(row["initialFen"], row["tcnMoveList"])
```

## Decoding TCN

Each move is two characters: a from-square and a to-square, plus a promotion
piece when the to-character runs past the board. This turns a `tcnMoveList`
into a list of moves like `f1f2`, `e4e3`, ..., `d2c1q`:

```python
TCN = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!?{~}(^)[_]@#$"

def decode_tcn(tcn):
    moves = []
    for i in range(0, len(tcn), 2):
        a = TCN.index(tcn[i])
        b = TCN.index(tcn[i + 1])
        promo = ""
        if b > 63:                       # promotion: b encodes the piece + which file
            promo = "qnrbk"[(b - 64) // 3]
            b = a + (-8 if a < 16 else 8) + ((b - 64) % 3) - 1
        frm = TCN[a % 8] + str(a // 8 + 1)   # e.g. "f1"
        to = TCN[b % 8] + str(b // 8 + 1)
        moves.append(frm + to + promo)       # UCI-style, e.g. "d2c1q"
    return moves

# decode_tcn("fnCunm6cdculgpBDowDnmnl{")
# -> ['f1f2', 'e4e3', 'f2e2', 'c8c1', 'd1c1', 'e3d2',
#     'g1h2', 'd4f4', 'g2g3', 'f4f2', 'e2f2', 'd2c1q']
```

The moves alternate sides starting from `colorOfUser`'s opponent. The first
move is the setup move played *into* the puzzle position, then the solver's
reply, and so on. Feed them to any board library (python-chess, chess.js) from
`initialFen` to replay the line.

## Ratings

```
  100-299  ####                                            29,525
  300-499  #####                                           31,112
  500-699  #######                                         45,275
  700-899  ##############                                  90,662
 900-1099  ##################################             227,635
 1100-1299  ############################################## 306,044
 1300-1499  #########################                      163,009
 1500-1699  ###############                                 98,802
 1700-1899  ##########                                      69,092
 1900-2099  #########                                       60,864
 2100-2299  #####                                           36,359
 2300-2499  ###                                             19,718
 2500-2699  ##                                              12,839
 2700-2899  ##                                              11,630
 2900-3099  #                                                3,943
 3100-3299  #                                                1,653
 3300-3499  #                                                  792
 3500-3699  #                                                  326
 3700-5047  #                                                  185
```

1,209,465 puzzles, median 1220. About half of them are rated below 1200 and 97% below
2400, which is where most players are, so that's where the puzzles pile up.
Ratings shift as more people attempt a puzzle, so these are a snapshot from
December 2026.

Ratings run from 100 to 5047, but the highest handful are freshly generated
puzzles with few or no attempts yet, so those numbers are provisional. The
hardest puzzle with at least 100 attempts is rated 4600. If you
want only settled ratings, filter on `attemptCount`.

## Related

- Daily puzzles: [samuraitruong/chess.com-daily-puzzle](https://github.com/samuraitruong/chess.com-daily-puzzle)
- Lichess puzzles: Lichess publishes its own open puzzle database at
  [database.lichess.org](https://database.lichess.org/#puzzles)
