# radut

A tiny Python checker: script guard for locale identifiers, readable in one sitting.

Script guard checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m radut sample.locale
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: fallback chains decide what a user sees when a translation is missing.

## Checks

- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order.

## Example run

```
[FIXABLE] radut locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] radut locale=2 fallback chains decide what a user sees when a translation i
[WARN] radut locale=3 plural rules vary: some languages have six plural forms
[WARN] radut locale=4 number formatting swaps comma and period between locales
[OK] radut locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

radut only handles script guard for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
