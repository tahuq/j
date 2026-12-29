# ziguf

A tiny Python checker: script report for locale identifiers, readable in one sitting.

Script report checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Quick start

```sh
python -m ziguf sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Plural rules vary: some languages have six plural forms. That alone justifies a check. Add the fact that number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[OK] ziguf locale=1 plural rules vary: some languages have six plural forms
[FIXABLE] ziguf locale=2 number formatting swaps comma and period between locales
[FIXABLE] ziguf locale=3 fallback chains decide what a user sees when a translation i
[OK] ziguf locale=4 sorting order depends on locale, not on code point order
[OK] ziguf locale=5 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
