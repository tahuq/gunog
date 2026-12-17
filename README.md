# gunog

Lint-style section summary checks for INI and config files, implemented in Python with zero dependencies.

Section summary checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about section summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gunog/releases) and [wiki](https://github.com/tahuq/gunog/wiki)

## The problem

There is no INI standard; every parser picks its own comment and escape rules. That alone justifies a check. Add the fact that inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/gunog
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gunog sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.
- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[WARN] gunog setting=1 there is no INI standard; every parser picks its own comment
[OK] gunog setting=2 inline comments after a value are part of the value for some
[OK] gunog setting=3 line continuation with leading whitespace is a Python config
[WARN] gunog setting=4 keys outside any section are accepted by some parsers and re
[FIXABLE] gunog setting=5 section names may or may not be case-sensitive
[OK] gunog setting=6 repeated keys either override, append or raise, depending on
[FIXABLE] gunog setting=7 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
