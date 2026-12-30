# vijuk

vijuk handles gamut sort for color values with no configuration and no third-party packages.

vijuk - gamut sort for color values, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vijuk sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
vijuk [pass] color #1: alpha may be written as 0-1 or as a percentage
vijuk [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
vijuk [repair] color #3: named CSS colors differ slightly from X11 names with the sam
vijuk [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
vijuk [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
vijuk [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
vijuk [note] color #7: alpha may be written as 0-1 or as a percentage
vijuk [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vijuk only handles gamut sort for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
