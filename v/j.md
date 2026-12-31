# wefus

wefus is a TypeScript utility that inspects measured quantities for pint tally issues and returns a precise exit code.

wefus - pint tally for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx wefus sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
wefus [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
wefus [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
wefus [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
wefus [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
wefus [note] quantity #5: dimensionless ratios still need a stated base to compare
wefus [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
wefus [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
wefus [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
wefus [repair] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
