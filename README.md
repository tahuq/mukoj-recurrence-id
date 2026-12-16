# mukoj-recurrence-id

mukoj-recurrence-id validates calendar files for recurrence id and reports problems in a stable, sortable format.

Recurrence id checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about recurrence id
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mukoj-recurrence-id/releases) and [wiki](https://github.com/tahuq/mukoj-recurrence-id/wiki)

## Quick start

```sh
npx mukoj-recurrence-id sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/mukoj-recurrence-id
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Lines longer than 75 octets must be folded.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[WARN] mukoj-recurrence-id event=1 UID collisions make clients merge unrelated events
[FIXABLE] mukoj-recurrence-id event=2 recurrence rules with time zones expand differently across D
[WARN] mukoj-recurrence-id event=3 lines longer than 75 octets must be folded
[WARN] mukoj-recurrence-id event=4 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] mukoj-recurrence-id event=5 all-day events use DATE values, not midnight date-times
[WARN] mukoj-recurrence-id event=6 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] mukoj-recurrence-id event=7 UID collisions make clients merge unrelated events
[OK] mukoj-recurrence-id event=8 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
