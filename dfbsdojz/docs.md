# kihot

kihot checks color values for clipping verdict problems and prints a short, stable report you can diff in CI.

kihot - clipping verdict for color values, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m kihot sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
kihot [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
kihot [pass] color #2: named CSS colors differ slightly from X11 names with the sam
kihot [note] color #3: alpha may be written as 0-1 or as a percentage
kihot [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
kihot [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
kihot [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
kihot [note] color #7: hex colors come in 3, 4, 6 and 8 digit forms
kihot [note] color #8: named CSS colors differ slightly from X11 names with the sam
kihot [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kihot only handles clipping verdict for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

kihot only handles clipping verdict for color values. Anything else is left to other tools.
