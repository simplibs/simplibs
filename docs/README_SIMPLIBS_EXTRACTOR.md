# 🗂️ `simplibs` — Extractor suite

A command, a library and a two-line script that gather the text files of a folder into **one document**: pick the files,
read them, clean their text with steps, render a Markdown (or plain) document, write it atomically and report what was
taken, what was left out and why. The core knows **no language**; what a project looks like comes from **profiles** that
add-on packages bring, one add-on per language. The extractor is where simplibs began — many of the libraries beneath it
were first written for it.

```bash
simplibs-extractor generic/all my_project
```

```
Extraction: generic/all
  source : /home/me/my_project
  target : /home/me/my_project/extraction.md (written)
  files  : 4 ok, 1 skipped, 0 errors
  size   : 133 B in -> 502 B out (~115 tokens)
  skipped: logo.png (binary or not UTF-8 text)
```

With an add-on installed (`pip install simplibs-extractor-python`), a language-aware profile is one word away:
`simplibs-extractor python src-clean my_project`.

```python
from simplibs.extractor import extract

result = extract(source="my_project")                # the same extraction from Python
print(result.success, result.target)                 # -> True /home/me/my_project/extraction.md
```

The extractor writes a **report, not a stream of prints**: every run returns an `ExtractionResult` that the command, a
script or your own code turns into text, an exit code or a log. Files that look like secrets are skipped unless you ask
for them, and by default only an earlier output of the extractor is overwritten. Every error of the suite raised in its
own name carries the mark `SimplibsExtractorError`.

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [`simplibs-extractor`](#-simplibs-extractor)
* [`simplibs-extractor-python`](#-simplibs-extractor-python)
* [`simplibs-extractor-javascript`](#-simplibs-extractor-javascript)
* [`simplibs-extractor-css`](#-simplibs-extractor-css)
* [`simplibs-extractor-html`](#-simplibs-extractor-html)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-extractor`](https://pypi.org/project/simplibs-extractor/) | 1.0.0 | Production | The core: selection, reading, cleaning, rendering, writing and the report; the command line and local script. On its own it takes every text file and changes nothing. |
| [`simplibs-extractor-python`](https://pypi.org/project/simplibs-extractor-python/) | 1.0.0 | Production | Python add-on: comments, docstrings, imports, decorators and outlines, read with `ast` and `tokenize`. |
| [`simplibs-extractor-javascript`](https://pypi.org/project/simplibs-extractor-javascript/) | 1.0.0 | Production | JavaScript and TypeScript add-on (React, JSX and TSX included): comments, imports, requires and exports. |
| [`simplibs-extractor-css`](https://pypi.org/project/simplibs-extractor-css/) | 1.0.0 | Production | CSS, SCSS and Less add-on: comments, imports and an outline of selectors and at-rules. |
| [`simplibs-extractor-html`](https://pypi.org/project/simplibs-extractor-html/) | 1.0.0 | Production | HTML, Django and Jinja add-on: comments, whitespace, outlines, and the code inside `<script>` and `<style>`. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

```
extractor  ◄──  extractor-python
     ▲
     ├────────  extractor-javascript  ◄──┐
     ├────────  extractor-css  ◄─────────┤
     └────────  extractor-html  ──────────┘
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-extractor` | `markdown`, `file`, `path`, `cli`, `logger`, `style`, `rules`, `actions`, `validate`, `exception` |
| `simplibs-extractor-python` | `extractor`, `text`, `actions`, `path`, `rules`, `validate`, `exception` |
| `simplibs-extractor-javascript` | `extractor`, `text`, `actions`, `path`, `rules`, `validate` |
| `simplibs-extractor-css` | `extractor`, `text`, `actions`, `path`, `rules`, `validate`, `types` |
| `simplibs-extractor-html` | `extractor`, `extractor-javascript`, `extractor-css`, `text`, `actions`, `path`, `rules`, `validate`, `types`, `exception` |

`pip install` is the whole installation of an add-on: it announces itself to the extractor through an entry point, so its
profiles show up in `simplibs-extractor --list-systems` with nothing to import. The HTML add-on installs the JavaScript
and CSS add-ons with it, because it hands the code inside a page to their steps. The steps of every add-on are also plain
functions (`str -> str`) you can use without the extractor.

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Gather a whole folder of text files into one Markdown document | `simplibs-extractor` (the command, or `extract`) |
| Hand a whole project to a reader — a person or an AI — as one cleaned file | `simplibs-extractor` plus the add-on of your language |
| Extract a Python project without comments, docstrings and imports | `simplibs-extractor-python` (`python/code-no-imports`) |
| Get an overview of classes and functions as signatures only | `simplibs-extractor-python` (`python/outline`) |
| Extract a JavaScript, TypeScript or React project | `simplibs-extractor-javascript` |
| Extract stylesheets, or list what they style | `simplibs-extractor-css` (`css/outline`) |
| Extract Django or Jinja templates and pages | `simplibs-extractor-html` (`html/django-clean`) |
| Drop a ready-to-run script into a folder | `simplibs-extractor` (`simplibs-extractor init`, `extract_here`) |
| Support another language or output format | `simplibs-extractor` (`register_profile`, `register_renderer`) |

[▲ Back to top](#-table-of-contents)

---

## 🗂️ `simplibs-extractor`

Six phases per run — select, read, clean, render, write, report — with every file accounted for: `ok`, `partial`,
`skipped` or `error`, with the reason. Without a terminal, a missing answer is an error with a message instead of a hang;
with one, the command asks for the system, the profiles and the source.

`pip install simplibs-extractor` · [PyPI](https://pypi.org/project/simplibs-extractor/) · [GitHub](https://github.com/simplibs/simplibs-extractor) · builds on `markdown`, `file`, `path`, `cli`, `logger`, `style`, `rules`, `actions`, `validate`, `exception`

| Group | Names | Description |
|-------|-------|-------------|
| Running | `extract`, `extract_many` | One extraction through all six phases, returning an `ExtractionResult`; several in a row, where a run that cannot start does not stop the others. |
| Scripts | `extract_here`, `generate_local_script` | Extract the folder a script lies in; write a ready-to-run `extract_here.py` that stores only the profile's key. |
| Profiles | `register_profile`, `get_profile`, `list_profiles`, `list_systems`, `expand_profile_keys` | Register a profile under its `system/name` key, look it up, list them, expand what a person typed into full keys. |
| Formats | `register_renderer`, `get_renderer`, `list_formats` | Add and look up output formats; `markdown` and `plain` are built in, registered through the same door. |
| Languages | `register_language`, `get_language`, `list_languages` | The code-fence language of a file suffix. |
| Add-ons | `by_suffix`, `load_plugins` | Give one step to a list of suffixes; let every installed add-on register its profiles, one failure never stopping another. |
| Data objects | `ExtractionConfig`, `Profile`, `ExtractionResult`, `FileReport`, `Entry` | What one run needs, a named set of selection rules and steps, the outcome of a run, what happened to one file, one file ready to render. |
| Output helpers | `RenderContext`, `build_tree`, `estimate_tokens`, `format_summary` | A renderer's context, a directory tree, a rough token estimate (characters ÷ 4), the readable summary of a result. |
| Testing | `assert_profile`, `assert_profile_identity`, `assert_profile_selection`, `assert_profile_steps` | Check a profile's name, which files it takes and what its steps do to a text, from data, one pytest subtest per value. |
| Types and constants | `FileStatus`, `OutputFormat`, `OverwritePolicy`, `StepsSpec`, `DEFAULT_PROFILE_KEY`, `GENERATED_MARKER` | The built-in profile is `generic/all`; every output starts with the marker `simplibs-extractor:generated`. |

**The command line:** `simplibs-extractor SYSTEM PROFILES [SOURCE]`, with `-o` (output folder), `--format`, `--overwrite`
(`overwrite`, `unique`, `backup`, `error`, `force`), `--no-tree`, `--dry-run`, `--include-secrets`, `-q` / `-v` / `-vv`,
`--no-color`, `--version`, `--list-systems`, `--list-profiles SYSTEM` and `init`. Exit code `0` is success, `1` means an extraction failed or nothing was selected, and
`2` means the command was refused before anything ran.

Full reference: [running](https://github.com/simplibs/simplibs-extractor/blob/main/docs/logic/README_EXTRACTOR_RUN.md),
[scripts](https://github.com/simplibs/simplibs-extractor/blob/main/docs/README_EXTRACTOR_SCRIPTS.md),
[registry](https://github.com/simplibs/simplibs-extractor/blob/main/docs/README_EXTRACTOR_REGISTRY.md),
[definitions](https://github.com/simplibs/simplibs-extractor/blob/main/docs/README_EXTRACTOR_DEFINITIONS.md),
[render](https://github.com/simplibs/simplibs-extractor/blob/main/docs/logic/README_EXTRACTOR_RENDER.md),
[command line](https://github.com/simplibs/simplibs-extractor/blob/main/docs/README_EXTRACTOR_CLI.md),
[testing](https://github.com/simplibs/simplibs-extractor/blob/main/docs/README_EXTRACTOR_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

## 🐍 `simplibs-extractor-python`

Teaches the extractor Python: which files are worth reading, how to take comments, docstrings, imports and decorators out
of a source, how to write an outline of its classes and functions. Python is read with `ast` and `tokenize`, never a
regex, so a `#` inside a string is left alone.

`pip install simplibs-extractor-python` · [PyPI](https://pypi.org/project/simplibs-extractor-python/) · [GitHub](https://github.com/simplibs/simplibs-extractor-python) · builds on `extractor`, `text`, `actions`, `path`, `rules`, `validate`, `exception`

| Group | Names | Description |
|-------|-------|-------------|
| Steps | `python_comment_spans`, `remove_python_comments`, `remove_python_docstrings` | Positions of the comments; remove comments; remove docstrings (an emptied body gets `pass`). |
| Steps | `remove_python_imports`, `remove_python_decorators`, `python_outline` | Remove imports at any depth; remove decorators; classes and functions as signatures without bodies, valid Python again. |
| Steps | `tidy_python_whitespace` | Clean up whitespace and leave strings exactly as they are. |
| Actions | `RemovePythonComments`, `RemovePythonDocstrings`, `RemovePythonImports`, `RemovePythonDecorators`, `PythonOutline`, `TidyPythonWhitespace` | The same steps as pipeline actions. |
| Presets | `PYTHON_CLEAN`, `PYTHON_NO_IMPORTS` | Ready-made chains: comments and docstrings out, imports stay; the logic only. |
| Profiles | `python/code-clean`, `python/code-no-imports`, `python/data-all`, `python/outline`, `python/src-clean` | The five profiles, with `PYTHON_PROFILES` as the tuple of all of them. |

Full reference: [steps](https://github.com/simplibs/simplibs-extractor-python/blob/main/docs/logic/README_EXTRACTOR_PYTHON_LOGIC.md),
[actions](https://github.com/simplibs/simplibs-extractor-python/blob/main/docs/README_EXTRACTOR_PYTHON_ACTIONS.md),
[presets](https://github.com/simplibs/simplibs-extractor-python/blob/main/docs/README_EXTRACTOR_PYTHON_PRESETS.md),
[profiles](https://github.com/simplibs/simplibs-extractor-python/blob/main/docs/README_EXTRACTOR_PYTHON_PROFILES.md).

[▲ Back to top](#-table-of-contents)

---

## 🟨 `simplibs-extractor-javascript`

JavaScript and TypeScript, React, JSX and TSX included. A small scanner that knows strings, template literals, regular
expressions and comments reads the source, so a `//` inside `"http://x"` is not a comment.

`pip install simplibs-extractor-javascript` · [PyPI](https://pypi.org/project/simplibs-extractor-javascript/) · [GitHub](https://github.com/simplibs/simplibs-extractor-javascript) · builds on `extractor`, `text`, `actions`, `path`, `rules`, `validate`

| Group | Names | Description |
|-------|-------|-------------|
| Steps | `js_comment_spans`, `strip_js_comments` | Positions of `//` and `/* */` comments, JSDoc included; remove them. |
| Steps | `remove_js_imports`, `remove_js_requires`, `strip_js_exports` | Remove ES `import` (a dynamic `import()` stays), CommonJS `require` declarations, and what only exports while keeping the declarations. |
| Actions | `StripJsComments`, `RemoveJsImports`, `RemoveJsRequires`, `StripJsExports` | The same steps as pipeline actions. |
| Presets | `JS_CLEAN`, `JS_NO_IMPORTS` | Comments out, imports and exports stay; the logic only. |
| File rules | `JS_FILES`, `JS_BASE` | `.js .jsx .ts .tsx .mjs .cjs .mts .cts`; the default choice without dot files. `dist/` is left out by every profile. |
| Profiles | `javascript/code-clean`, `javascript/code-no-imports`, `javascript/data-all`, `javascript/src-clean` | The four profiles, with `JS_PROFILES`. |

Full reference: [steps](https://github.com/simplibs/simplibs-extractor-javascript/blob/main/docs/logic/README_EXTRACTOR_JAVASCRIPT_LOGIC.md),
[actions](https://github.com/simplibs/simplibs-extractor-javascript/blob/main/docs/README_EXTRACTOR_JAVASCRIPT_ACTIONS.md),
[presets](https://github.com/simplibs/simplibs-extractor-javascript/blob/main/docs/README_EXTRACTOR_JAVASCRIPT_PRESETS.md),
[profiles](https://github.com/simplibs/simplibs-extractor-javascript/blob/main/docs/README_EXTRACTOR_JAVASCRIPT_PROFILES.md).

[▲ Back to top](#-table-of-contents)

---

## 🎨 `simplibs-extractor-css`

Stylesheets — CSS, SCSS and Less. A small scanner that knows strings and `url()` addresses reads them, so a `/*` inside
`content: "/*"` or a `//` inside an address is left alone. Each preset exists twice: `PLAIN` for `.css`, `LINE` for
`.scss` and `.less`, where `//` is a comment too.

`pip install simplibs-extractor-css` · [PyPI](https://pypi.org/project/simplibs-extractor-css/) · [GitHub](https://github.com/simplibs/simplibs-extractor-css) · builds on `extractor`, `text`, `actions`, `path`, `rules`, `validate`, `types`

| Group | Names | Description |
|-------|-------|-------------|
| Steps | `css_comment_spans`, `strip_css_comments` | Positions of the comments; remove them, optionally including `//` and keeping license comments. |
| Steps | `remove_css_imports`, `css_outline` | Remove `@import`, `@use` and `@forward`; the headers of the blocks, one per line, indented by depth. |
| Actions | `StripCssComments`, `RemoveCssImports`, `CssOutline` | The same steps as pipeline actions. |
| Presets | `CSS_PLAIN_CLEAN`, `CSS_PLAIN_NO_IMPORTS`, `CSS_PLAIN_OUTLINE`, `CSS_LINE_CLEAN`, `CSS_LINE_NO_IMPORTS`, `CSS_LINE_OUTLINE` | Clean, no imports and outline, for plain CSS and for the line-comment dialects. |
| File rules | `CSS_FILES`, `CSS_BASE`, `CSS_STRICT_EXCLUDE` | `.css .scss .less`; every stylesheet that is not hidden; minified files, packages of other people and generated output. |
| Profiles | `css/code-clean`, `css/code-no-imports`, `css/data-all`, `css/outline`, `css/src-clean` | The five profiles, with `CSS_PROFILES`. |

Full reference: [steps](https://github.com/simplibs/simplibs-extractor-css/blob/main/docs/logic/README_EXTRACTOR_CSS_LOGIC.md),
[actions](https://github.com/simplibs/simplibs-extractor-css/blob/main/docs/README_EXTRACTOR_CSS_ACTIONS.md),
[presets](https://github.com/simplibs/simplibs-extractor-css/blob/main/docs/README_EXTRACTOR_CSS_PRESETS.md),
[profiles](https://github.com/simplibs/simplibs-extractor-css/blob/main/docs/README_EXTRACTOR_CSS_PROFILES.md).

[▲ Back to top](#-table-of-contents)

---

## 🌐 `simplibs-extractor-html`

Pages and templates — Django and Jinja read as the templates they are, with the code inside `<script>` and `<style>`
handed to the steps of the JavaScript and CSS add-ons. A page is read by a scanner that knows tags, quoted values and raw
text, so a `>` inside `{% if a > b %}` does not end a tag. Whitespace tidying spares `<pre>`, `<textarea>`, `<script>` and
`<style>`.

`pip install simplibs-extractor-html` · [PyPI](https://pypi.org/project/simplibs-extractor-html/) · [GitHub](https://github.com/simplibs/simplibs-extractor-html) · builds on `extractor`, `extractor-javascript`, `extractor-css`, `text`, `actions`, `path`, `rules`, `validate`, `types`, `exception`

| Group | Names | Description |
|-------|-------|-------------|
| Page steps | `html_comment_spans`, `strip_html_comments`, `cleanup_html_whitespace`, `compact_html` | Find and remove HTML comments (conditional ones, server side includes and comments holding a `{% %}` tag kept by default); tidy or drop blank lines. |
| Page steps | `apply_to_html_blocks`, `html_outline` | Run the steps you give on the code inside `script` and `style`; landmarks, headings and every element with an `id`. |
| Template steps | `template_comment_spans`, `strip_template_comments`, `remove_template_imports`, `template_outline` | For Django and Jinja, with the `engine` required: `{# #}` and `{% comment %}`, `{% load %}` / `{% import %}`, the skeleton of `extends`, `include` and blocks. |
| Types | `TemplateEngine` | `"django"` or `"jinja"`; Nunjucks counts as Jinja. |
| Actions | `StripHtmlComments`, `StripTemplateComments`, `RemoveTemplateImports`, `CleanupHtmlWhitespace`, `CompactHtml`, `ApplyToHtmlBlocks`, `HtmlOutline`, `TemplateOutline` | The same steps as pipeline actions. |
| Profiles: pages | `html/code-clean`, `html/code-no-imports`, `html/data-all`, `html/outline`, `html/src-clean` | Every `.html` read as HTML; a Jinja suffix read as Jinja. |
| Profiles: Django | `html/django-clean`, `html/django-no-imports`, `html/django-outline`, `html/django-structure` | Every file read strictly as a Django template. |
| Profiles: Jinja | `html/jinja-clean`, `html/jinja-no-imports`, `html/jinja-outline`, `html/jinja-structure` | Every file read strictly as a Jinja template. |

Thirteen profiles in three families, with `HTML_PROFILES` as the tuple of all of them.

Full reference: [page steps](https://github.com/simplibs/simplibs-extractor-html/blob/main/docs/logic/README_EXTRACTOR_HTML_LOGIC.md),
[templates](https://github.com/simplibs/simplibs-extractor-html/blob/main/docs/logic/README_EXTRACTOR_HTML_TEMPLATES.md),
[actions](https://github.com/simplibs/simplibs-extractor-html/blob/main/docs/README_EXTRACTOR_HTML_ACTIONS.md),
[profiles](https://github.com/simplibs/simplibs-extractor-html/blob/main/docs/README_EXTRACTOR_HTML_PROFILES.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
