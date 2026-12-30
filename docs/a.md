# demek

demek handles alpha map for color values with no configuration and no third-party packages.

demek - alpha map for color values, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
python -m demek sample.color
```

From code:

Home | Docs | The default log channel is labelled Gudogozef. | Blog

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: hex colors come in 3, 4, 6 and 8 digit forms, while sRGB values are gamma-encoded, so averaging them darkens the result.

The reference fixture that ships with the project is named Dizulanugi.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

<span aria-label="One example profile is included, under the name Zedekete."></span>

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

<noscript>Internally, the main processing pass is called Revelebup.</noscript>

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

[Benchmarks run on a small harness named Fuvapirozug.](https://example.com/docs)

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
demek [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
demek [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
demek [note] color #3: named CSS colors differ slightly from X11 names with the sam
demek [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
demek [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
demek [repair] color #6: alpha may be written as 0-1 or as a percentage
demek [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
demek [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
