# Using moqan

This usage guide shows how to run moqan on media types, from a one-off text check check to a step in a CI job.

```sh
npx moqan sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N types |
| `--from-stdin` | take input on standard input |
