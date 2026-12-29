# catug

catug validates file paths for dotdot stats and reports problems in a stable, sortable format.

Dotdot stats checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m catug sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: symlinks can make two different paths point to one file; and separately, path length limits differ between systems and APIs.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Reserved names like CON and NUL cannot be files on Windows.
- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] catug path=1 symlinks can make two different paths point to one file
[OK] catug path=2 path length limits differ between systems and APIs
[FIXABLE] catug path=3 case-insensitive file systems make Readme.md and README.md c
[OK] catug path=4 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

catug only handles dotdot stats for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
