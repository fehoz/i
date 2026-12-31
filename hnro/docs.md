# libaj

libaj is a TypeScript utility that inspects dates and durations for dtstart survey issues and returns a precise exit code.

libaj - dtstart survey for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx libaj sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
libaj [pass] timestamp #1: adding a month to January 31 has no single right answer
libaj [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
libaj [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
libaj [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
libaj [pass] timestamp #5: the IANA time zone database changes several times a year
libaj [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
libaj [pass] timestamp #7: adding a month to January 31 has no single right answer
libaj [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
