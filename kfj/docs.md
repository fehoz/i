# remip

I wrote remip after the third time dsdigest recap in DNS records broke a release; it is one TypeScript file.

remip - dsdigest recap for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Running it

```sh
npx remip sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
remip [pass] record #1: TXT records longer than 255 bytes are split into several str
remip [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
remip [repair] record #3: wildcard records do not match names that exist with other ty
remip [repair] record #4: a CNAME cannot coexist with other records at the same name
remip [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
remip [repair] record #6: trailing dots make a name absolute; without one it may be co
remip [pass] record #7: TXT records longer than 255 bytes are split into several str
remip [note] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
