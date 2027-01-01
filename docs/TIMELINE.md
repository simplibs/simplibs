# 🗓️ simplibs timeline

[← Back to the main README](https://github.com/simplibs/simplibs/blob/main/README.md)

Every release from March 29, 2026 to January 1, 2027.

## March – the first building blocks

The project starts by reserving the `simplibs` namespace and releasing the first two libraries. Work with function signatures follows.

- **March 29** — `simplibs` 0.1.0 — namespace reserved, overview of the ecosystem
- **March 29** — `sentinels` 0.1.0 — first release: shared sentinels
- **March 30** — `exception` 0.1.0 — first release: a structured exception
- **March 30** — `exception` 0.1.1 — fixes to README, imports and type hints
- **March 30** — `signature` 0.1.0 — first release: decorators and signature composition

## April – first extensions

The first libraries gain new features and their interfaces are gradually unified.

- **April 8** — `signature` 0.2.0 — flat mode (`flat_to_kwargs`)
- **April 11** — `exception` 0.2.0 — unified rendering and output modes
- **April 13** — `signature` 0.2.1 — fixed dependency on exception
- **April 13** — `signature` 0.2.2 — README: `signature_from` → `@signature`

## July and August – releases resume, new directions

After months of work without releases, in which much of the later code was written, releases resume. The first stable version of the exception system arrives and new parts of the ecosystem appear.

- **July 16** — `exception` 1.0.0 — breaking: `value_label` → `label`
- **July 18** — `exception` 1.0.1 — fixed `skip_locations` validation
- **August 12** — `randomize` 0.1.0 — first release: a random value for a type hint
- **August 24** — `object` 0.1.0 — first release: constants and objects

## September – the architecture takes shape

Separate tools start to form a connected system. Rules, validation and types are split apart, new libraries arrive and dependencies are rearranged.

- **September 7** — `exception` 1.0.2 — fixed return type of `maybe_subtest`
- **September 7** — `object` 0.1.1 — fixed the `skip_locations` field
- **September 7** — `randomize` 0.1.1 — fixed the `skip_locations` field
- **September 7** — `signature` 0.2.3 — fixed the `skip_locations` field
- **September 8** — `validate` 0.1.0 — first release: validation and rules
- **September 22** — `rules` 0.1.0 — first release: the `Rule` class
- **September 23** — `exception` 1.1.0 — shared exception tree
- **September 23** — `exception` 1.1.1 — exceptions re-exported from the root
- **September 23** — `exception` 1.1.2 — `build_validation_error` re-exported
- **September 23** — `rules` 0.2.0 — `raise_invalid` moved to validate
- **September 23** — `validate` 0.2.0 — breaking: the rule core split off into rules
- **September 24** — `exception` 1.1.3 — testing tool `compare_values`
- **September 24** — `rules` 0.2.1 — new string rules (`IsIdentifier` and others)
- **September 24** — `rules` 0.2.2 — better test asserts for sequences
- **September 24** — `types` 0.1.0 — first release: preset types
- **September 24** — `validate` 0.2.1 — better `assert_type_contract`
- **September 25** — `actions` 0.1.0 — first release: actions and pipelines
- **September 25** — `simplibs` 0.1.1 — README: new packages and architecture
- **September 25** — `types` 0.2.0 — types rewritten to native `Annotated`
- **September 27** — `sentinels` 0.2.0 — `EMPTY` is an alias of `inspect.Parameter.empty`
- **September 28** — `actions` 0.2.0 — async support (`acall`)
- **September 30** — `regex` 0.1.0 — first release: regular expressions from objects

## October – fast growth

Libraries for regular expressions, paths, files, the terminal, Markdown, serialization and text appear, and the first larger whole for extracting source code.

- **October 1** — `patterns` 0.1.0 — first release: 349 ready-made expressions
- **October 2** — `regex` 0.2.0 — repeatable nodes, container changes
- **October 5** — `regex` 0.3.0 — `assert_pattern` with context (finds)
- **October 5** — `regex` 0.3.1 — removed a needless dependency on validate
- **October 5** — `regex` 0.4.0 — renamed presets
- **October 8** — `rules` 0.3.0 — rule descriptions with `describe()`
- **October 11** — `exception` 1.1.4 — fixed the OSError family
- **October 11** — `path` 0.1.0 — first release: work with paths
- **October 12** — `validate` 0.3.0 — breaking: `log_this` shortens large values
- **October 13** — `rules` 0.4.0 — breaking: `Iterable[T]` rejects one-shot iterators
- **October 13** — `validate` 0.3.1 — requires rules 0.4.0
- **October 14** — `actions` 0.2.1 — fixed async detection in asserts
- **October 15** — `actions` 0.2.2 — fixed the “unknown” logger
- **October 15** — `path` 0.1.1 — public `path.tools`
- **October 17** — `file` 0.1.0 — first release: reading and writing files
- **October 20** — `style` 0.1.0 — first release: terminal styles
- **October 21** — `markdown` 0.1.0 — first release: Markdown from nodes
- **October 24** — `cli` 0.1.0 — first release: terminal prompts
- **October 24** — `logger` 0.1.0 — first release: `SimpleLogger`
- **October 27** — `serialize` 0.1.0 — first release: serialization and back
- **October 29** — `text` 0.1.0 — first release: text editing
- **October 30** — `extractor` 0.1.0 — first release: a folder into one document
- **October 31** — `extractor` 0.1.1 — fixed loading of add-ons

## November – widening and strengthening

The base libraries keep developing and the family of extractor add-ons grows. Testing and correctness checks improve.

- **November 1** — `extractor-python` 0.1.0 — first release: the Python add-on
- **November 1** — `path` 0.2.0 — new rules for paths
- **November 1** — `text` 0.2.0 — annotations and more functions
- **November 2** — `extractor` 0.2.0 — helpers for add-ons
- **November 3** — `extractor-javascript` 0.1.0 — first release: the JS/TS add-on
- **November 7** — `signature` 0.3.0 — internals rewritten, some names changed
- **November 7** — `validate` 0.4.0 — breaking: `*args/**kwargs` annotate items
- **November 8** — `rules` 0.5.0 — `ForEachKey` and `ForEachValue`
- **November 8** — `validate` 0.4.1 — fixed the `Parameter.empty` default
- **November 15** — `extractor-css` 0.1.0 — first release: the CSS add-on
- **November 15** — `extractor-html` 0.1.0 — first release: the HTML add-on
- **November 17** — `exception` 1.1.5 — fixed `assert_function_raises`
- **November 17** — `regex` 0.4.1 — clearer notes on `assert_pattern`
- **November 17** — `rules` 0.5.1 — `assert_rule_contract` no longer skips silently
- **November 18** — `actions` 0.2.3 — `assert_action` rejects checks it cannot run
- **November 18** — `object` 0.1.2 — fixed a falsely passing immutability test
- **November 18** — `serialize` 0.1.1 — annotations in subtest names
- **November 18** — `validate` 0.4.2 — `assert_validate_wrapper` checks both directions

## December and New Year – stable releases

The guide appears, the libraries reach 1.0.0 one after another and the ecosystem gets a clearer structure. On the last day of the year all 27 libraries are at 1.x.

- **December 1** — `guide` 0.1.0 — first release: templates and tools
- **December 2** — `sentinels` 1.0.0 — stable, new package layout
- **December 4** — `guide` 0.2.0 — extended templates
- **December 10** — `exception` 1.2.0 — exceptions are hashable again
- **December 12** — `base` 0.1.0 — first release: the core of declarative classes
- **December 12** — `exception` 1.3.0 — fixes to type checking
- **December 13** — `constant` 0.1.0 — first release: the atomic constant
- **December 16** — `object` 0.2.0 — only the composite layer remains
- **December 16** — `randomize` 1.0.0 — stable, new error names
- **December 17** — `base` 1.0.0 — stable, copying of instances
- **December 17** — `mixins` 0.1.0 — first release: behaviours for constants and objects
- **December 18** — `object` 1.0.0 — stable, one-step writing
- **December 19** — `constant` 1.0.0 — stable, atomic writing
- **December 19** — `guide` 0.3.0 — the apply script can move and delete files
- **December 19** — `simplibs` 0.2.0 — README as a map of the ecosystem, 7 overviews
- **December 20** — `mixins` 1.0.0 — stable, atomic writes
- **December 20** — `rules` 1.0.0 — stable, errors prefixed `RULES_`
- **December 22** — `types` 1.0.0 — stable, new types, bool is no longer a number
- **December 22** — `validate` 1.0.0 — stable, stricter decorators
- **December 22** — `validate` 1.1.0 — new `unwrap_call_decorators`
- **December 23** — `signature` 1.0.0 — stable, unified error names
- **December 24** — `actions` 1.0.0 — stable, new error names
- **December 24** — `regex` 1.0.0 — stable, immutable nodes, no `Flag.LOCALE`
- **December 24** — `text` 1.0.0 — stable, error names end in `_ERROR`
- **December 25** — `exception` 1.4.0 — new method `with_exception()`
- **December 25** — `guide` 0.4.0 — new checks and templates
- **December 26** — `exception` 1.5.0 — check `assert_exception_origin`
- **December 26** — `patterns` 1.0.0 — stable, `OPERATOR` is now a factory
- **December 26** — `rules` 1.1.0 — `regex` can match the whole string
- **December 26** — `validate` 1.2.0 — decorators take an `exception` parameter
- **December 26** — `validate` 1.2.1 — the error mark is checked through `exception`
- **December 27** — `actions` 1.1.0 — `exception` parameter, one-shot iterator fixes
- **December 27** — `exception` 1.5.1 — fixed Pyright and mypy reports
- **December 27** — `guide` 0.5.0 — the library mark in decorators too
- **December 27** — `rules` 1.2.0 — unusual inputs end with an own card
- **December 27** — `types` 1.1.0 — `str_matches` supports `full_match`
- **December 27** — `validate` 1.3.0 — reading decorator settings, safer `log_this`
- **December 27** — `validate` 1.3.1 — fixes to `log_this` and `exception`
- **December 28** — `actions` 1.2.0 — readable `repr` of actions
- **December 28** — `signature` 1.1.0 — the error mark for rejected arguments too
- **December 28** — `style` 1.0.0 — stable, decorators for `async` too
- **December 28** — `text` 1.1.0 — the mark `SimplibsTextError`
- **December 29** — `cli` 1.0.0 — stable, error names end in `_ERROR`
- **December 29** — `path` 1.0.0 — stable, `path.tools` → `path.shared_api`
- **December 30** — `file` 1.0.0 — stable, `rename_file` removed
- **December 30** — `logger` 1.0.0 — stable, built on `constant`
- **December 30** — `markdown` 1.0.0 — stable, stricter escaping
- **December 30** — `serialize` 1.0.0 — stable, stricter JSON
- **December 31** — `extractor` 1.0.0 — stable, does not overwrite foreign files
- **December 31** — `extractor-css` 1.0.0 — stable, processing fixes
- **December 31** — `extractor-html` 1.0.0 — stable, code-loss fixes
- **December 31** — `extractor-javascript` 1.0.0 — stable, JSX fixes
- **December 31** — `extractor-python` 1.0.0 — stable, safe whitespace cleaning
- **December 31** — `file` 1.0.1 — fixes for Python 3.13 and 3.14
- **December 31** — `regex` 1.0.1 — fixed tests on Python 3.14
- **December 31** — `serialize` 1.0.1 — fixed tests on Python 3.14
- **January 1** — `guide` 1.0.0 — the first stable release of the guide
- **January 1** — `simplibs` 1.0.0 — the first stable release of the ecosystem map

---

## What the timeline shows

In nine months the project grew from a few first tools into **27 separate libraries**, with shared foundations, rules,
testing tools and a guide of its own. Much of that work was rewriting, separating responsibilities, fixing, testing and
unifying.

On Christmas Eve **fourteen libraries** were at 1.x; on December 31, **all 27**.

*`simplibs-guide` is a companion, not one of the 27 libraries. `simplibs` is the namespace and the map.*
