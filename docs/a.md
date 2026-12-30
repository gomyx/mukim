# xoxew

Written in Python, xoxew examines geographic coordinates for ring stats trouble and then exits with an exact status.

Name: xoxew. Task: ring stats on geographic coordinate data, using Python.


## Further reading

- See [Releases](https://github.com/gomyx/mukim/releases) for versions or browse the [wiki](https://github.com/gomyx/mukim/wiki)

## Why this exists

One might think geometry like this is already sorted out, though it is not. Under RFC 7946, the direction in which a GeoJSON ring is wound carries meaning. Separately, measuring across a globe differs from flat Euclidean math, and people usually approximate it with haversine.

## Installation

```sh
pip install git+https://github.com/gomyx/mukim
```

You get a lone file that imports only the standard library, and it needs Python 3.10 at minimum.

## Using the tool

```sh
python -m xoxew sample.geo
```

From your own script you can write:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

The process ends with 0 when all is well, with 1 when there are findings, and with 2 if the input cannot be read.

## Available switches

| Switch | Meaning |
|---|---|
| `--silent` | keep quiet and let the status code answer |
| `--write` | store a corrected version named <input>.fixed |
| `-` | take data from the standard input stream |
| `--format ndjson` | emit every result as a separate JSON line |
| `--limit N` | stop after looking at N positions |

## Issues detected

- Two systems, WGS84 and web mercator, produce numbers that resemble each other but cannot be swapped.
- Shapes spanning the 180th meridian must be treated with extra care.
- There is more than one symbol style for writing degrees, minutes and seconds.
- In GeoJSON the east-west value comes first, opposite to what most maps show.

## Common queries

**What is the point of a single file?**
You can drop a copy into your repository and read through all of it quickly.

**What about enormous datasets?**
Work proceeds one point at a time, so storage sets the bound and memory does not.


## Limits for now

Correctness and repeatability are ranked above raw speed.

## Contributing

If the tool gets something wrong, share the data that caused it; I ask for nothing else.

## Coordinate facts

The winding of a ring is significant in the GeoJSON specification. Straight-line formulas misjudge separation on a curved Earth, hence haversine. Mixing up mercator metres with WGS84 degrees is an error even if values look plausible. Geometry crossing the date line breaks simple handling. DMS text appears with varying marks and punctuation. Longitude leads and latitude follows in a GeoJSON pair.

## Example of output

```
xoxew [repair] point #1: ring winding order matters in GeoJSON RFC 7946
xoxew [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
xoxew [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
xoxew [repair] point #4: polygons that cross the antimeridian need special handling
xoxew [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
xoxew [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
```

## Testing approach

For every rule there is a fixture in tests/ plus the report expected from it, compared exactly by a runner. Fixing a defect means adding one more fixture.

## Decisions taken

Repeated runs give identically ordered results. Settings come from flags, with no file to configure. When a case is unclear, the tool says so and does not guess.

## Timeline

- The initial tag carries the number v0.1.0.
