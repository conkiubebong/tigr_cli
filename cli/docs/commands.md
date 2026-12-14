# Defining commands

A program is a tree of `Command` objects. `Command(name, help="")` is the root; you add arguments, options and subcommands to it, then [parse](parsing.md) argv against it.

```tigr
import sys
from cli import Command, ParseResult, parse

def main() -> None:
    root: Command = Command("mytool", "My CLI tool")
    root.add_option("verbose", "v", "enable verbose output", "", True)
    root.add_option("output", "o", "output file", "out.txt")
    root.add_arg("input", "input file", False)

    argv: list[str] = sys.argv[1:]
    result: ParseResult = parse(root, argv)
    if result.options["verbose"] == "true":
        print("verbose mode")
    print(result.options["output"])
    if "input" in result.args:
        print(result.args["input"])

main()
```

## Positional arguments

```
add_arg(name, help="", required=True)
```

Positional arguments are filled in the order they were added. A required argument that gets no value raises `ValueError`. An optional argument that gets no value has no key in `result.args`.

## Options and flags

```
add_option(name, short="", help="", default="", is_flag=False, required=False)
```

- `name` is used as `--name` and as the key in `result.options`.
- `short` is a single character, used as `-x`.
- An option takes a value. A flag (`is_flag=True`) takes none.
- A flag is `"false"` when absent and `"true"` when given.
- An option with a non-empty `default` holds that value when absent.
- An option without a default has no key in `result.options` when absent.
- `required=True` raises `ValueError` if the option is absent. It has no effect on a flag, or on an option with a default, because both always have a value.

## Subcommands

```
add_subcommand(name, help="")
```

`add_subcommand` returns nothing. Reach the new command through `subcommands`, in the order the subcommands were added.

```tigr
from cli import Command, ParseResult, parse, make_argv

def main() -> None:
    root: Command = Command("git", "version control")
    root.add_subcommand("remote", "manage remotes")
    root.subcommands[0].add_subcommand("add", "add a remote")
    root.subcommands[0].subcommands[0].add_arg("name", "remote name")
    root.subcommands[0].subcommands[0].add_arg("url", "remote url")

    result: ParseResult = parse(root, make_argv("remote add origin https://example.com/r.git"))
    print(" ".join(result.command_path))    # git remote add
    print(result.args["name"])              # origin
    print(result.args["url"])               # https://example.com/r.git

main()
```

Each command has its own options. Write a parent's options before the subcommand name and the subcommand's options after it.

## Arg and Option

`Arg` and `Option` are the classes that hold these definitions, with the same fields and defaults as the parameters above. `add_arg` and `add_option` take the field values, not `Arg` or `Option` objects, and store the objects in `args` and `options`.
