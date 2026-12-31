# bakup

bakup exists because schemeless rollup on URLs kept going wrong in our scripts.

bakup - schemeless rollup for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bakup sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
bakup [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
bakup [repair] URL #2: internationalized domain names are compared in punycode form
bakup [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
bakup [note] URL #4: query parameter order is not significant to most servers but
bakup [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bakup only handles schemeless rollup for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
