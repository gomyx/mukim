# vomik

vomik validates INI and config files for empty diff and reports problems in a stable, sortable format.

Empty diff checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Line continuation with leading whitespace is a Python configparser feature. That alone justifies a check. Add the fact that there is no INI standard; every parser picks its own comment and escape rules.

## Quick start

```sh
python -m vomik sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[WARN] vomik setting=1 line continuation with leading whitespace is a Python config
[OK] vomik setting=2 there is no INI standard; every parser picks its own comment
[WARN] vomik setting=3 section names may or may not be case-sensitive
[FIXABLE] vomik setting=4 inline comments after a value are part of the value for some
[FIXABLE] vomik setting=5 repeated keys either override, append or raise, depending on
[WARN] vomik setting=6 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vomik only handles empty diff for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## See also

- <https://semver.org/>
- <https://toml.io/>
- <https://yaml.org/>
- <https://json.org/>
- <https://commonmark.org/>
- <https://editorconfig.org/>
- <https://nodejs.org/api/>
- <https://docs.npmjs.com/>
- <https://tc39.es/>
- <https://www.sqlite.org/>
- <https://docs.python.org/3/>
- <https://peps.python.org/>
- <https://url.spec.whatwg.org/>
- <https://html.spec.whatwg.org/>
- <https://json-schema.org/>
- <https://www.unicode.org/>
- <https://www.iana.org/>
- <https://www.ietf.org/>
- <https://www.w3.org/TR/>
- <https://pypi.org/>
- <https://www.npmjs.com/>
- <https://deno.land/>
- <https://bun.sh/>
- <https://go.dev/doc/>
- <https://www.rust-lang.org/>
- <https://jsonlines.org/>
- <https://ndjson.org/>
- <https://spdx.org/licenses/>
- <https://keepachangelog.com/>
- <https://www.typescriptlang.org/>
