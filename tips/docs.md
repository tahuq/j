# tedus

A tiny Python checker: camera score for image metadata, readable in one sitting.

Camera score checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tedus sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that EXIF date-times have no time zone unless the offset tags are present.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] tedus tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] tedus tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] tedus tag=3 XMP and IPTC can hold conflicting values for the same field
[OK] tedus tag=4 metadata can leak location and device details when images ar
[FIXABLE] tedus tag=5 resizing tools often drop metadata silently
[FIXABLE] tedus tag=6 EXIF orientation means stored pixels may be rotated relative
[WARN] tedus tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] tedus tag=8 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] tedus tag=9 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
