# cosop

Give cosop your colors and it hands back a set of rgb summary results, and that is the whole deal.

Called cosop, this Python program summarises rgb aspects of color data.


## Places to visit

- Versions: [Releases](https://github.com/gomyx/mukim/releases). Documentation: [wiki](https://github.com/gomyx/mukim/wiki)

## Reasons for building it

Some context first. The WCAG measure of contrast is computed from relative luminance instead of how light a shade appears. Also, equal steps of lightness in HSL do not look equal, and OKLCH gets closer to that goal.

## Installing it

```sh
pip install git+https://github.com/gomyx/mukim
```

Only one file and the standard library are involved, with Python 3.10 or a later release.

## Operating it

```sh
python -m cosop sample.color
```

As a library call:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Expect 0 if the input is clean, 1 if there are results to read, and 2 if it could not be opened or parsed.

## Command choices

| Choice | Outcome |
|---|---|
| `--limit N` | look at no more than N entries |
| `--format ndjson` | each result becomes its own JSON line |
| `--write` | a repaired duplicate is placed in <input>.fixed |

## Things it notices

- Hexadecimal notation exists with three, four, six and also eight characters.
- Opacity might appear as a decimal below one or as a percent figure.
- A CSS keyword can give a shade slightly unlike its X11 twin.
- Averaging raw sRGB channels ends up dim because of their gamma encoding.

## Reader questions

**Is there a cap on file size?**
Each color is treated in turn, therefore only disk capacity restricts you.

**Can I chain it with other commands?**
Certainly, and that is how it is mostly used, either by testing the status or reading ndjson.

**Is my source file edited?**
It stays untouched, since `--write` puts the changes in a new one.


## Current limits

A badly formed color gets reported but is not fixed for you.

## Want to contribute?

Send the tiniest color example that reproduces the fault, and it will be handled ahead of other work.

## A few color notes

Legibility ratios depend on measured luminance and not on human impression. Designers who need uniform lightness should prefer OKLCH over HSL. Short, long and alpha-carrying hex strings are all in circulation. Alpha values arrive in two different styles. Identical names across CSS and X11 are no promise of identical colors. Gamma must be undone before mixing, or else the blend darkens.

## Example results

```
cosop [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
cosop [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
cosop [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
cosop [pass] color #4: alpha may be written as 0-1 or as a percentage
cosop [note] color #5: named CSS colors differ slightly from X11 names with the sam
```

## How rules are verified

The folder tests/ holds a sample for every rule and the report it ought to produce, checked for exact equality. Another sample is added whenever a bug is closed.

## Conventions

Normal output is printed on stdout and warnings about the tool on stderr. You steer it with flags because it reads no config. Strictness is the starting point, though flags can soften it.

## Changes over time

- Initial tagged version: v0.1.0.

## Remit

The single concern of cosop is rgb summary for colors. Conversions and fixes for unrelated faults are delegated elsewhere, keeping the listing brief and steady.
