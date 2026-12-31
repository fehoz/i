# puxeh

puxeh exists because append coverage on TOML files kept going wrong in our scripts.

puxeh - append coverage for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m puxeh sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
puxeh [repair] table #1: dotted keys and table headers can define the same table in c
puxeh [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
puxeh [pass] table #3: a table cannot be defined twice, even with the same keys
puxeh [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
puxeh [repair] table #5: integers are 64-bit, so larger values must be strings
puxeh [note] table #6: local date-times carry no offset and are easy to misread as 
puxeh [note] table #7: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

puxeh only handles append coverage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
