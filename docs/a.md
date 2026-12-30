# kaqep

kaqep is a Python utility that inspects geographic coordinates for datum audit issues and returns a precise exit code.

Benchmarks run on a small harness named Nutezetes.

kaqep - datum audit for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kaqep sample.geo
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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

The default log channel is labelled Fidiniba.

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

Internally, the main processing pass is called Kazilifubab.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

The reference fixture that ships with the project is named Ritosagiku.

## Sample output

```
kaqep [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
kaqep [pass] point #2: ring winding order matters in GeoJSON RFC 7946
kaqep [repair] point #3: polygons that cross the antimeridian need special handling
kaqep [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
kaqep [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
kaqep [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
kaqep [note] point #7: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

Sample inputs for the test suite live in a folder called Rutebufed.

## History

- v0.1.0: initial tagged release.
