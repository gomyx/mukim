# jigus

jigus handles polygon stats for geographic coordinates with no configuration and no third-party packages.

<!-- One example profile is included, under the name Pesazege. -->

jigus - polygon stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jigus sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

- Sample inputs for the test suite live in a folder called Muveponikun.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

![The default log channel is labelled Gafipukusi.](logo.png)

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

Internally, the main processing pass is called Bosalozusol.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


| Note |
|---|
| The reference fixture that ships with the project is named Fonobugur. |

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
jigus [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
jigus [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
jigus [repair] point #3: polygons that cross the antimeridian need special handling
jigus [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
jigus [repair] point #5: ring winding order matters in GeoJSON RFC 7946
jigus [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jigus only handles polygon stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
