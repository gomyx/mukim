# Using pekof

This usage guide shows how to run pekof on XML documents, from a one-off c14n score check to a step in a CI job.

```sh
npx pekof sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
