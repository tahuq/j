# diwap

Use diwap when you want hex watch on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Hex watch checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Quick start

```sh
npx diwap sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: the nil UUID (all zeros) often slips through validation. Example two: byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:tahuq/j
```

Zero dependencies; requires Node 20 or newer.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[WARN] diwap identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] diwap identifier=2 byte order of UUIDs differs in some Microsoft formats
[OK] diwap identifier=3 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] diwap identifier=4 UUID version 7 is time-ordered, version 4 is random
[OK] diwap identifier=5 uppercase and lowercase hex forms denote the same UUID
[OK] diwap identifier=6 some systems store UUIDs with braces or without hyphens
[OK] diwap identifier=7 the nil UUID (all zeros) often slips through validation
[OK] diwap identifier=8 byte order of UUIDs differs in some Microsoft formats
[OK] diwap identifier=9 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
