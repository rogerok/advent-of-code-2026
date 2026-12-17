# Advent of Code 2026 in Flick

Solutions for all 12 days of [Advent of Code 2026](https://adventofcode.com/2026),
written in [Flick](https://flick-lang.dev/) 0.3.0. All 24 stars were collected.

The 2026 event has 12 days. Day 12's second part is the interactive
"Deliver the Supplies" finale; it has no computed answer of its own, so there
is no `part2` function for that day.

## Requirements

- Flick 0.3.0
- Node.js 24.18 or newer
- pnpm 12.16.1 (required by Flick's JavaScript toolchain)

Install Flick with its installer:

```sh
curl -fsSL https://flick-lang.dev/install.sh | sh
flick --version
```

Then install the project dependencies:

```sh
flick install
```

## Inputs

Advent of Code asks players not to share their puzzle inputs, so none are
included here. Download your own inputs from the site and save them under
`inputs/` (which is ignored by git), for example `inputs/day01.txt`.

## Run a day

```sh
flick run -- 1 inputs/day01.txt
```

The runner prints the answers for part 1 and, when it has one, part 2:

```text
Day 9, part 1: 7988213261
Day 9, part 2: 8711660565
```

Every source file is a pure module in `src/Aoc/`; `src/App/Main.fl` only
parses the day argument, reads the file and dispatches to the module.

## Tests

Each day's puzzle examples are tests:

```sh
flick test
```

The same checks as CI, including formatting and warnings-as-errors:

```sh
flick run ci
```

## Days

| Day | Puzzle | Source |
| ---: | --- | --- |
| 1 | Dusty Shed | [`Day01.fl`](src/Aoc/Day01.fl) |
| 2 | Fulminating Farmland | [`Day02.fl`](src/Aoc/Day02.fl) |
| 3 | Foggy Forest | [`Day03.fl`](src/Aoc/Day03.fl) |
| 4 | Perilous Pier | [`Day04.fl`](src/Aoc/Day04.fl) |
| 5 | Rhythmic Factory | [`Day05.fl`](src/Aoc/Day05.fl) |
| 6 | Obscured Airfield | [`Day06.fl`](src/Aoc/Day06.fl) |
| 7 | Lava Flows | [`Day07.fl`](src/Aoc/Day07.fl) |
| 8 | Word Pass | [`Day08.fl`](src/Aoc/Day08.fl) |
| 9 | Peaceful Parlor | [`Day09.fl`](src/Aoc/Day09.fl) |
| 10 | Icy Expanse | [`Day10.fl`](src/Aoc/Day10.fl) |
| 11 | Sprawling Warehouse | [`Day11.fl`](src/Aoc/Day11.fl) |
| 12 | Unfathomable Workshop | [`Day12.fl`](src/Aoc/Day12.fl) |

## A few implementation notes

- **Day 7** solves the coordinate constraints by fixed-point propagation and a
  small linear system when propagation alone is not enough.
- **Day 9** keeps bitmask domains per tile, narrows them with arc consistency
  and then rules out any tile that would close a loop before all tiles are
  connected.
- **Day 10** runs A* over the vector of robot positions in broadcast mode,
  using the largest robot-to-shelter distance as the heuristic.
- **Day 11** works backwards from the target item number and maintains the
  preimage as disjoint integer intervals.
- **Day 12** treats every room type as a weighted four-door graph and computes
  the next recursive level with Dijkstra, avoiding the enormous final grid.

