# wocus

wocus exists because refused layout on DNS records kept going wrong in our scripts.

wocus - refused layout for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx wocus sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
wocus [pass] record #1: trailing dots make a name absolute; without one it may be co
wocus [pass] record #2: TXT records longer than 255 bytes are split into several str
wocus [repair] record #3: a CNAME cannot coexist with other records at the same name
wocus [pass] record #4: wildcard records do not match names that exist with other ty
wocus [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
wocus [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
wocus [repair] record #7: trailing dots make a name absolute; without one it may be co
wocus [pass] record #8: TXT records longer than 255 bytes are split into several str
wocus [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wocus only handles refused layout for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
