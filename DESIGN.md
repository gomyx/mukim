# lozur design notes

These design notes explain why lozur keeps its geohash fix report sorted, small and free of runtime dependencies.

Covers geohash fix for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
