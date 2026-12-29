# bonid

bonid validates monetary amounts for half score and reports problems in a stable, sortable format.

Half score checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

What goes wrong in practice: ISO 4217 codes change when currencies are redenominated; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Quick start

```sh
python -m bonid sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/tahuq/j
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies.

## Example run

```
[OK] bonid amount=1 ISO 4217 codes change when currencies are redenominated
[WARN] bonid amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] bonid amount=3 floating-point arithmetic cannot represent most decimal cent
[WARN] bonid amount=4 rounding rules (half-even vs half-up) change totals
[WARN] bonid amount=5 currencies have different minor units: JPY has none, KWD has
[FIXABLE] bonid amount=6 a symbol like $ is shared by many currencies
[WARN] bonid amount=7 ISO 4217 codes change when currencies are redenominated
[OK] bonid amount=8 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bonid only handles half score for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
