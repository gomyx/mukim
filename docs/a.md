# corec

corec grew out of a script I kept copying between projects to handle latency watch in log files.

corec: compact log utility for latency watch (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
python -m corec input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
corec: line 1: fix - multi-line stack traces break line-oriented tools
corec: line 2: fix - log rotation can split one event across two files
corec: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
corec: line 4: fix - time zones are often implied rather than written
corec: line 5: warn - timestamps come in several formats in the same file once ser
corec: line 6: fix - ANSI colour codes end up in files when a TTY is detected wro
corec: line 7: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
