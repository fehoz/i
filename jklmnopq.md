# kolac

I wrote kolac after the third time pkcs12 health in TLS certificates broke a release; it is one Python file.

kolac - pkcs12 health for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m kolac sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
kolac [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
kolac [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
kolac [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
kolac [repair] certificate #4: intermediate certificates must be sent by the server; client
kolac [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
kolac [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
kolac [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kolac only handles pkcs12 health for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
