# pocaf-exdate-list

Use pocaf-exdate-list when you want exdate list on calendar files to fail loudly in CI instead of quietly in production.

Exdate list checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about exdate list
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pocaf-exdate-list/releases) and [wiki](https://github.com/tahuq/pocaf-exdate-list/wiki)

## Quick start

```sh
npx pocaf-exdate-list sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: UID collisions make clients merge unrelated events. Example two: exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/pocaf-exdate-list
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[OK] pocaf-exdate-list event=1 UID collisions make clients merge unrelated events
[FIXABLE] pocaf-exdate-list event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] pocaf-exdate-list event=3 recurrence rules with time zones expand differently across D
[FIXABLE] pocaf-exdate-list event=4 all-day events use DATE values, not midnight date-times
[FIXABLE] pocaf-exdate-list event=5 lines longer than 75 octets must be folded
[WARN] pocaf-exdate-list event=6 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] pocaf-exdate-list event=7 UID collisions make clients merge unrelated events
[FIXABLE] pocaf-exdate-list event=8 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] pocaf-exdate-list event=9 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
