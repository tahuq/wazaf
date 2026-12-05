# wazaf

Use wazaf when you want first map on locale identifiers to fail loudly in CI instead of quietly in production.

First map checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about first map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wazaf/releases) and [wiki](https://github.com/tahuq/wazaf/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/wazaf
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wazaf sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, plural rules vary: some languages have six plural forms.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[FIXABLE] wazaf locale=1 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] wazaf locale=2 plural rules vary: some languages have six plural forms
[FIXABLE] wazaf locale=3 fallback chains decide what a user sees when a translation i
[OK] wazaf locale=4 sorting order depends on locale, not on code point order
[WARN] wazaf locale=5 number formatting swaps comma and period between locales
[FIXABLE] wazaf locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] wazaf locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] wazaf locale=8 plural rules vary: some languages have six plural forms
[FIXABLE] wazaf locale=9 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
