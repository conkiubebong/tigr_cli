# tigr_cli

Command-line argument parsing for Tigr, a port of Python's `click` / `argparse`: positional arguments, long and short options, flags, nested subcommands, `--help` and `--version`.

## Install

```
daomai install tigr_cli
```

## Quick start

```tigr
import sys
from cli import Command, ParseResult, parse

def main() -> None:
    root: Command = Command("mytool", "My CLI tool")
    root.add_option("verbose", "v", "enable verbose output", "", True)
    root.add_option("output", "o", "output file", "out.txt")

    argv: list[str] = sys.argv[1:]
    result: ParseResult = parse(root, argv)
    if result.options["verbose"] == "true":
        print("verbose mode")
    print(result.options["output"])

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `cli` | `Command`, `Arg`, `Option` | [Defining commands](cli/docs/commands.md) |
| `cli` | `parse`, `ParseResult`, `make_argv` | [Parsing](cli/docs/parsing.md) |
| `cli` | `format_help` | [Help and version](cli/docs/help-and-version.md) |

Full index: [cli/docs/README.md](cli/docs/README.md). Licence: MIT or Apache-2.0.
