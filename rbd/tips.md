# ciqog

ciqog checks email addresses and headers for bcc listing problems and prints a short, stable report you can diff in CI.

ciqog - bcc listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m ciqog sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted.

## Sample output

```
ciqog [pass] address #1: plus addressing (user+tag) is supported by many providers bu
ciqog [pass] address #2: header lines must be folded under 998 characters
ciqog [pass] address #3: a valid syntax says nothing about whether the mailbox exists
ciqog [note] address #4: the local part is case-sensitive by spec but almost never in
ciqog [note] address #5: internationalized addresses need SMTPUTF8 support end to end
ciqog [repair] address #6: display names with commas must be quoted
ciqog [note] address #7: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ciqog only handles bcc listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
