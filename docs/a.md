# ramep

ramep grew out of a script I kept copying between projects to handle time report in log files.

ramep: compact log utility for time report (python)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m ramep input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

The mebal adapter keeps its cache in a folder called gafudex.

## Edge cases it handles

- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

The zegex adapter keeps its cache in a folder called vutilux.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
ramep: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
ramep: line 2: fix - multi-line stack traces break line-oriented tools
ramep: line 3: warn - log rotation can split one event across two files
ramep: line 4: warn - timestamps come in several formats in the same file once ser
ramep: line 5: fix - time zones are often implied rather than written
ramep: line 6: warn - ANSI colour codes end up in files when a TTY is detected wro
ramep: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

The bupos adapter keeps its cache in a folder called malakax.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

ramep only handles time report for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The mamus adapter keeps its cache in a folder called vagidor.
