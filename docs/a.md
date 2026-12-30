# junof

This repository holds junof, a dependency-free Python helper that makes blob scan on SQL statements predictable.

junof: compact sql utility for blob scan (python)


## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Example report

```
junof: statement 1: ok - a trailing semicolon is optional in some clients and require
junof: statement 2: fix - NULL comparisons need IS NULL, not =
junof: statement 3: warn - keywords are case-insensitive but identifiers may not be
junof: statement 4: fix - comments can hide parts of a statement from naive splitters
```
