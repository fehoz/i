# fuxuv

fuxuv exists because lame outline on DNS records kept going wrong in our scripts.

fuxuv - lame outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fuxuv sample.dns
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
fuxuv [note] record #1: wildcard records do not match names that exist with other ty
fuxuv [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
fuxuv [repair] record #3: TXT records longer than 255 bytes are split into several str
fuxuv [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
fuxuv [note] record #5: a CNAME cannot coexist with other records at the same name
fuxuv [repair] record #6: trailing dots make a name absolute; without one it may be co
fuxuv [note] record #7: wildcard records do not match names that exist with other ty
fuxuv [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
fuxuv [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
