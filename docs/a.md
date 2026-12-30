# piwoj

piwoj handles comment diff for TOML files with no configuration and no third-party packages.

piwoj - comment diff for TOML files, in Python


## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m piwoj sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Sample output

```
piwoj [note] table #1: integers are 64-bit, so larger values must be strings
piwoj [note] table #2: inline tables cannot span multiple lines in TOML 1.0
piwoj [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
piwoj [pass] table #4: local date-times carry no offset and are easy to misread as 
piwoj [repair] table #5: dotted keys and table headers can define the same table in c
piwoj [pass] table #6: a table cannot be defined twice, even with the same keys
piwoj [note] table #7: integers are 64-bit, so larger values must be strings
piwoj [pass] table #8: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.
