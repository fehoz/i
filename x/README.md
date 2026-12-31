# dozum

dozum is a Python utility that inspects TLS certificates for ski metrics issues and returns a precise exit code.

dozum - ski metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m dozum sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
dozum [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
dozum [note] certificate #2: public certificate lifetimes are capped and keep getting sho
dozum [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
dozum [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
dozum [pass] certificate #5: intermediate certificates must be sent by the server; client
dozum [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
dozum [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
dozum [note] certificate #8: public certificate lifetimes are capped and keep getting sho
dozum [note] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
