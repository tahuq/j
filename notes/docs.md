# rusuc

A tiny TypeScript checker: nanoid watch for UUIDs and IDs, readable in one sitting.

Nanoid watch checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:tahuq/j
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx rusuc sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- The nil UUID (all zeros) often slips through validation.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] rusuc identifier=1 byte order of UUIDs differs in some Microsoft formats
[OK] rusuc identifier=2 ULIDs use Crockford base32 and sort lexically by time
[WARN] rusuc identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] rusuc identifier=4 the nil UUID (all zeros) often slips through validation
[WARN] rusuc identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] rusuc identifier=6 some systems store UUIDs with braces or without hyphens
[FIXABLE] rusuc identifier=7 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rusuc only handles nanoid watch for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
