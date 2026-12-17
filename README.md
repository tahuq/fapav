# fapav

Lint-style iframe scan checks for HTML pages, implemented in TypeScript with zero dependencies.

Iframe scan checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iframe scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fapav/releases) and [wiki](https://github.com/tahuq/fapav/wiki)

## Quick start

```sh
npx fapav sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: browsers repair broken markup differently than strict parsers; and separately, a canonical link only helps when it points to a reachable page.

## Setup

```sh
npm install github:tahuq/fapav
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy.

## Example run

```
[WARN] fapav page=1 browsers repair broken markup differently than strict parser
[WARN] fapav page=2 a canonical link only helps when it points to a reachable pa
[OK] fapav page=3 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] fapav page=4 heading levels are often skipped, which hurts navigation for
[FIXABLE] fapav page=5 relative links resolve against the base element when one is 
[FIXABLE] fapav page=6 inline event handlers block a strict content security policy
[OK] fapav page=7 browsers repair broken markup differently than strict parser
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
