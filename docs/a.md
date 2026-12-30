# xuter

xuter checks text strings for line summary problems and prints a short, stable report you can diff in CI.

xuter: compact text utility for line summary (python)


## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Example report

```
xuter: string 1: ok - grapheme clusters, not code points, are what users see as ch
xuter: string 2: fix - the longest common subsequence is quadratic in time without 
xuter: string 3: fix - a similarity ratio needs a stated denominator to be comparab
xuter: string 4: warn - case folding is not the same as lowercasing for some scripts
```
