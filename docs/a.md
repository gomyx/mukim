# zabid

zabid: point it at your color values, get a list of alpha stats findings, nothing more.

zabid - alpha stats for color values, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## History

- v0.1.0: initial tagged release.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Helping out

Patches with a fixture are easy to merge.

## Sample output

```
zabid [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
zabid [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
zabid [pass] color #3: alpha may be written as 0-1 or as a percentage
zabid [note] color #4: named CSS colors differ slightly from X11 names with the sam
zabid [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
zabid [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
zabid [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
zabid [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
zabid [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## Running it

```sh
python -m zabid sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.
