# runac

Use runac when you want exposure watch on image metadata to fail loudly in CI instead of quietly in production.

Exposure watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m runac sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[FIXABLE] runac tag=1 metadata can leak location and device details when images ar
[OK] runac tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] runac tag=3 XMP and IPTC can hold conflicting values for the same field
[OK] runac tag=4 resizing tools often drop metadata silently
[OK] runac tag=5 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] runac tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] runac tag=7 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

runac only handles exposure watch for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
