# jotux

jotux checks dates and durations for sunday review problems and prints a short, stable report you can diff in CI.

jotux - sunday review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx jotux sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
jotux [repair] timestamp #1: adding a month to January 31 has no single right answer
jotux [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
jotux [note] timestamp #3: the IANA time zone database changes several times a year
jotux [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
jotux [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
jotux [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
jotux [repair] timestamp #7: adding a month to January 31 has no single right answer
jotux [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jotux only handles sunday review for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
