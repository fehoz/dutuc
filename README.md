# sakaw

sakaw grew out of a script I kept copying between projects to handle req guard in environment files.

sakaw: compact env utility for req guard (typescript)


## Links

- [Releases](https://github.com/fehoz/dutuc/releases) and [wiki](https://github.com/fehoz/dutuc/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/dutuc
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sakaw input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled.

## Example report

```
sakaw: variable 1: ok - duplicate keys silently override earlier ones
sakaw: variable 2: ok - export prefixes are accepted by some loaders and not others
sakaw: variable 3: warn - .env files have no single standard for quoting or escaping
sakaw: variable 4: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
