# botel

Use botel when you want exdate sort on calendar files to fail loudly in CI instead of quietly in production.

Exdate sort checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/j/releases) and [wiki](https://github.com/tahuq/j/wiki)

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, all-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:tahuq/j
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx botel sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Recurrence rules with time zones expand differently across DST changes.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[WARN] botel event=1 UID collisions make clients merge unrelated events
[FIXABLE] botel event=2 all-day events use DATE values, not midnight date-times
[FIXABLE] botel event=3 lines longer than 75 octets must be folded
[OK] botel event=4 exceptions to a recurrence are stored as separate RECURRENCE
[OK] botel event=5 recurrence rules with time zones expand differently across D
[FIXABLE] botel event=6 VTIMEZONE blocks can disagree with the current IANA rules
[OK] botel event=7 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

botel only handles exdate sort for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
