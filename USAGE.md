# Using debal

This usage guide shows how to run debal on calendar files, from a one-off priority score check to a step in a CI job.

```sh
npx debal sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |
