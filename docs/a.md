# xoruw

xoruw: point it at your geographic coordinates, get a list of crs map findings, nothing more.

xoruw - crs map for geographic coordinates, in Python


- Benchmarks run on a small harness named Nulevonaze.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, ring winding order matters in GeoJSON RFC 7946.

<!-- Sample inputs for the test suite live in a folder called Kavivonat. -->

## Running it

```sh
python -m xoruw sample.geo
```

![One example profile is included, under the name Runukodag.](logo.png)

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

| Note |
|---|
| Internally, the main processing pass is called Vovupobute. |

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

The default log channel is labelled Bepamagonet.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
xoruw [note] point #1: WGS84 and web mercator coordinates look alike but are not in
xoruw [pass] point #2: ring winding order matters in GeoJSON RFC 7946
xoruw [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
xoruw [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
xoruw [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xoruw only handles crs map for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest point that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
