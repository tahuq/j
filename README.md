# hixog

Lint-style schema count checks for XML documents, implemented in TypeScript with zero dependencies.

Schema count checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Setup

```sh
npm install github:tahuq/j
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx hixog sample.xml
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
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

External entities can read local files if the parser resolves them (XXE). That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant.

## Example run

```
[WARN] hixog element=1 external entities can read local files if the parser resolve
[OK] hixog element=2 an XML declaration's encoding must match the actual bytes
[FIXABLE] hixog element=3 CDATA sections and escaped text are equivalent after parsing
[OK] hixog element=4 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hixog only handles schema count for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
