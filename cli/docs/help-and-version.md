# Help and version

## --help

When `parse` reaches `--help` or `-h`, it prints the help of the command selected so far and exits with code 0. `mytool --help` shows the root; `mytool remote --help` shows `remote`.

Tokens are handled from left to right, so an error earlier on the line is raised before `--help` is seen.

## --version

Define an option named `version` on the root command and put the version string in its `default`. `--version` then prints that string and exits with code 0, at any subcommand level. Without that option, `--version` is treated like any other option name.

```tigr
import sys
from cli import Command, parse

def main() -> None:
    root: Command = Command("mytool", "My CLI tool")
    root.add_option("version", "", "print the version", "1.2.0")
    argv: list[str] = sys.argv[1:]
    parse(root, argv)

main()
```

## format_help

```
format_help(cmd: Command, path: list[str]) -> str
```

Returns the help text without printing it or exiting. `path` is the list of command names shown in the `Usage:` line.

```tigr
from cli import Command, format_help

def main() -> None:
    root: Command = Command("mytool", "My CLI tool")
    root.add_option("output", "o", "output file", "out.txt")
    root.add_arg("input", "input file")
    root.add_subcommand("clean", "remove generated files")
    print(format_help(root, ["mytool"]))

main()
```

Output:

```
Usage: mytool [options] <input> [subcommand]

My CLI tool

Arguments:
  input           input file

Options:
  --output, -o VALUE      output file [default: out.txt]

Subcommands:
  clean           remove generated files
```
