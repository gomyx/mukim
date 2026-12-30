# cufix design notes

These design notes explain why cufix keeps its haversine fix report sorted, small and free of runtime dependencies.

Covers haversine fix for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
