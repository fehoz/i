# henux

henux checks version strings for calver baseline problems and prints a short, stable report you can diff in CI.

henux - calver baseline for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Running it

```sh
npx henux sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
henux [note] version #1: numeric pre-release identifiers compare numerically, others 
henux [pass] version #2: build metadata after + is ignored for precedence
henux [note] version #3: pre-release versions sort before the release with the same c
henux [repair] version #4: a leading v is common in tags but not part of the semver gra
henux [pass] version #5: leading zeros in numeric fields are invalid
henux [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
henux [pass] version #7: numeric pre-release identifiers compare numerically, others 
henux [note] version #8: build metadata after + is ignored for precedence
henux [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
