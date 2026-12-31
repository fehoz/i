# wibub

wibub checks DNS records for subdomain overview problems and prints a short, stable report you can diff in CI.

wibub - subdomain overview for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wibub sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, TXT records longer than 255 bytes are split into several strings.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
wibub [note] record #1: trailing dots make a name absolute; without one it may be co
wibub [repair] record #2: TXT records longer than 255 bytes are split into several str
wibub [repair] record #3: a CNAME cannot coexist with other records at the same name
wibub [pass] record #4: wildcard records do not match names that exist with other ty
wibub [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
wibub [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
wibub [note] record #7: trailing dots make a name absolute; without one it may be co
wibub [pass] record #8: TXT records longer than 255 bytes are split into several str
wibub [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
