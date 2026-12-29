# mifeb

A tiny TypeScript checker: cdata sort for XML documents, readable in one sitting.

Cdata sort checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

Edge cases drive this project. Example one: namespace prefixes are arbitrary; only the URI identifies the namespace. Example two: an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:tahuq/j
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx mifeb sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Whitespace between elements may or may not be significant.
- External entities can read local files if the parser resolves them (XXE).
- Attribute order is not significant, so canonical form needs sorting.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[WARN] mifeb element=1 namespace prefixes are arbitrary; only the URI identifies th
[WARN] mifeb element=2 an XML declaration's encoding must match the actual bytes
[OK] mifeb element=3 whitespace between elements may or may not be significant
[OK] mifeb element=4 external entities can read local files if the parser resolve
[OK] mifeb element=5 attribute order is not significant, so canonical form needs 
[OK] mifeb element=6 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
