# Using kemoh

This usage guide shows how to run kemoh on HTML pages, from a one-off heading levels check to a step in a CI job.

```sh
npx kemoh sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
