# pasos

pasos is a Python utility that inspects TOML files for timezone findings issues and returns a precise exit code.

pasos - timezone findings for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m pasos sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
pasos [repair] table #1: local date-times carry no offset and are easy to misread as 
pasos [pass] table #2: dotted keys and table headers can define the same table in c
pasos [repair] table #3: a table cannot be defined twice, even with the same keys
pasos [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
pasos [repair] table #5: integers are 64-bit, so larger values must be strings
pasos [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pasos only handles timezone findings for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
