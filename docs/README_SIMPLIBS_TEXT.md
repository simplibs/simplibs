# 📝 `simplibs` — Text, patterns and Markdown

Four libraries for working with text as plain Python: build regular expressions from objects, reach for a ready-made
vocabulary of patterns, change a text with small safe steps, and write well-formed Markdown without assembling strings
by hand.

```python
from simplibs.text import remove_matches, keep_line_range, add_line_numbers

remove_matches("a.b a.b\nA.B\n", "a.b")        # -> 'A.B\n'      (a str is literal; the line that went blank is gone)
keep_line_range("1\n2\n3\n4\n", 2, 3)           # -> '2\n3\n'     (counted from 1, both ends included)
add_line_numbers("a\nb\nc\n", start=10)         # -> '10: a\n11: b\n12: c\n'
```

Every library here reports a wrong call as a structured card of
[`simplibs-exception`](https://pypi.org/project/simplibs-exception/): what went wrong and how to fix it. Each library
marks its errors with a class of its own (`SimplibsRegexError`, `SimplibsPatternsError`, `SimplibsTextError`,
`SimplibsMarkdownError`).

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [`simplibs-regex`](#-simplibs-regex)
* [`simplibs-patterns`](#-simplibs-patterns)
* [`simplibs-text`](#-simplibs-text)
* [`simplibs-markdown`](#-simplibs-markdown)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-regex`](https://pypi.org/project/simplibs-regex/) | 1.0.1 | Production | Compose regular expressions as Python objects that compile to an ordinary `re.Pattern`. |
| [`simplibs-patterns`](https://pypi.org/project/simplibs-patterns/) | 1.0.0 | Production | A ready-made vocabulary of regular expressions — dates, numbers, URLs, identifiers, formats. |
| [`simplibs-text`](https://pypi.org/project/simplibs-text/) | 1.1.0 | Production | Small safe steps that turn one text into another, as plain functions and as pipeline actions. |
| [`simplibs-markdown`](https://pypi.org/project/simplibs-markdown/) | 1.0.0 | Production | Markdown built from named, validated nodes that write escaped, well-formed text. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

```
regex  ◄──  patterns
  ▲
  └─────────  text
file   ◄──  markdown
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-regex` | `exception` |
| `simplibs-patterns` | `regex`, `exception` |
| `simplibs-text` | `regex`, `actions`, `validate`, `types`, `exception` |
| `simplibs-markdown` | `file` (to write the result atomically), `exception` |

`simplibs-markdown` and `simplibs-regex` share one architectural shape — a base class, composable containers and
presets — with `simplibs-rules`, so knowing one makes the others familiar. `simplibs-file`, which `markdown` writes
through, belongs to the [paths, files and data](README_SIMPLIBS_FILES_DATA.md) group.

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Build a regular expression without writing regex syntax | `simplibs-regex` (`Sequence`, `Group`, `Repeat`, `RegexPattern`) |
| Match a date, URL, email, UUID, version or number | `simplibs-patterns` (`ISO_DATE`, `URL`, `EMAIL_ADDRESS`, `UUID`) |
| Remove, keep or replace parts of a text, or number its lines | `simplibs-text` (`remove_matches`, `keep_line_range`, `add_line_numbers`) |
| Clean characters or convert between snake, camel and kebab case | `simplibs-text` (`remove_diacritics`, `to_snake_case`) |
| Chain text steps into a pipeline with `>>` | `simplibs-text` (the `actions` and `presets`) |
| Write a Markdown document, table or alert from Python | `simplibs-markdown` (`Document`, `Table`, `NOTE`) |

[▲ Back to top](#-table-of-contents)

---

## 🧬 `simplibs-regex`

Builds regular expressions from small, composable `Regex` objects instead of a raw pattern string. Nodes combine with
plain Python operators (`+`, `|`); each syntax family `re` supports — quantifiers, groups, lookarounds — collapses into
one parameterized node, and the whole tree compiles to a real `re.Pattern`. A built node is immutable.

`pip install simplibs-regex` · [PyPI](https://pypi.org/project/simplibs-regex/) · [GitHub](https://github.com/simplibs/simplibs-regex) · builds on `exception`

```python
from simplibs.regex.elements import Literal
from simplibs.regex.presets.character_types import DIGIT
from simplibs.regex.presets.quantifiers import ONE_OR_MORE
from simplibs.regex.presets.groups import NAMED_GROUP
from simplibs.regex.compiler import RegexPattern

year = NAMED_GROUP(ONE_OR_MORE(DIGIT), "year")
RegexPattern(Literal("born:") + Literal(" ") + year).search("born: 2026 in Prague").group("year")  # -> "2026"
```

**Containers — nodes that combine other nodes**

| Class | Description |
|-------|-------------|
| `Sequence` | Concatenation of nodes. Behind `+`. |
| `Alternation` | Logical OR of nodes. Behind `\|`. |
| `Repeat` | Unifies all 14 quantifier syntaxes. |
| `Group` | Unifies all 6 group syntaxes (capturing, named, atomic, flags). |
| `Lookaround` | Unifies all 4 lookaround syntaxes. |
| `Conditional` | Group-existence branching. |

**Elements, flags, compiler and testing**

| Name | Kind | Description |
|------|------|-------------|
| `Literal` | element | Literal text, auto-escaped. |
| `RawPattern` | element | Escape hatch for raw regex syntax with no dedicated node. |
| `Anchor`, `AnyCharacter` | element | Zero-width position assertions; the `.` wildcard. |
| `CharacterType`, `CharacterClass`, `CharacterRange`, `CharacterCode` | element | Built-in classes (`\d`, `\w`), `[...]`, ranges, character-code escapes. |
| `GroupReference` | element | Backreferences by number or name. |
| `Flag` | enum | `ASCII`, `IGNORECASE`, `MULTILINE`, `DOTALL`, `UNICODE`, `VERBOSE`, with the restrictions `re` enforces. |
| `RegexPattern` | compiler | Compiles a tree once; `search`, `match`, `fullmatch`, `findall`, `finditer`, `sub`, `subn`, `split`. |
| `assert_pattern` | testing | Checks the exact pattern string a term renders and the texts it must and must not match. |

**Presets** — ready-made instances and factories, in eight modules: `anchors` (`START`, `END`, `WORD_BOUNDARY`), `any_character`
(`ANY`), `character_types` (`DIGIT`, `WHITESPACE`), `character_classes` (`LETTER`, `HEX_DIGIT`), `literals` (`TAB`,
`NEWLINE`), `quantifiers` (`OPTIONAL`, `ONE_OR_MORE`, `BETWEEN`), `groups` (`NAMED_GROUP`, `NON_CAPTURING`), `lookaround`
(`LOOKAHEAD`, `NEGATIVE_LOOKBEHIND`).

Full reference: [Regex class](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_CLASS.md),
[containers](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_CONTAINERS.md),
[elements](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_ELEMENTS.md),
[flags](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_FLAGS.md),
[compiler](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_COMPILER.md),
[presets](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_PRESETS.md),
[testing](https://github.com/simplibs/simplibs-regex/blob/main/docs/README_REGEX_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

## 📚 `simplibs-patterns`

A ready-made vocabulary of regular expressions: 307 named, documented terms in twelve domains, built on `simplibs-regex`. It holds no regex
construction logic of its own — `regex` provides the logic, `patterns` the vocabulary — and it re-exports the 41
foundational presets of `regex`. Terms are ASCII where the format is ASCII, and match a *shape*, not a truth: a regex
cannot check an IBAN check digit or that 31 February does not exist.

`pip install simplibs-patterns` · [PyPI](https://pypi.org/project/simplibs-patterns/) · [GitHub](https://github.com/simplibs/simplibs-patterns) · builds on `regex`, `exception`

```python
from simplibs.patterns import ISO_DATE
from simplibs.regex import RegexPattern

RegexPattern(ISO_DATE).search("Released on 2026-09-30.").group()   # -> "2026-09-30"
```

| Domain | Terms | What it covers | Examples |
|--------|-------|----------------|----------|
| `characters` | 37 | Single characters and character classes | `DECIMAL_DIGIT`, `SPACE`, `DASH`, `ESCAPED_CHARACTER` |
| `text` | 38 | Words, lines, quoted and bracketed text | `WORD`, `LINE`, `QUOTED_TEXT`, `TEXT_BETWEEN`, `TEXT_UNTIL` |
| `numbers` | 42 | Integers, decimals, bases, scientific notation, ranges | `INTEGER`, `DECIMAL`, `PERCENTAGE`, `PORT_NUMBER` |
| `identifiers` | 31 | Plain, dotted and role-specific names | `IDENTIFIER`, `QUALIFIED_NAME`, `VARIABLE_NAME`, `TAG_NAME` |
| `dates` | 20 | Calendar dates and their parts | `ISO_DATE`, `EUROPEAN_DATE`, `US_DATE`, `MONTH_NAME` |
| `times` | 26 | Times of day, time zones, timestamps | `ISO_TIME`, `TIMEZONE_OFFSET`, `UNIX_TIMESTAMP` |
| `structured` | 15 | Lists, pairs, delimited and wrapped items, mostly factories | `LIST_OF`, `DELIMITED_BY`, `KEY_VALUE_PAIR`, `WRAPPED_BY` |
| `formats` | 27 | Well-known text formats | `UUID`, `SEMVER`, `HEX_COLOR`, `IPV6_ADDRESS`, `JWT`, `SHA256` |
| `addresses` | 9 | Addresses of people and machines | `EMAIL_ADDRESS`, `PHONE_NUMBER`, `POSTAL_CODE` |
| `communication` | 16 | Email, handles, hashtags, headers | `EMAIL`, `HASHTAG`, `USERNAME`, `MESSAGE_ID` |
| `web` | 38 | URLs and their parts, domains, HTTP | `URL`, `HTTPS_URL`, `DOMAIN`, `HTTP_METHOD`, `HTTP_STATUS_CODE` |
| `programming` | 8 | Language-dependent code constructs, chosen with a `Language` enum | `COMMENT`, `STRING_LITERAL`, `KEYWORD`, `IMPORT`, `OPERATOR` |

Inside every domain terms sit in three folders: `pure/` (a named concept), `composed/` (a combination or a factory) and
`custom/` (a semantic decision such as a range or locale — read its notes). The table lists representative names; every
term is documented in its domain reference, for example
[dates](https://github.com/simplibs/simplibs-patterns/blob/main/docs/README_PATTERNS_DATES.md),
[numbers](https://github.com/simplibs/simplibs-patterns/blob/main/docs/README_PATTERNS_NUMBERS.md),
[formats](https://github.com/simplibs/simplibs-patterns/blob/main/docs/README_PATTERNS_FORMATS.md),
[web](https://github.com/simplibs/simplibs-patterns/blob/main/docs/README_PATTERNS_WEB.md).

[▲ Back to top](#-table-of-contents)

---

## ✂️ `simplibs-text`

One text in, one text out. Small steps that **remove**, **keep**, **replace** and **decorate** parts of a text, **clean**
its characters and **convert** between naming styles. Every step is a plain function (`str -> str`) and a pipeline
`Action` you can join with `>>`. A `str` pattern is searched literally, lines are separated by `"\n"` only, and a text
with nothing to change comes back untouched.

`pip install simplibs-text` · [PyPI](https://pypi.org/project/simplibs-text/) · [GitHub](https://github.com/simplibs/simplibs-text) · builds on `regex`, `actions`, `validate`, `types`, `exception`

| Group | Functions | Description |
|-------|-----------|-------------|
| Remove | `remove_spans`, `remove_matches`, `remove_lines_matching` | Cut character ranges, matches or whole matching lines; a line that went blank because of the cut disappears. |
| Remove | `remove_empty_lines`, `strip_trailing_spaces`, `squeeze_blank_lines`, `trim_blank_edges`, `dedent` | Tidy the whitespace: blank lines, line ends, edges, common indentation. |
| Keep | `keep_matches`, `keep_lines_matching`, `keep_line_range`, `keep_between` | Keep only matches, matching lines, a line range counted from 1, or the part between two markers. |
| Replace | `replace_matches`, `map_lines` | Replace matches by a literal text or a function's result; apply a function to every line. |
| Decorate | `add_line_numbers`, `indent`, `truncate`, `wrap` | Number lines, indent, shorten with a marker, wrap long lines keeping indentation. |
| Clean | `normalize_unicode`, `remove_diacritics`, `keep_ascii` | Unicode-aware character cleanup, for any script. |
| Clean | `remove_punctuation`, `replace_punctuation`, `remove_symbols`, `remove_non_alphanumeric` | Strip or replace punctuation, symbols and everything but letters and digits. |
| Case | `split_words`, `to_snake_case`, `to_kebab_case`, `to_camel_case`, `to_pascal_case` | Split a text or identifier into words; convert every line to a naming style. |
| Recipes | `cleanup_whitespace`, `compact` | Ready-made combinations: keep the structure, or keep only the shortest honest form. |

**As pipeline actions.** Every function above except the two recipes also exists as an `Action` of `simplibs-actions`
(`RemoveMatches`, `KeepLineRange`, `AddLineNumbers`, `ToSnakeCase`, …), configured once and called with one text. The
presets `CLEANUP_WHITESPACE` and `COMPACT` are the two recipes as ready-made chains. Actions and presets are imported from
their own folders, not from the root.

**Annotations** for your own signatures: `Pattern` (a literal `str`, `re.Pattern`, `Regex` tree or `RegexPattern`),
`Replacement`, `Span`, `LineNumber`, `UnicodeForm`.

`simplibs-text` is a sister of `simplibs-file`: that one moves text and bytes to and from the disk, this one changes the
text once it is in memory.

Full reference: [remove](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_REMOVE.md),
[keep](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_KEEP.md),
[replace](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_REPLACE.md),
[decorate](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_DECORATE.md),
[clean](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_CLEAN.md),
[case](https://github.com/simplibs/simplibs-text/blob/main/docs/logic/README_TEXT_CASE.md),
[actions](https://github.com/simplibs/simplibs-text/blob/main/docs/README_TEXT_ACTIONS.md),
[presets](https://github.com/simplibs/simplibs-text/blob/main/docs/README_TEXT_PRESETS.md).

[▲ Back to top](#-table-of-contents)

---

## 📝 `simplibs-markdown`

Builds Markdown out of small, named `Markdown` objects instead of hand-assembled strings. Nodes combine with the plain
`+` operator, each syntax family collapses into one parameterized node, and the finished tree writes ordinary Markdown —
to the screen, to a string or straight to a file, atomically.

`pip install simplibs-markdown` · [PyPI](https://pypi.org/project/simplibs-markdown/) · [GitHub](https://github.com/simplibs/simplibs-markdown) · builds on `file`, `exception`

```python
from simplibs.markdown import Paragraph, MarkdownText
from simplibs.markdown.presets import H1, BOLD, NOTE, BULLET_LIST

doc = (
    H1("simplibs")
    + Paragraph("Tiny libraries, " + BOLD("one job each") + ".")
    + NOTE("This text was written by Python.")
    + BULLET_LIST("regex", "markdown", "file")
)
print(MarkdownText(doc))
```

| Layer | Nodes | Description |
|-------|-------|-------------|
| Inline | `Text`, `Emphasis`, `InlineCode`, `Link`, `Entity`, `Math`, `Reference`, `LineBreak`, `InlineJoin` | Nodes inside a line: escaped text, emphasis, code spans, links and images in six forms, entities, formulas, mentions and issues. |
| Blocks | `Paragraph`, `Heading`, `CodeBlock`, `ThematicBreak`, `BlankLine`, `LinkDefinition`, `Footnote`, `Frontmatter`, `Html` | Lines of their own: headings in three styles, fenced or indented code, a YAML header, validated HTML. |
| Containers | `Document`, `Quote`, `List`, `ListItem`, `Table` | Nodes that hold blocks: a document, block quote or GitHub alert, bullet or ordered list with checkboxes, GFM table with alignment. |
| Output | `MarkdownText`, `to_file` | The finished text of a node (`text`, `lines`), and one call to write it to a file. |
| Presets | `H1`–`H6`, `BOLD`, `ITALIC`, `NOTE`, `TIP`, `WARNING`, `BULLET_LIST`, `NUMBERED_LIST`, `DETAILS`, `MERMAID`, `IMAGE`, … | Names for the things you write often; a preset only calls a node, so every check comes from the node itself. |

Escaping is cautious by design (`snake_case` becomes `snake\_case`), nodes do not implement `==` (compare their text), and
two consecutive lists with the same marker merge in CommonMark renderers.

Full reference: [Markdown class](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_BASE_CLASS.md),
[inline](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_INLINE.md),
[blocks](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_BLOCKS.md),
[containers](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_CONTAINERS.md),
[output](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_OUTPUT.md),
[presets](https://github.com/simplibs/simplibs-markdown/blob/main/docs/README_PRESETS.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
