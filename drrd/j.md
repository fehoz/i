# vuvun

vuvun exists because credential lineage on URLs kept going wrong in our scripts.

vuvun - credential lineage for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m vuvun sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
vuvun [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
vuvun [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vuvun [note] URL #3: query parameter order is not significant to most servers but
vuvun [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
vuvun [pass] URL #5: default ports (80, 443) are usually dropped in canonical for
vuvun [note] URL #6: internationalized domain names are compared in punycode form
vuvun [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
vuvun [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vuvun [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vuvun only handles credential lineage for URLs. Anything else is left to other tools.
