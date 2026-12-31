# qupik

qupik checks YAML documents for sorted rollup problems and prints a short, stable report you can diff in CI.

qupik - sorted rollup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: anchors and aliases can expand exponentially (the billion laughs pattern), while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qupik sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## What it catches

- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
qupik [note] document #1: anchors and aliases can expand exponentially (the billion la
qupik [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qupik [pass] document #3: tabs are not allowed for indentation, only spaces
qupik [repair] document #4: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qupik only handles sorted rollup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
