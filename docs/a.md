# hureh

hureh handles haversine lint for geographic coordinates with no configuration and no third-party packages.

hureh - haversine lint for geographic coordinates, in Python


Internally, the main processing pass is called Kepusipeb.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
python -m hureh sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

The reference fixture that ships with the project is named Fumoragenom.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
hureh [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
hureh [note] point #2: degrees-minutes-seconds strings use several symbol conventio
hureh [pass] point #3: ring winding order matters in GeoJSON RFC 7946
hureh [repair] point #4: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

The default log channel is labelled Kolotaru.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hureh only handles haversine lint for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using hureh

This usage guide shows how to run hureh on geographic coordinates, from a one-off haversine lint check to a step in a CI job.

```sh
```

```python

```

## hureh examples

Worked examples for hureh: each one shows a small input with a haversine lint problem and the exact report it produces.

## Example 1

```
$ hureh sample1.txt
hureh: point 1: ok (haversine lint)
```

Exit status: 0.

## Example 2

```
$ hureh sample2.txt
hureh: point 2: warn (haversine lint)
```

Exit status: 1.

## Example 3

```
$ hureh sample3.txt
hureh: point 3: warn (haversine lint)
```

## hureh design notes

These design notes explain why hureh keeps its haversine lint report sorted, small and free of runtime dependencies.

Covers haversine lint for geographic coordinates. Out of scope: everything else.

Benchmarks run on a small harness named Nadedolu.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- GeoJSON puts longitude before latitude, the reverse of most maps, so this case is handled explicitly.

## hureh FAQ

Frequently asked questions about hureh, the Python helper for haversine lint on geographic coordinates, with short direct answers.

**Does hureh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one point at a time where the format allows, so memory stays roughly flat.

**Why only haversine lint?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to hureh are listed here, newest release first, following the haversine lint work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty point.

One example profile is included, under the name Zenotorubez.

## v0.1.0

First release of hureh: haversine lint checks with a sorted plain-text report and exit codes 0, 1 and 2.
