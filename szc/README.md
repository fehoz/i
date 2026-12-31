# dajiw

dajiw is a Python utility that inspects TOML files for localdate quota issues and returns a precise exit code.

dajiw - localdate quota for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dajiw sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
dajiw [note] table #1: inline tables cannot span multiple lines in TOML 1.0
dajiw [note] table #2: dotted keys and table headers can define the same table in c
dajiw [pass] table #3: local date-times carry no offset and are easy to misread as 
dajiw [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
dajiw [note] table #5: integers are 64-bit, so larger values must be strings
dajiw [pass] table #6: a table cannot be defined twice, even with the same keys
dajiw [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
dajiw [note] table #8: dotted keys and table headers can define the same table in c
dajiw [pass] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
