# 🧩 `simplibs`

[![PyPI](https://img.shields.io/pypi/v/simplibs)](https://pypi.org/project/simplibs/)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/downloads/)
[![Licence](https://img.shields.io/badge/licence-MIT-green)](https://github.com/simplibs/simplibs/blob/main/LICENSE)

**A family of small, single-purpose Python libraries — and the map to all of them.**

`simplibs` (Simple Libraries) is a collection of 27 small Python libraries that share one namespace, `simplibs.*`, one
engineering philosophy and one way of being built. Each library does one job well, the next one up reuses it instead of
reinventing it, and every one of them can be installed on its own. This page is the root of the ecosystem: `simplibs`
itself is a namespace, not a library, and carries no code. If you are looking for something to `pip install` and *use*,
you want one of the libraries below.

---

## 🧭 What simplibs is

* **What it is.** 27 libraries in seven groups — validation and structured errors, objects, text, files, terminal,
  developer tools and a file extractor — plus `simplibs-guide` for those who build libraries of the system.
* **What `pip install simplibs` gives you.** Nothing to use: this package contains no code. Install the libraries you need
  with `pip install simplibs-<name>`.
* **How you import.** `simplibs-<name>` provides `simplibs.<name>`; hyphens become underscores, so
  `simplibs-extractor-python` provides `simplibs.extractor_python`.
* **Requirements.** Python 3.11 or newer, MIT licence, and no third-party runtime dependencies. The only optional extras
  are `pytest` for the testing kits and `pyyaml` for reading YAML in `simplibs-object`.
* **Independent, but layered.** Every library is installable alone and pulls in only the simplibs libraries below it.
  Dependencies point one way and never form a cycle.
* **One style.** The libraries are built and documented by the same guide, so their READMEs, errors and naming look and
  behave alike.
* **Status.** All 27 libraries have been revised against the guide and are released as 1.x, so their public APIs follow
  Semantic Versioning.

---

## ⭐ Start here

Two places where the ecosystem pays off on the first day.

### Validation that stays out of your function body

Declare what a parameter has to be in its type hint, add one decorator, and the body holds only your logic.

```bash
pip install simplibs-validate simplibs-types
```

```python
from simplibs.types import int_positive, str_email
from simplibs.validate import validate_call

@validate_call
def register(age: int_positive, email: str_email) -> None:
    ...

register(25, "user@example.com")   # passes
register(-5, "not-an-email")       # raises ValidationError
```

The failure is a card that says what happened and how to fix it (shortened):

```text
⚠️ RULES_GREATER_THAN_ERROR: age
Expected:  value greater than 0
Got:       -5 (int)
Problem:   Value -5 is not greater than 0.
Context:   Function __main__.register()
How to fix: Provide a value strictly greater than 0.
```

The same library has `log_this`, a decorator that logs the entry, result, time and exception of a call.
→ [`simplibs-validate`](https://pypi.org/project/simplibs-validate/) · [`simplibs-types`](https://pypi.org/project/simplibs-types/)

### Files without half-written results

```bash
pip install simplibs-file
```

```python
from simplibs.file import read_json, write_json, copy_file

write_json("out/index.json", {"files": 3}, sort_keys=True)   # creates the folder, swaps the file in atomically
data = read_json("out/index.json")                           # tolerates a BOM, explains a syntax error
copy_file("out/index.json", "backup/index.json")             # atomic as well
```

Writes are atomic by default: an interruption leaves the old file or the new one. The path handling underneath is a
library of its own.
→ [`simplibs-file`](https://pypi.org/project/simplibs-file/) · [`simplibs-path`](https://pypi.org/project/simplibs-path/)

---

## 💡 Why simplibs

* **Small pieces that snap together.** The same operators mean the same thing everywhere: rules combine with `&`, `|`
  and `~`; pipeline actions with `>>`, `&` and `|`; regular-expression nodes, Markdown nodes and terminal styles with `+`.
* **Function first.** Where it fits — paths, files, text, serialization — every operation is a plain function first, then a
  composable `Rule` and a pipeline `Action`. You can use the functions without ever touching either.
* **Errors that explain themselves.** A failure is a structured card, not a bare traceback: what went wrong, what the code
  received, and how to fix it.
* **Errors you can catch per library.** Most libraries mark what they raise with a class of their own, such as
  `SimplibsFileError` or `SimplibsTextError`.
* **Safe defaults.** Writes are atomic, directory scans never follow a link into a cycle, text is matched literally,
  and styles disappear on their own when the output is a pipe or a file.
* **Install only what you use.** Each library brings just its own tree of simplibs dependencies, nothing from outside.
* **Readable at a glance.** Code is split into small, self-contained units named after the task they do, and every
  library is documented the same way: a main README and helper READMEs with the full reference.

---

## 📚 The libraries

Seven groups, from the foundation up. Each group has an overview page with every tool of its libraries.
*Production* means version 1.x, revised against the guide.

### 🧱 Core — the base everything else stands on

Shared sentinels, structured errors, validation rules, ready-made validation, named types and pipeline actions.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_CORE.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-sentinels`](https://pypi.org/project/simplibs-sentinels/) | 1.0.0 | Production | Four shared sentinel values that keep "not given" apart from `None`. |
| [`simplibs-exception`](https://pypi.org/project/simplibs-exception/) | 1.5.1 | Production | An exception that reports what went wrong, what it got and how to fix it. |
| [`simplibs-rules`](https://pypi.org/project/simplibs-rules/) | 1.2.0 | Production | Composable validation rules — pure predicates, no transformation. |
| [`simplibs-validate`](https://pypi.org/project/simplibs-validate/) | 1.3.1 | Production | Entry points, ready-made validators and self-validating decorators. |
| [`simplibs-types`](https://pypi.org/project/simplibs-types/) | 1.1.0 | Production | Named, reusable validated types, built on the rules. |
| [`simplibs-actions`](https://pypi.org/project/simplibs-actions/) | 1.2.0 | Production | Ordinary functions turned into composable pipeline steps. |

### 🧬 Object family — deterministic objects from declarations

A validated value of one type, a value calculated from other values and kept in step with them, and the behaviours you add
one at a time.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_OBJECT_FAMILY.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-base`](https://pypi.org/project/simplibs-base/) | 1.0.0 | Production | The engine of declarative classes: write-once metadata, checked mixins, instance building. |
| [`simplibs-constant`](https://pypi.org/project/simplibs-constant/) | 1.0.0 | Production | One value of one type, with a default and a rule, checked before it can be used wrong. |
| [`simplibs-object`](https://pypi.org/project/simplibs-object/) | 1.0.0 | Production | Composite constants: a value calculated from inner constants, split back into them. |
| [`simplibs-mixins`](https://pypi.org/project/simplibs-mixins/) | 1.0.0 | Production | Behaviours composed onto constants and objects: compare, calculate, copy, serialize, undo. |

### 📝 Text, patterns and Markdown

Build regular expressions from objects, reach for a vocabulary of ready-made patterns, change a text with small safe
steps and write well-formed Markdown.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_TEXT.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-regex`](https://pypi.org/project/simplibs-regex/) | 1.0.1 | Production | Compose regular expressions as Python objects that compile to an ordinary `re.Pattern`. |
| [`simplibs-patterns`](https://pypi.org/project/simplibs-patterns/) | 1.0.0 | Production | A ready-made vocabulary of regular expressions — dates, numbers, URLs, identifiers, formats. |
| [`simplibs-text`](https://pypi.org/project/simplibs-text/) | 1.1.0 | Production | Small safe steps that turn one text into another, as functions and as pipeline actions. |
| [`simplibs-markdown`](https://pypi.org/project/simplibs-markdown/) | 1.0.0 | Production | Markdown built from named, validated nodes that write escaped, well-formed text. |

### 📁 Paths, files and data

Paths you can trust, file content you can trust, and objects turned into data and back.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_FILES_DATA.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-path`](https://pypi.org/project/simplibs-path/) | 1.0.0 | Production | Normalize, check, ensure and scan paths and directory trees, without surprises. |
| [`simplibs-file`](https://pypi.org/project/simplibs-file/) | 1.0.1 | Production | Read, write, copy and inspect file content; writes are atomic by default. |
| [`simplibs-serialize`](https://pypi.org/project/simplibs-serialize/) | 1.0.1 | Production | Objects out as plain data, typed objects back; the annotation is the schema. |

### 💻 Terminal and logging

Styles for terminal text, the conversation with the person at the keyboard, and a logger that works the moment you create it.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_TERMINAL.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-style`](https://pypi.org/project/simplibs-style/) | 1.0.0 | Production | Terminal styles as plain Python objects, defined once and applied safely. |
| [`simplibs-cli`](https://pypi.org/project/simplibs-cli/) | 1.0.0 | Production | Prompts that ask again until the answer is acceptable, and the small parts of a command-line program. |
| [`simplibs-logger`](https://pypi.org/project/simplibs-logger/) | 1.0.0 | Production | A ready-to-use logger built on the standard `logging` module. |

### 🛠️ Developer utilities

Two stand-alone tools for the work around your code.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_DEV_UTILITIES.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-randomize`](https://pypi.org/project/simplibs-randomize/) | 1.0.0 | Production | A realistic value for any type hint, nested types included, from an extensible registry. |
| [`simplibs-signature`](https://pypi.org/project/simplibs-signature/) | 1.1.0 | Production | Build, copy and change the signature a function reports, and keep it valid. |

### 🗂️ Extractor suite — a folder in, one document out

The command, library and script that gather the text files of a folder into one cleaned document, with one add-on per
language.
[Group overview →](https://github.com/simplibs/simplibs/blob/main/docs/README_SIMPLIBS_EXTRACTOR.md)

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-extractor`](https://pypi.org/project/simplibs-extractor/) | 1.0.0 | Production | The core: selection, cleaning, rendering, writing and a report of every file. |
| [`simplibs-extractor-python`](https://pypi.org/project/simplibs-extractor-python/) | 1.0.0 | Production | Python: comments, docstrings, imports, decorators and outlines. |
| [`simplibs-extractor-javascript`](https://pypi.org/project/simplibs-extractor-javascript/) | 1.0.0 | Production | JavaScript and TypeScript, React included: comments, imports, requires, exports. |
| [`simplibs-extractor-css`](https://pypi.org/project/simplibs-extractor-css/) | 1.0.0 | Production | CSS, SCSS and Less: comments, imports and an outline of selectors. |
| [`simplibs-extractor-html`](https://pypi.org/project/simplibs-extractor-html/) | 1.0.0 | Production | HTML, Django and Jinja: comments, whitespace, outlines, and the code inside a page. |

### 🏗️ For library authors

| Library | Version | Status | What it gives you |
|---------|---------|--------|-------------------|
| [`simplibs-guide`](https://pypi.org/project/simplibs-guide/) | 1.0.0 | Production | The guides, templates and tools for building a library of the system: `simplibs-guide new` makes the files, `simplibs-guide check` lists what is not ready for the upload. |

---

## 🧩 How they fit together

Everything stands on **Core**. `simplibs-sentinels` and `simplibs-exception` sit at the very bottom; every other library
builds on `simplibs-exception`, and many on the rules and actions above it. Each group then adds its own layer, and
dependencies run one way only:

| Group | Builds on |
|-------|-----------|
| Core | nothing outside itself |
| Object family | Core |
| Paths, files and data | Core |
| Developer utilities | Core |
| Text, patterns and Markdown | Core, Paths, files and data (`markdown` writes through `file`) |
| Terminal and logging | Core, Paths, files and data, Object family (the logger) |
| Extractor suite | Core, Paths, files and data, Text, Terminal and logging |

* The **Object family** is a closed line of its own — `base`, `constant`, `object`, `mixins` — on top of Core.
* **Paths, files and data** form a line too: `path`, then `file`, then `serialize`.
* The **Extractor suite** is the top of the system: it needs Markdown, files, paths, the terminal libraries and the actions.
* **Developer utilities** stand beside the rest; no other library needs them at runtime.

Libraries higher up use the lower ones for real work, which puts them to a further test beside their own test suites.

➡️ [Dependency map: all libraries, layer by layer](https://github.com/simplibs/simplibs/blob/main/docs/DEPENDENCIES.md)

### Where it came from

simplibs began with a script. A project in React and Python needed its code handed to an AI in the most condensed form
possible — only the code, no imports, one marked block per file — and two small scripts did it. Turning them into a
library, `simplibs-extractor`, made it grow until it was unwieldy, so its parts were peeled off one by one into
libraries of their own, down through validation and structured errors to the lowest layer, `simplibs-sentinels`, and then
built back up: `exception`, `rules`, `validate`, `types`, `actions`. The object family grew alongside as a closed system
for deterministic objects; when a lighter `constant` was needed on its own, it was split into four libraries. The guide came
last, written from what the earlier libraries had taught.

➡️ [The road to simplibs](https://github.com/simplibs/simplibs/blob/main/docs/THE_ROAD_TO_SIMPLIBS.md) · [Timeline of releases](https://github.com/simplibs/simplibs/blob/main/docs/TIMELINE.md)

---

## 🔍 Honest notes

* **Young.** The whole ecosystem was built in 2026. Version 1.x means the public API is now stable, not that it has years
  of use behind it.
* **One author.** The ecosystem is written and maintained by one person, so the pace is one person's pace. Issues and
  discussions are welcome.
* **Not equally central.** The author considers Core and Paths, files and data the most valuable parts — the logic that
  gets reused from project to project. The extractor is why everything began and its natural top, but on its own it is
  likely less useful than the libraries it gave birth to.
* **Some libraries started as a means to something else.** `randomize` and `signature` were first built for the object
  family. `randomize` still feeds its test tools; `signature` turned out not to be needed there, and stays as a finished,
  stand-alone tool. `style` and `cli` were written because they belong together with `logger`, which is in everyday use.
* **Known limitations.** `simplibs-markdown` lists its own in its README.
* **Text tools serve other projects.** `regex`, `patterns`, `text` and `markdown` are the text-handling tools that the
  author's other projects need.

---

## ☯️ About simplibs

All libraries in the **simplibs** (Simple Libraries) ecosystem share a common
engineering philosophy:

* **Dyslexia-friendly:**
We actively minimize cognitive load. Code is atomized into small, self-contained units,
files are named directly after the logical task they perform, and explanations describe
*why* something is designed, not just *what* it is.
* **Programmer's Zen:**
Nothing should be missing, and nothing should be superfluous. We value clean execution
paths and robust, understandable code architectures over rushed, messy feature sets.
* **Defensive Style:**
We actively anticipate edge cases and failure modes so that only safe operational paths
remain. Our code is built to degrade gracefully rather than crash unexpectedly.
* **Minimalism:**
Find the most direct path to the goal in as few operational steps as possible without
taking shortcuts on safety, readability, or completeness.
* **Code as Craft:**
Code should be pleasant to look at, readable at a glance, and evoke structural harmony.
We treat software engineering as a precision trade.

---

### 🤝 Contributing & Community

This is an **open-source project** built with love and care. We strongly believe in
community collaboration and welcome any feedback, bug reports, or feature ideas!

* **Want to contribute?** Feel free to open an Issue or submit a Pull Request.
* **Want to get in touch?** If you'd like to discuss the project further, collaborate,
  or just say hello, feel free to open a GitHub Issue or start a Discussion.

---

### 👤 About the author

`simplibs` is written by Dalibor Sova ([Sudip2708](https://github.com/Sudip2708)), who started learning to program in
November 2021 and one day left a project for a moment to tidy up two small scripts. The moment is still going on.
➡️ [The road to simplibs](https://github.com/simplibs/simplibs/blob/main/docs/THE_ROAD_TO_SIMPLIBS.md)

---

### 📝 License

`simplibs` and every library of the ecosystem are released under the **MIT License**. Build great things!
