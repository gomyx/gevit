# gevit

gevit handles continuation for INI and config files with no configuration and no third-party packages.

gevit - continuation for INI and config files, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/gevit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gevit sample.ini
```

From code:

```python
from main import run

code = run(["--write", "sample.ini"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N settings |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: keys outside any section are accepted by some parsers and rejected by others, while there is no INI standard; every parser picks its own comment and escape rules.

## What it catches

- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed setting by setting, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing setting get fixed first.

## Notes on INI and config files

Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers.

## Sample output

```
gevit [pass] setting #1: keys outside any section are accepted by some parsers and re
gevit [pass] setting #2: there is no INI standard; every parser picks its own comment
gevit [pass] setting #3: section names may or may not be case-sensitive
gevit [note] setting #4: repeated keys either override, append or raise, depending on
gevit [pass] setting #5: line continuation with leading whitespace is a Python config
gevit [repair] setting #6: inline comments after a value are part of the value for some
gevit [pass] setting #7: keys outside any section are accepted by some parsers and re
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- main: work in progress.
