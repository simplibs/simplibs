# 🛤️ The road to simplibs

[← Back to the main README](https://github.com/simplibs/simplibs/blob/main/README.md)

Behind every library there is code. Behind this one there is also a person who did not plan to write 27 of them.

## It began with two scripts

I was building a web project in React and Python and kept handing its code to an AI. To spend as little of the
conversation as possible, I wrote two small scripts that pulled out only the code: no imports, no comments, no
documentation.

The project was nearly done when I stepped aside for a moment to turn those two scripts into one proper library, an
extractor. The moment grew. After about half a year the extractor was so large and had so many different parts that I
could no longer find my way around it comfortably.

## Taking it apart

So I started moving parts out into smaller libraries that the extractor would only use, and that others could use too.
Validation was the first to break away. It turned out that validation and errors could live apart, and while the error
library was taking shape, one more small piece came loose: the shared sentinels, which became the lowest brick of the
system.

## Building it back up

From that bottom brick I worked upwards again, rewriting everything I had prepared for the extractor and everything
that appeared on the way. At the end of the climb stood the extractor itself, much slimmer, with an add-on for each
language.

The [timeline](https://github.com/simplibs/simplibs/blob/main/docs/TIMELINE.md) shows releases, not work. The quiet
months between April and July 2026 were busy ones: much of the code behind the later libraries was written then,
mostly the first, undivided version of `object`, and `signature`, which in the end `object` did not even need. The
commits of that period live in a project that is not public. A release is only the cherry on top.

I built simplibs in daily conversation with AI assistants. They explained, argued and reviewed with me; the decisions,
and the responsibility for them, are mine.

## The whole way so far

| When              | What                | How                                                                                                                                  |
|-------------------|---------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| 11/2021 – 04/2023 | Python              | Self-study following Andrej Blaha's materials                                                                                        |
| 04/2023 – 07/2023 | HTML, CSS, SQLite   | Web application programmer course at IT Network                                                                                      |
| 07/2023 – 11/2023 | Flask, SQLAlchemy   | Learning by building [poustovnik-english](https://github.com/Sudip2708/poustovnik-english)                                           |
| 11/2023 – 06/2024 | Django              | Learning on [DjangoBlogWeb](https://github.com/Sudip2708/DjangoBlogWeb)                                                              |
| 06/2024 – 07/2024 | AI                  | [A manual on using AI](https://github.com/Sudip2708/AI-manual) for older people                                                      |
| 07/2024 – 08/2024 | Vue                 | [Vue and its integration with Django](https://github.com/Sudip2708/Learning-VUE-with-AI)                                             |
| 08/2024 – 04/2025 | Python              | Smaller personal projects, among them the first idea of [log_this](https://github.com/Sudip2708/log_this)                            |
| 04/2025 – 08/2025 | React               | Universal page templates of my own (still in progress)                                                                               |
| 08/2025 – 03/2026 | Python              | The extractor: the base code that simplibs grew from                                                                                 |
| 03/2026 – 01/2027 | Python              | simplibs                                                                                                                             |

## What comes next

Perhaps a few more add-ons for the extractor, which will also show whether
[`simplibs-guide`](https://github.com/simplibs/simplibs-guide) works as well on a new library as on the old ones. And
then back to that React project. It is almost done. I have heard that before.
