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

## Performance report: 30,000 hands, $15–$100 spread

Run on 2026-12-18 with the engine in `bjopt.cpp` (commit be33864), unchanged. A separate harness included the file and recorded every hand.

### Summary

The optimized spread won **$4,687.50 over 30,000 hands**: $10,000 grew to $14,687.50. That is **$4.69 an hour** over 1,000 hours of play at 30 hands an hour. The 30,000 hands took **9.2 ms** of compute.

| Measure | Result |
| --- | --- |
| Bet spread, true count 0 / +1 / +2 / +3 / +4 / +5 / +6 | $15 / $15 / $25 / $40 / $75 / $75 / $100 |
| Net result | +$4,687.50 |
| Win rate | $4.69 per hour; $15.63 per 100 hands |
| Player edge on money wagered | +0.65% ($716,940 wagered) |
| Average bet | $23.90 |
| Standard deviation | $191 per hour; $6,051 over the whole run |
| Deepest drawdown | $7,107.50 (bankroll low $3,515 at hand 8,516) |
| Hands won / lost / pushed | 13,016 / 14,205 / 2,779 |
| Run's rank among 1,000 repeat sessions | 48th percentile, an ordinary result |

The spread was picked with the program's own rule: the spread that doubles the bankroll in the fewest hands, keeping the chance of going broke first at 5% or less. It goes broke before doubling 4.9% of the time and takes 51,100 hands (about 1,700 hours) on average to double $10,000. The search was stopped early on request: 119 of the 3,003 spreads got the full 2,000-trial check.

### Setup

| Setting | Value |
| --- | --- |
| Decks | 6 |
| Cut card | 2 decks behind (about 67% penetration) |
| Dealer | Stands on soft 17 |
| Blackjack pays | 3:2 |
| Double after split | No |
| Max splits | 1 |
| Surrender | No |
| Insurance | Taken at true count +3 or higher |
| Counting system | Hi-Lo, true count floored and capped at +6 |
| Bet spread allowed | $15 minimum to $100 maximum |
| Starting bankroll | $10,000 (assumed: 100 maximum bets) |
| Hands simulated | 30,000 |
| Pace | 30 hands per hour, so 30,000 hands = 1,000 hours |

The game rules are the program's defaults.

### P&L

![Cumulative P&L over 30,000 hands](report/pnl.png)

The run ended close to its expected result, but only after a long losing stretch. It was down $6,485 by hand 8,516 (284 hours). It first got back to break-even at hand 19,750 and stayed ahead from hand 24,250.

### Range of outcomes: 1,000 repeat sessions

![Distribution of 1,000 sessions of 30,000 hands](report/sessions.png)

The single run is a typical outcome. Across 1,000 repeat sessions:

- The average result was +$4,798, an edge of 0.68% on money wagered.
- 19.9% of sessions lost money.
- 2.9% went broke (the program stops when the bankroll is below 8 × the bet).
- Half of the sessions dipped at least $2,098 below the start along the way, and 16% fell $5,000 or more.

The expected win equals one standard deviation only after about 50,000 hands (1,667 hours). At 30,000 hands, luck still decides the result for about 1 player in 5.

### Results by true count

![P&L by true count](report/true-count.png)

The 29% of hands played at true count +2 or higher took 54% of the money wagered and returned +$7,485. Hands at 0 and +1, all at the $15 minimum, lost $2,797.50 (−0.84%), about the house edge for these rules.

The +4 bucket's +$4,125 is about one standard deviation above its expected value, so this run leaned on luck there. The losses at +5 are well within the roughly $2,300 swing expected over 717 hands at $75.

### Time

The 30,000 hands equal 1,000 hours at a table, or 125 eight-hour days. The simulation itself took 9.2 ms. Almost all of the 26 minutes of compute went into finding the spread.

| Step | Work | Compute time |
| --- | --- | --- |
| Spread search, stage 1 | 3,003 spreads (bets of 15, 20, 25, 30, 40, 50, 60, 75, 100), 200 trials each, 8 processes; spreads averaging over 60,000 hands to double, or going broke in more than 10% of trials, were dropped early | 751 s |
| Spread search, stage 2 | 56 fastest candidates rechecked with 2,000 trials each | 214 s |
| Spread search, stage 3 | Safer candidates rechecked with 2,000 trials; stopped on request after 63 of 86 | About 9 min |
| The 30,000-hand run | 1,560 shoes, every hand recorded | 0.0092 s |
| 1,000 repeat sessions of 30,000 hands | 30 million hands, 8 processes | 1.43 s |
| Simulated playing time | 30,000 hands at 30 per hour | 1,000 hours |

The 30,000 hands came from 1,560 shoes, about 19 hands each. That is low because the program leaves a shoe as soon as the true count reaches −1.

The 200-trial screen was too optimistic. Its leaders went broke 8–12% of the time when rechecked with 2,000 trials. The chosen spread is the best one confirmed, not a guaranteed optimum.

### Caveats

The results describe `bjopt.cpp` as written. Several behaviours in the engine move the edge away from a real casino game.

| Area | What the code does | Effect on results | Location |
| --- | --- | --- | --- |
| Leaving the shoe | Stops playing and reshuffles a fresh shoe whenever the true count reaches −1 | Skips most negative-count hands. At 30 hands/hour this assumes instant table changes | `doShoe`, loop condition `cnt > -1` |
| Dealer peek | With a 10 up, the hole card is never checked for blackjack. With an ace up it is checked only when insurance is on | Doubles and splits lose two bets against a dealer blackjack; lowers the edge | `doRound` |
| Hard 12 vs 2 or 3 | `if (j == 2 && j == 3)` is never true, so 12 stands against 2 and 3 | Small loss against basic strategy (hit is correct) | `main`, hit/stand table |
| 9,9 split | Splits against 7, but not against 2 | Small loss (correct: split 2–6, 8, 9; stand against 7) | `main`, split table |
| Insurance check | Sits inside the per-hand loop, so after a split it can charge a second insurance bet | Rare; slightly lowers results | `doRound` |
| Surrender lookup | Indexes by dealer total, not the upcard | None here (surrender is off); wrong if turned on | `doRound` |
| True count | Integer division by whole decks left, capped at +6 | Coarser bet ramp than a fractional true count | `tc()` |

Recommendations:

1. Fix the dealer peek and the two strategy-table errors, then rerun.
2. Make leaving the shoe optional, or add a back-counting time cost.
3. Use fractional true counts so the ramp can bet into +1.5.
4. Plan with the 1,000-session range above, not the single run.
