# gimaw

gimaw is a TypeScript utility that inspects DNS records for subdomain assay issues and returns a precise exit code.

gimaw - subdomain assay for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gimaw sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, wildcard records do not match names that exist with other types.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
gimaw [note] record #1: trailing dots make a name absolute; without one it may be co
gimaw [pass] record #2: wildcard records do not match names that exist with other ty
gimaw [pass] record #3: TXT records longer than 255 bytes are split into several str
gimaw [repair] record #4: a CNAME cannot coexist with other records at the same name
gimaw [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
gimaw [note] record #6: SPF allows at most 10 DNS lookups during evaluation
gimaw [pass] record #7: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
