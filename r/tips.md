# kovuh

I wrote kovuh after the third time stable hygiene in version strings broke a release; it is one TypeScript file.

kovuh - stable hygiene for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while build metadata after + is ignored for precedence.

## Running it

```sh
npx kovuh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
kovuh [repair] version #1: pre-release versions sort before the release with the same c
kovuh [pass] version #2: build metadata after + is ignored for precedence
kovuh [repair] version #3: numeric pre-release identifiers compare numerically, others 
kovuh [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
kovuh [repair] version #5: leading zeros in numeric fields are invalid
kovuh [repair] version #6: a leading v is common in tags but not part of the semver gra
kovuh [note] version #7: pre-release versions sort before the release with the same c
kovuh [repair] version #8: build metadata after + is ignored for precedence
kovuh [repair] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kovuh only handles stable hygiene for version strings. Anything else is left to other tools.
