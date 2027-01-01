# 🧱 Dependency map

[← Back to the main README](https://github.com/simplibs/simplibs/blob/main/README.md)

The 27 libraries snap together like building bricks. Dependencies point one way and never form a cycle, and a library
brings only what it stands on. The libraries higher up use the lower ones for real work, which puts them to a further
test beside their own test suites. `simplibs-guide` stands apart and is not part of the map.

## The bricks

An arrow leads from a library to one that is built on it. To keep the picture readable, a link is left out when it is
already implied by a longer path; the table below lists every direct dependency.

```mermaid
flowchart TD
    sentinels["sentinels"] --> exception["exception"]
    exception["exception"] --> base["base"]
    exception["exception"] --> randomize["randomize"]
    exception["exception"] --> regex["regex"]
    exception["exception"] --> rules["rules"]
    exception["exception"] --> style_lib["style"]
    base["base"] --> constant["constant"]
    regex["regex"] --> patterns["patterns"]
    rules["rules"] --> types["types"]
    rules["rules"] --> validate["validate"]
    constant["constant"] --> object["object"]
    validate["validate"] --> signature["signature"]
    validate["validate"] --> actions["actions"]
    types["types"] --> actions["actions"]
    object["object"] --> mixins["mixins"]
    actions["actions"] --> path["path"]
    actions["actions"] --> text["text"]
    regex["regex"] --> text["text"]
    path["path"] --> file["file"]
    path["path"] --> cli["cli"]
    style_lib["style"] --> cli["cli"]
    file["file"] --> markdown["markdown"]
    file["file"] --> serialize["serialize"]
    constant["constant"] --> logger["logger"]
    style_lib["style"] --> logger["logger"]
    file["file"] --> logger["logger"]
    markdown["markdown"] --> extractor["extractor"]
    cli["cli"] --> extractor["extractor"]
    logger["logger"] --> extractor["extractor"]
    extractor["extractor"] --> extractor_css["extractor-css"]
    text["text"] --> extractor_css["extractor-css"]
    extractor["extractor"] --> extractor_javascript["extractor-javascript"]
    text["text"] --> extractor_javascript["extractor-javascript"]
    extractor["extractor"] --> extractor_python["extractor-python"]
    text["text"] --> extractor_python["extractor-python"]
    extractor_javascript["extractor-javascript"] --> extractor_html["extractor-html"]
    extractor_css["extractor-css"] --> extractor_html["extractor-html"]
```

## Layer by layer

*Layer* is the longest chain of libraries below. *Brings* counts all simplibs libraries installed with it. *Carries*
counts the libraries that need it, directly or indirectly.

| Layer | Library | Builds directly on | Brings | Carries |
|-------|---------|--------------------|--------|---------|
| 0 | `simplibs-sentinels` | — | 0 | 26 |
| 1 | `simplibs-exception` | `sentinels` | 1 | 25 |
| 2 | `simplibs-base` | `sentinels`, `exception` | 2 | 9 |
| 2 | `simplibs-randomize` | `sentinels`, `exception` | 2 | 0 |
| 2 | `simplibs-regex` | `exception` | 2 | 6 |
| 2 | `simplibs-rules` | `exception` | 2 | 16 |
| 2 | `simplibs-style` | `exception` | 2 | 7 |
| 3 | `simplibs-constant` | `sentinels`, `exception`, `base` | 3 | 8 |
| 3 | `simplibs-patterns` | `exception`, `regex` | 3 | 0 |
| 3 | `simplibs-types` | `exception`, `rules` | 3 | 13 |
| 3 | `simplibs-validate` | `sentinels`, `exception`, `rules` | 3 | 14 |
| 4 | `simplibs-object` | `sentinels`, `exception`, `base`, `constant` | 4 | 1 |
| 4 | `simplibs-signature` | `sentinels`, `exception`, `validate` | 4 | 0 |
| 4 | `simplibs-actions` | `sentinels`, `exception`, `rules`, `types`, `validate` | 5 | 12 |
| 5 | `simplibs-mixins` | `sentinels`, `exception`, `base`, `constant`, `object` | 5 | 0 |
| 5 | `simplibs-path` | `exception`, `rules`, `types`, `validate`, `actions` | 6 | 10 |
| 5 | `simplibs-text` | `exception`, `regex`, `types`, `validate`, `actions` | 7 | 4 |
| 6 | `simplibs-file` | `exception`, `rules`, `validate`, `actions`, `path` | 7 | 8 |
| 6 | `simplibs-cli` | `exception`, `rules`, `style`, `validate`, `path` | 8 | 5 |
| 7 | `simplibs-markdown` | `exception`, `file` | 8 | 5 |
| 7 | `simplibs-serialize` | `sentinels`, `exception`, `rules`, `validate`, `actions`, `path`, `file` | 8 | 0 |
| 7 | `simplibs-logger` | `exception`, `style`, `constant`, `validate`, `path`, `file` | 11 | 5 |
| 8 | `simplibs-extractor` | `exception`, `rules`, `style`, `validate`, `actions`, `path`, `cli`, `file`, `logger`, `markdown` | 14 | 4 |
| 9 | `simplibs-extractor-css` | `rules`, `types`, `validate`, `actions`, `path`, `text`, `extractor` | 17 | 1 |
| 9 | `simplibs-extractor-javascript` | `rules`, `validate`, `actions`, `path`, `text`, `extractor` | 17 | 1 |
| 9 | `simplibs-extractor-python` | `exception`, `rules`, `validate`, `actions`, `path`, `text`, `extractor` | 17 | 0 |
| 10 | `simplibs-extractor-html` | `exception`, `rules`, `types`, `validate`, `actions`, `path`, `text`, `extractor`, `extractor-css`, `extractor-javascript` | 19 | 0 |

*Taken from the `pyproject.toml` files of the releases current on 2027-01-01.*
