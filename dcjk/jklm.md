# hefep

hefep exists because sunset lineage on dates and durations kept going wrong in our scripts.

hefep - sunset lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hefep sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, the IANA time zone database changes several times a year.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
hefep [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
hefep [note] timestamp #2: the IANA time zone database changes several times a year
hefep [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
hefep [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
hefep [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
hefep [note] timestamp #6: adding a month to January 31 has no single right answer
hefep [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
hefep [repair] timestamp #8: the IANA time zone database changes several times a year
hefep [repair] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
