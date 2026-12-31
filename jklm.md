# ronup

ronup checks Dockerfiles for container tally problems and prints a short, stable report you can diff in CI.

ronup - container tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m ronup sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
ronup [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
ronup [note] instruction #2: a .dockerignore file controls what reaches the build context
ronup [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
ronup [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
ronup [note] instruction #5: build arguments declared before FROM are only visible to FRO
ronup [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
ronup [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
ronup [note] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ronup only handles container tally for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
