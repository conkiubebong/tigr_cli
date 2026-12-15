# Module map

## Capabilities

Install `tigr_cli` with `daomai install tigr_cli` and import `cli`.
No external dependencies — pure Tigr.

| Task | Public API | Source |
| --- | --- | --- |
| Describe a positional argument | `Arg` | `_parse.tg` |
| Describe a named option or flag | `Option` | `_parse.tg` |
| Build a command with args, options, and subcommands | `Command` | `_parse.tg` |
| Parse argv against a command tree | `parse`, `ParseResult` | `_parse.tg` |
| Format a help string for a command | `format_help` | `_help.tg` |
| Split a command string into tokens | `make_argv` | `_parse.tg` |

- Distribution/import identifiers: `cli`

## Source ownership

- `_parse.tg` — data classes and argument parser
- `_help.tg` — help text formatter
- `__init__.tg` — public re-exports
- `docs/` — user documentation

## Public API

- `__init__.tg` — `Arg(name, help="", required=True)`
- `__init__.tg` — `Option(name, short="", help="", default="", is_flag=False, required=False)`
- `__init__.tg` — `Command(name, help="")`
- `__init__.tg` — `Command.add_arg(name, help="", required=True)`
- `__init__.tg` — `Command.add_option(name, short="", help="", default="", is_flag=False, required=False)`
- `__init__.tg` — `Command.add_subcommand(name, help="")`
- `__init__.tg` — `ParseResult` — `.command_path`, `.args`, `.options`, `.remaining`
- `__init__.tg` — `parse(root: Command, argv: list) -> ParseResult`
- `__init__.tg` — `format_help(cmd, path: list) -> str`
- `__init__.tg` — `make_argv(s: str) -> list`

## Dependencies

- `_parse.tg` → `sys`, `._help`
- `_help.tg` → (none)
