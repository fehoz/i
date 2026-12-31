# wosiv

wosiv is a TypeScript utility that inspects measured quantities for kilo review issues and returns a precise exit code.

wosiv - kilo review for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx wosiv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
wosiv [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
wosiv [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
wosiv [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
wosiv [pass] quantity #4: dimensionless ratios still need a stated base to compare
wosiv [note] quantity #5: the abbreviation m can mean metre or minute depending on con
wosiv [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
wosiv [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
wosiv [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
wosiv [pass] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wosiv only handles kilo review for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
