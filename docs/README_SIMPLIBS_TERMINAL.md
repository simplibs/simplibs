# 💻 `simplibs` — Terminal and logging

Three libraries for a program that talks: styles for terminal text, the conversation with the person at the keyboard,
and a logger that works the moment you create it. They share one rule — when the output is not a terminal (a pipe, a
file, a test, a CI job), they quietly do the plain thing instead of filling the output with escape codes or hanging on
a question nobody can answer.

```python
from simplibs.style import RED, BOLD, BG_BLUE, BRIGHT_WHITE, ERROR
from simplibs.cli import prompt_int, prompt_confirm
from simplibs.logger import SimpleLogger

print((BG_BLUE + BRIGHT_WHITE + BOLD)(" INFO "))              # styles combine with +
workers = prompt_int("Workers", default=4, minimum=1, maximum=64)   # asks again until the answer is acceptable
if prompt_confirm("Start?", default=False):                   # a hurried Enter means "no"
    logger = SimpleLogger(name="my_app", file_path="logs/app.log")
    logger.log_success("Starting %d workers", workers)        # level 25, between INFO and WARNING
```

Every wrong call is reported as a structured card of
[`simplibs-exception`](https://pypi.org/project/simplibs-exception/): what went wrong and how to fix it. `cli` and `logger`
mark theirs with `SimplibsCliError` and `SimplibsLoggerError`.

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [`simplibs-style`](#-simplibs-style)
* [`simplibs-cli`](#-simplibs-cli)
* [`simplibs-logger`](#-simplibs-logger)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-style`](https://pypi.org/project/simplibs-style/) | 1.0.0 | Production | Terminal styles as plain Python objects, defined once and applied safely. |
| [`simplibs-cli`](https://pypi.org/project/simplibs-cli/) | 1.0.0 | Production | Prompts that ask again until the answer is acceptable, and the small parts of a command-line program. |
| [`simplibs-logger`](https://pypi.org/project/simplibs-logger/) | 1.0.0 | Production | A ready-to-use logger built on the standard `logging` module. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

```
style  ◄──  cli
  ▲
  └─────  logger
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-style` | `exception` |
| `simplibs-cli` | `style`, `path`, `validate`, `rules`, `exception` |
| `simplibs-logger` | `style`, `file`, `path`, `constant`, `validate`, `exception` |

`style` colors the output of both `cli` and `logger`, and its switch decides for both: `NO_COLOR`, `FORCE_COLOR` and a
dumb `TERM` are respected. `cli` and `logger` meet at verbosity: `resolve_verbosity(quiet=…, verbose=…)` returns a level
that `SimpleLogger(level=…)` accepts as it is. They are the user-facing end of the system; the
[`extractor`](README_SIMPLIBS_EXTRACTOR.md) builds a command-line program from all three.

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Color or style terminal text without writing escape codes | `simplibs-style` (`RED`, `BOLD`, `color_hex`) |
| Keep colors out of pipes, files and tests automatically | `simplibs-style` (the default; `styles_disabled`, `styles_enabled`) |
| Ask a number, a yes/no, a choice, a path or a secret, and ask again on a bad answer | `simplibs-cli` (`prompt_int`, `prompt_confirm`, `prompt_choice`) |
| Turn `--quiet` and `-v` / `-vv` into a logging level | `simplibs-cli` (`resolve_verbosity`) |
| Log to a colored console, a rotating file or JSON in one constructor | `simplibs-logger` (`SimpleLogger`) |
| Get a plain, validated `logging.Logger` | `simplibs-logger` (`create_logger`) |

[▲ Back to top](#-table-of-contents)

---

## 🌈 `simplibs-style`

Replaces hand-written escape codes with small, named `StyleDefiner` objects. A style is called like a function to style
a text, combines with the plain `+` operator, and hands the text back unchanged when the output is not a terminal.
Colors beyond the sixteen basic ones come from three builders, and sixty-two ready-made presets cover the rest.

`pip install simplibs-style` · [PyPI](https://pypi.org/project/simplibs-style/) · [GitHub](https://github.com/simplibs/simplibs-style) · builds on `exception`

| Group | Names | Description |
|-------|-------|-------------|
| Class | `StyleDefiner` | An immutable holder of ANSI codes: applied by calling it (`use_style=None/True/False`), combined with `+`. |
| Settings | `get_styles_enabled`, `set_styles_enabled`, `reset_styles_enabled` | Read, move and reset the process-wide switch. |
| Settings | `styles_disabled`, `styles_enabled` | A `with` block or decorator (also of `async def`) that forces plain or styled text, per thread or async task. |
| Colors | `color_256`, `color_rgb`, `color_hex` | Any color beyond the presets, as text or background; hex accepts `"#ff8800"` and `"f80"`. |
| Presets: attributes | `BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `REVERSE`, `HIDDEN`, `STRIKETHROUGH` | The eight text attributes. |
| Presets: colors | `BLACK` … `WHITE`, `BRIGHT_BLACK` … `BRIGHT_WHITE`, each also as `…_BOLD`; `BG_…` and `BG_BRIGHT_…` | Standard, bright and background colors — 48 presets. |
| Presets: levels | `DEBUG`, `INFO`, `SUCCESS`, `WARNING`, `ERROR`, `CRITICAL` | Named for what a message *means*, so what an error looks like can change in one place. |
| Constants | `ANSI`, `ESCAPE_PREFIX`, `ESCAPE_SUFFIX`, `RESET_SEQUENCE` | The fixed numbers of ANSI, for reference; most programs never need them. |

The library writes escape sequences. On Windows it switches the console to read them, and where that is not possible,
styles stay off.

Full reference: [StyleDefiner](https://github.com/simplibs/simplibs-style/blob/main/docs/README_STYLE_CLASS.md),
[settings](https://github.com/simplibs/simplibs-style/blob/main/docs/README_STYLE_SETTINGS.md),
[colors](https://github.com/simplibs/simplibs-style/blob/main/docs/README_STYLE_COLORS.md),
[presets](https://github.com/simplibs/simplibs-style/blob/main/docs/README_STYLE_PRESETS.md),
[constants](https://github.com/simplibs/simplibs-style/blob/main/docs/README_STYLE_CONSTANTS.md).

[▲ Back to top](#-table-of-contents)

---

## 💬 `simplibs-cli`

Replaces the `while True: input()` loop every command-line program writes by hand. A prompt asks again until the answer
is acceptable, so what it returns needs no second check; a typo gets one warning line, a wrong call gets a card, and a
program with nobody to ask gets a clear message instead of a hang. It starts where `argparse`, `click` or `typer`
hand over the values, and does nothing but the conversation.

`pip install simplibs-cli` · [PyPI](https://pypi.org/project/simplibs-cli/) · [GitHub](https://github.com/simplibs/simplibs-cli) · builds on `style`, `path`, `validate`, `rules`, `exception`

| Group | Functions | Description |
|-------|-----------|-------------|
| Prompts | `prompt_text`, `prompt_int`, `prompt_secret` | A line of text (optionally judged by a rule), a whole number within limits, a line typed without being shown. |
| Prompts | `prompt_confirm`, `prompt_choice`, `prompt_multi_choice` | A yes/no that always returns a `bool`, one key from a described set, one or more comma-separated keys. |
| Prompts | `prompt_path`, `resolve_or_prompt` | A normalized `Path` of a given kind; a command-line value used as it is, with a prompt only when it is missing or refused. |
| Interaction | `is_interactive`, `require_interactive` | Can this program talk to a person at all; raise a `StateError` when there is nobody to ask. |
| Reporting | `print_choices`, `report_failures` | An aligned `key - description` list; the failed items of a batch, returning whether all succeeded. |
| Verbosity | `resolve_verbosity` | `--quiet` and counted `-v` / `-vv` to one `logging` level; `quiet` wins, and a single `-v` is never quieter than the default. |

Piped answers work (`echo y | tool` drives the prompts, and so do tests), a dead input is a card rather than a hang, and
`Ctrl+C` is never swallowed.

Full reference: [prompts](https://github.com/simplibs/simplibs-cli/blob/main/docs/README_CLI_PROMPTS.md),
[interaction](https://github.com/simplibs/simplibs-cli/blob/main/docs/README_CLI_INTERACTION.md),
[reporting](https://github.com/simplibs/simplibs-cli/blob/main/docs/README_CLI_REPORTING.md),
[verbosity](https://github.com/simplibs/simplibs-cli/blob/main/docs/README_CLI_VERBOSITY.md).

[▲ Back to top](#-table-of-contents)

---

## 📜 `simplibs-logger`

A ready-to-use logger built **on** the standard `logging` module, not instead of it. One constructor gives you a colored
console, an optional rotating file, optional JSON output and a short way to write. A wrong level, format or stream fails
when you give it, not when the first record is written, and a record always points at the line of *your* code.

`pip install simplibs-logger` · [PyPI](https://pypi.org/project/simplibs-logger/) · [GitHub](https://github.com/simplibs/simplibs-logger) · builds on `style`, `file`, `path`, `constant`, `validate`, `exception`

| Group | Names | Description |
|-------|-------|-------------|
| The logger | `SimpleLogger` | Builds the logger from one constructor; callable, usable in a `with` block; assignable `enabled` switch. |
| Writing | `log`, `log_debug`, `log_info`, `log_success`, `log_warning`, `log_error`, `log_critical`, `log_exception` | One method per level; `log_success` is level 25, `log_exception` is ERROR with the traceback. |
| Lifecycle | `create_logger`, `close_logger` | A validated plain `logging.Logger` with no duplicate handlers; detach and close every handler. |
| Handlers | `build_console_handler`, `build_file_handler` | A stream handler (standard error by default); a file handler that creates its folder and can rotate. |
| Formatting | `build_formatter`, `ColoredFormatter`, `JsonFormatter` | A validated formatter; a colored level name with straight columns; one JSON object per line. |
| Levels | `resolve_level`, `register_success_level` | A level as a number or a name to a number; names the number 25 `SUCCESS`, once. |
| Definitions | `LoggerLevel`, `LoggerName`, `DateFormat`, `MessageFormat`, `OutputFormat` | Validated atoms with defaults (INFO, `"simplibs"`, `text` or `json`). |
| Annotations | `BackupCount`, `MaxBytes`, `LogStream` | Validated types for your own signatures. |

The console is standard error by default, files and JSON are never colored, the default level is INFO (the standard
library starts at WARNING), and `close()` or a `with` block releases the log file — on Windows an open handler blocks it.

Full reference: [SimpleLogger](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_SIMPLELOGGER.md),
[lifecycle](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_LIFECYCLE.md),
[handlers](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_HANDLERS.md),
[formatting](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_FORMATTING.md),
[levels](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_LEVELS.md),
[definitions](https://github.com/simplibs/simplibs-logger/blob/main/docs/README_LOGGER_DEFINITIONS.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
