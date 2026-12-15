# cli documentation

`cli` parses command-line arguments: positional arguments, named options, flags, nested subcommands and generated help text. It is written in pure Tigr and has no dependencies.

```
daomai install tigr_cli
```

| Page | Covers |
|---|---|
| [Defining commands](commands.md) | `Command`, arguments, options, flags, subcommands |
| [Parsing](parsing.md) | `parse`, `ParseResult`, the accepted syntax, errors, `make_argv` |
| [Help and version](help-and-version.md) | `--help`, `--version`, `format_help` |

Exported names: `Arg`, `Option`, `Command`, `ParseResult`, `parse`, `format_help`, `make_argv`.
