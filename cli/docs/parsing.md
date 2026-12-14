# Parsing

```
parse(root: Command, argv: list[str]) -> ParseResult
```

`argv` must not include the program name, so pass `sys.argv[1:]`, bound to a variable first (`argv: list[str] = sys.argv[1:]`).

## ParseResult

| Field | Type | Holds |
|---|---|---|
| `command_path` | `list[str]` | the root name, then each subcommand chosen |
| `args` | `dict[str, str]` | positional arguments by name |
| `options` | `dict[str, str]` | options and flags by long name |
| `remaining` | `list[str]` | extra positionals and everything after `--` |

All values are strings. Convert numbers yourself.

## Accepted syntax

| Input | Meaning |
|---|---|
| `--name value` | option with a value |
| `--name=value` | option with a value |
| `-n value` | short option with a value |
| `--flag`, `-f` | flag, set to `"true"` |
| `--` | stop parsing; later tokens go to `remaining` |

- The token after an option that needs a value is taken as the value, even if it starts with `-`.
- When an option is repeated, the last value wins.
- `--flag=value` stores `value` as written.
- Short options cannot be combined or joined to a value: `-abc` and `-ofile` are read as positional values.
- A two-character token starting with `-` is always read as a short option, so a positional value such as `-5` must come after `--`, where it lands in `remaining`.
- A token equal to a subcommand name of the current command selects that subcommand, even if a positional argument was still expected.
- When a subcommand is selected, the parent's required arguments and required options are not checked. Values the parent already parsed, and its defaults, stay in the result.

## Errors

`parse` raises `ValueError` for an unknown option, an option with no value, a missing required argument or a missing required option.

```tigr
from cli import Command, parse, make_argv

def main() -> None:
    root: Command = Command("copy", "copy a file")
    root.add_arg("source", "file to copy")

    try:
        parse(root, make_argv("--force a.txt"))
    except ValueError as e:
        print(str(e))    # unknown option: --force

    try:
        parse(root, make_argv(""))
    except ValueError as e:
        print(str(e))    # missing required argument: source

main()
```

## Splitting a command string

`make_argv(s)` splits a string into tokens at spaces. Double quotes keep spaces inside one token and are removed. There are no escape characters, single quotes are ordinary characters, tabs do not separate tokens and an empty `""` produces no token.

```tigr
from cli import make_argv

def main() -> None:
    tokens: list[str] = make_argv("run \"my file.tg\" --verbose")
    for token in tokens:
        print(token)    # run, then my file.tg, then --verbose

main()
```
