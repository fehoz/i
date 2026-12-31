# lohej

lohej checks color values for gradient sample problems and prints a short, stable report you can diff in CI.

lohej - gradient sample for color values, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lohej sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
lohej [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
lohej [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
lohej [note] color #3: named CSS colors differ slightly from X11 names with the sam
lohej [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
lohej [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
lohej [repair] color #6: alpha may be written as 0-1 or as a percentage
lohej [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
lohej [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
lohej [pass] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lohej only handles gradient sample for color values. Anything else is left to other tools.
