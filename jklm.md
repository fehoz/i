# diril

diril exists because coercion sweep on YAML documents kept going wrong in our scripts.

diril - coercion sweep for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx diril sample.yaml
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: a document can hold several streams separated by ---. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
diril [pass] document #1: a document can hold several streams separated by ---
diril [note] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
diril [repair] document #3: tabs are not allowed for indentation, only spaces
diril [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
diril [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
diril [note] document #6: anchors and aliases can expand exponentially (the billion la
diril [repair] document #7: a document can hold several streams separated by ---
diril [repair] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
diril [note] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
