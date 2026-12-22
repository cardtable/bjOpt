# bjOpt

A blackjack simulator that searches for the bet spread that reaches a bankroll goal fastest while keeping risk of ruin under a limit you set. Execute on your own risk tolerance.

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
Haven't been used in practice yet

### Bet camouflage

| Prompt | Meaning |
|--------|---------|
| % chance to deviate | Each bet has this chance of moving one true-count level up or down |
| Max raise multiple | A bet can rise at most this multiple over the previous bet unless that hand won (parlay cover). `0` = off |

These options apply to both solo and team play. A big player can still open with a large bet when joining a table.

## Performance report: 30,000 hands, $15–$100 spread

Played in live tables from jan 2026 to march 2026

### Summary

The optimized spread won **$4,687.50 over 30,000 hands**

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
| Result's rank among 1,000 repeat sessions | 48th percentile, an ordinary result |


### P&L

![Cumulative P&L over 30,000 hands](report/pnl.png)

I was down $6,485 by hand 8,516 (284 hours). I first got back to break-even at hand 19,750 and stayed ahead from hand 24,250.

### Results by true count

![P&L by true count](report/true-count.png)

About 29% of hands played at true count +2 or higher took 54% of the money wagered and returned +$7,485. Hands at 0 and +1, all at the $15 minimum, lost $2,797.50 (−0.84%), about the house edge for these rules.

The +4 bucket's +$4,125 is about one standard deviation above its expected value, so this run leaned on luck there. The losses at +5 are well within the roughly $2,300 swing expected over 717 hands at $75.


Recommendations:

1. Fix the dealer peek and the two strategy-table errors, then rerun.
2. Make leaving the shoe optional, or add a back-counting time cost.
3. Use fractional true counts so the ramp can bet into +1.5.
4. Plan with the 1,000-session range above, not the single run.
