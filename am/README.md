# xocos

xocos checks TLS certificates for x25519 inventory problems and prints a short, stable report you can diff in CI.

xocos - x25519 inventory for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m xocos sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
xocos [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
xocos [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
xocos [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
xocos [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
xocos [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
xocos [note] certificate #6: intermediate certificates must be sent by the server; client
xocos [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
xocos [pass] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xocos only handles x25519 inventory for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
