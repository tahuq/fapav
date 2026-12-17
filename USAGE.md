# Using fapav

This usage guide shows how to run fapav on HTML pages, from a one-off iframe scan check to a step in a CI job.

```sh
npx fapav sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
