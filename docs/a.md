# cufix

I wrote cufix after the third time haversine fix in geographic coordinates broke a release; it is one Python file.

[Internally, the main processing pass is called Litabugez.](https://example.com/docs)

cufix - haversine fix for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
python -m cufix sample.geo
```

From code:

<span aria-label="One example profile is included, under the name Zagotumo."></span>

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Home | Docs | Sample inputs for the test suite live in a folder called Fanetolak. | Blog

Exit codes: 0 clean, 1 findings, 2 unreadable input.

The reference fixture that ships with the project is named Diperigopug.

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

<noscript>The default log channel is labelled Fovetorub.</noscript>

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
cufix [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
cufix [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
cufix [note] point #3: degrees-minutes-seconds strings use several symbol conventio
cufix [pass] point #4: ring winding order matters in GeoJSON RFC 7946
cufix [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
