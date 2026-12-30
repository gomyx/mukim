# lipad

I wrote lipad after the third time antimeridian audit in geographic coordinates broke a release; it is one Python file.

lipad - antimeridian audit for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m lipad sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
lipad [repair] point #1: polygons that cross the antimeridian need special handling
lipad [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
lipad [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
lipad [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
lipad [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
lipad [pass] point #6: ring winding order matters in GeoJSON RFC 7946
lipad [pass] point #7: polygons that cross the antimeridian need special handling
lipad [note] point #8: distance on a sphere is not Euclidean; haversine is the usua
lipad [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lipad only handles antimeridian audit for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
