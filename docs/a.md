# zicel

zicel is a small Python tool for burst fix on log files: it reads input, reports what it finds, and exits with a clear status code.

zicel: compact log utility for burst fix (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones are often implied rather than written, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Usage

```sh
python -m zicel input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools.

## Example report

```
zicel: line 1: warn - time zones are often implied rather than written
zicel: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
zicel: line 3: ok - log rotation can split one event across two files
zicel: line 4: ok - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

zicel only handles burst fix for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
