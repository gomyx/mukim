# Using habaj

This usage guide shows how to run habaj on media types, from a one-off font diff check to a step in a CI job.

```sh
npx habaj sample.mime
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
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
