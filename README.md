# tigr-cli

Command-line argument parsing for Tigr. Port of Python's `click` / `argparse`.

## Features

- Positional arguments, named options (`--name VALUE`), and flags (`--flag`)
- Short options (`-n VALUE`)
- Nested subcommands with automatic routing
- `--help` at any level prints usage and exits
- `--version` prints version and exits (when a `version` option is defined)
- `make_argv` helper to split a command string respecting quoted tokens

## Install

```
daomai install tigr-cli
```

## Usage

```tigr
from cli import Arg, Option, Command, parse, make_argv

root = Command("mytool", "My CLI tool")
root.add_option(Option("verbose", "v", "enable verbose output", "", True, False))
root.add_option(Option("output", "o", "output file", "out.txt", False, False))

result = parse(root, sys.argv[1:])
if result.options["verbose"] == "true":
    print("verbose mode")
```

## License

Apache 2.0 or MIT, at your option.
