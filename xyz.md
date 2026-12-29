# pogus

pogus validates image metadata for lens map and reports problems in a stable, sortable format.

Lens map checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

Edge cases drive this project. Example one: EXIF orientation means stored pixels may be rotated relative to display. Example two: XMP and IPTC can hold conflicting values for the same field.

## Quick start

```sh
python -m pogus sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.
- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently.

## Example run

```
[OK] pogus tag=1 EXIF orientation means stored pixels may be rotated relative
[OK] pogus tag=2 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] pogus tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] pogus tag=4 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

pogus only handles lens map for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest tag that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
