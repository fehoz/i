# wehab

wehab is a Python utility that inspects geographic coordinates for easting catalog issues and returns a precise exit code.

wehab - easting catalog for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/i/releases) and [wiki](https://github.com/fehoz/i/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wehab sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
wehab [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
wehab [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
wehab [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
wehab [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
wehab [note] point #5: polygons that cross the antimeridian need special handling
wehab [repair] point #6: ring winding order matters in GeoJSON RFC 7946
wehab [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
wehab [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
wehab [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
