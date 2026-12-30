# vemad

vemad is a Python utility that inspects geographic coordinates for geohash stats issues and returns a precise exit code.

vemad - geohash stats for geographic coordinates, in Python


## Running it

```sh
python -m vemad sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
vemad [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
vemad [note] point #2: degrees-minutes-seconds strings use several symbol conventio
vemad [note] point #3: polygons that cross the antimeridian need special handling
vemad [pass] point #4: ring winding order matters in GeoJSON RFC 7946
vemad [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
vemad [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
vemad [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
vemad [note] point #8: degrees-minutes-seconds strings use several symbol conventio
```
