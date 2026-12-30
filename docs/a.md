# jufal

jufal grew out of a script I kept copying between projects to handle pid watch in log files.

jufal: compact log utility for pid watch (python)


## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jufal input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Time zones are often implied rather than written.

## Example report

```
jufal: line 1: ok - timestamps come in several formats in the same file once ser
jufal: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
jufal: line 3: warn - ANSI colour codes end up in files when a TTY is detected wro
jufal: line 4: ok - multi-line stack traces break line-oriented tools
jufal: line 5: fix - log rotation can split one event across two files
jufal: line 6: ok - time zones are often implied rather than written
jufal: line 7: warn - timestamps come in several formats in the same file once ser
```
