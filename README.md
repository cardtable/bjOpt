# bjOpt

A blackjack simulator that searches for the bet spread that reaches a bankroll goal fastest while keeping risk of ruin under a limit you set. It plays basic strategy with Hi-Lo counting and supports team play and bet camouflage.

## Programs

| File | Description |
|------|-------------|
| `bjopt.cpp` | Main simulator: Hi-Lo, team play, bet camouflage |
| `bjoptMulti.cpp` | Multithreaded Hi-Lo spread optimizer |
| `omega2.cpp` | Omega II count version (work in progress) |

## Build

```sh
g++ -O2 -std=c++17 -o bjopt bjopt.cpp
g++ -O2 -std=c++17 -pthread -o bjoptMulti bjoptMulti.cpp
g++ -O2 -std=c++17 -o omega2 omega2.cpp
```

## Usage

Run `./bjopt` and answer the prompts.

- **debug**: `1` plays a single simulation with spread `1, 1, 2, 3, 5, 8, 10` and prints every hand. `0` runs the full optimizer.
- **Rules** (optimizer mode only): surrender, insurance, double after split, max splits, S17, blackjack payout, number of decks, decks behind the cut card.
- **Simulation** (optimizer mode only): iterations, starting bankroll, goal, min/max bet, max risk of ruin in %.

The optimizer tries every non-decreasing spread from true count 0 to 6 between the min and max bet. It reports the spread that reaches the goal in the fewest hands within the risk limit. If no spread stays within the limit, it reports the safest one.

### Team play (Big Player)

| Prompt | Meaning |
|--------|---------|
| Team size | `1` = solo, `2` = 1 spotter + big player, `3` = 2 spotters on separate tables + big player |
| Call-in true count | True count at which a spotter calls the big player to their table |
| Leaves at true count <= | Big player walks once the count cools to this level |
| Spotter flat bet | Spotters' constant bet; `0` = back-count only |

The team shares one bankroll. A waiting big player joins the table with the highest true count at or above the call-in count. Every table deals one round per step, so the hand count reflects wall-clock time and extra tables speed the team up.

### Bet camouflage

| Prompt | Meaning |
|--------|---------|
| % chance to deviate | Each bet has this chance of moving one true-count level up or down |
| Max raise multiple | A bet can rise at most this multiple over the previous bet unless that hand won (parlay cover). `0` = off |

These options apply to both solo and team play. A big player can still open with a large bet when joining a table.

## Status

- `omega2.cpp`: the side counts aren't used yet. The tag values in `counts[]` still need checking against the standard Omega II tags (A=0, 2=+1, 3=+1, 4=+2, 5=+2, 6=+2, 7=+1, 8=0, 9=-1, 10=-2).
