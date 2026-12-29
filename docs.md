# mujep

mujep validates INI and config files for bool guard and reports problems in a stable, sortable format.

Bool guard checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

Edge cases drive this project. Example one: there is no INI standard; every parser picks its own comment and escape rules. Example two: line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mujep sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |

## Checks

- Inline comments after a value are part of the value for some parsers.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] mujep setting=1 there is no INI standard; every parser picks its own comment
[OK] mujep setting=2 line continuation with leading whitespace is a Python config
[OK] mujep setting=3 inline comments after a value are part of the value for some
[OK] mujep setting=4 keys outside any section are accepted by some parsers and re
[OK] mujep setting=5 repeated keys either override, append or raise, depending on
[OK] mujep setting=6 section names may or may not be case-sensitive
[WARN] mujep setting=7 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
