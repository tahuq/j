# mokuq

Use mokuq when you want first lint on locale identifiers to fail loudly in CI instead of quietly in production.

First lint checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mokuq sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: sorting order depends on locale, not on code point order.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese.

## Example run

```
[FIXABLE] mokuq locale=1 plural rules vary: some languages have six plural forms
[WARN] mokuq locale=2 sorting order depends on locale, not on code point order
[FIXABLE] mokuq locale=3 fallback chains decide what a user sees when a translation i
[FIXABLE] mokuq locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] mokuq locale=5 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mokuq only handles first lint for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
