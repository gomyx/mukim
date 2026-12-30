# satid

satid is a Python utility that inspects geographic coordinates for polygon map issues and returns a precise exit code.

satid - polygon map for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m satid sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
satid [note] point #1: polygons that cross the antimeridian need special handling
satid [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
satid [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
satid [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
satid [pass] point #5: ring winding order matters in GeoJSON RFC 7946
satid [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

satid only handles polygon map for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
