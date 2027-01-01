# 🧱 `simplibs` — Core libraries

Six small libraries that every other simplibs library stands on: shared sentinels, structured errors, validation
rules, ready-made validation, named validated types and pipeline actions. Install only the one you need — each
pulls in just the core libraries below it.

```python
from simplibs.types import int_positive, str_email
from simplibs.validate import validate_call

@validate_call
def register(age: int_positive, email: str_email) -> None:
    ...

register(25, "user@example.com")   # validated automatically
register(-5, "not-an-email")       # raises ValidationError
```

Every error the libraries of this group report is a structured card of
[`simplibs-exception`](https://pypi.org/project/simplibs-exception/): what went wrong, what it got and how to fix it.
`rules`, `validate` and `actions` also mark their errors with a class of their own (`SimplibsRulesError`,
`SimplibsValidateError`, `SimplibsActionsError`), so one `except` catches everything a library raises in its own name.

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [A note on why six libraries](#a-note-on-why-six-libraries)
* [`simplibs-sentinels`](#-simplibs-sentinels)
* [`simplibs-exception`](#-simplibs-exception)
* [`simplibs-rules`](#-simplibs-rules)
* [`simplibs-validate`](#-simplibs-validate)
* [`simplibs-types`](#-simplibs-types)
* [`simplibs-actions`](#-simplibs-actions)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-sentinels`](https://pypi.org/project/simplibs-sentinels/) | 1.0.0 | Production | Four shared sentinel values that keep "not given" apart from `None`. |
| [`simplibs-exception`](https://pypi.org/project/simplibs-exception/) | 1.5.1 | Production | An exception that reports what went wrong, what it got and how to fix it. |
| [`simplibs-rules`](https://pypi.org/project/simplibs-rules/) | 1.2.0 | Production | Composable validation rules — pure predicates, no transformation. |
| [`simplibs-validate`](https://pypi.org/project/simplibs-validate/) | 1.3.1 | Production | Entry points, ready-made validators and self-validating decorators. |
| [`simplibs-types`](https://pypi.org/project/simplibs-types/) | 1.1.0 | Production | Named, reusable validated types, built on the rules. |
| [`simplibs-actions`](https://pypi.org/project/simplibs-actions/) | 1.2.0 | Production | Ordinary functions turned into composable pipeline steps. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

The dependencies point one way only — every library uses only the ones to its left, and none uses one to its right.

```
sentinels  ◄──  exception  ◄──  rules  ◄──  validate
                                  ▲            ▲
                                types          │
                                  ▲            │
                                  └─── actions ┘
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-sentinels` | nothing — no dependencies at all |
| `simplibs-exception` | `sentinels` |
| `simplibs-rules` | `exception` |
| `simplibs-validate` | `rules`, `exception`, `sentinels` |
| `simplibs-types` | `rules`, `exception` |
| `simplibs-actions` | `rules`, `validate`, `types`, `exception`, `sentinels` |

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Tell "not given" from `None` | `simplibs-sentinels` (`UNSET`, `MISSING`, `DEFAULT`, `EMPTY`) |
| Raise an error that explains itself and how to fix it | `simplibs-exception` (`SimpleException`, `ParamError`, …) |
| Describe a condition as an object and combine it with `&`, `\|`, `~` | `simplibs-rules` (`is_integer & greater_than(0)`) |
| Check a value once, or validate a function from its type hints | `simplibs-validate` (`validate`, `validate_call`) |
| Reuse a named constraint across many annotations | `simplibs-types` (`int_positive`, `str_email`) |
| Chain functions into a pipeline with `>>`, `&` and `\|` | `simplibs-actions` (`to_action`, `sequence`, `fallback`) |

[▲ Back to top](#-table-of-contents)

---

## A note on why six libraries

Each one exists because a single job was pulled out of a bigger place. `simplibs-sentinels` exists so that the shared
`UNSET` is defined once instead of separately in every library. `simplibs-validate` used to contain the rule engine
itself; the engine moved to `simplibs-rules` so that the atomic predicates can be depended on without the entry points and
decorators. Small libraries with one direction of dependency mean you install only what you use.

[▲ Back to top](#-table-of-contents)

---

## 🔖 `simplibs-sentinels`

The smallest library of the ecosystem, with no dependencies: four values that give "not supplied", "absent", "use the
default" and "nothing there" each an identity of their own, so `None` can stay an ordinary value.

`pip install simplibs-sentinels` · [PyPI](https://pypi.org/project/simplibs-sentinels/) · [GitHub](https://github.com/simplibs/simplibs-sentinels)

| Name | Kind | Description |
|------|------|-------------|
| `UNSET` | sentinel | A value was not supplied or has not been set. |
| `MISSING` | sentinel | An expected value is absent from the input. |
| `DEFAULT` | sentinel | The default behaviour was explicitly requested. |
| `EMPTY` | sentinel | No associated value; the existing `inspect.Parameter.empty`, adopted as it is. |
| `UnsetType`, `MissingType`, `DefaultType` | type | The types of the three owned sentinels, for annotations such as `int \| None \| UnsetType`. |
| `SentinelType` | base class | One instance per class, falsy, the same object after `copy` and `pickle`; the base for a sentinel of your own. |

It defines no errors of its own and raises none. Full reference:
[constants](https://github.com/simplibs/simplibs-sentinels/blob/main/docs/README_SENTINELS_CONSTANTS.md),
[types](https://github.com/simplibs/simplibs-sentinels/blob/main/docs/README_SENTINELS_TYPES.md).

[▲ Back to top](#-table-of-contents)

---

## 🎯 `simplibs-exception`

An exception that answers what went wrong, what it got and how to fix it. Every field is optional and the report shows
only the given ones — as a framed card, a plain list, one line or logfmt. It points at the line that *called* your code,
can be raised as any standard exception (so `except ValueError` keeps working), and the same report is available as data.

`pip install simplibs-exception` · [PyPI](https://pypi.org/project/simplibs-exception/) · [GitHub](https://github.com/simplibs/simplibs-exception) · builds on `sentinels`

**The exception and its settings**

| Name | Kind | Description |
|------|------|-------------|
| `SimpleException` | class | The exception: builds the report from the given fields (`value`, `label`, `expected`, `problem`, `context`, `how_to_fix`, …). |
| `SimpleExceptionData` | class | The state as a dataclass, with `to_dict()`, `to_debug_dict()` and `to_json()`. |
| `SimpleExceptionSettings` | class | Global defaults, validated when assigned (`MESSAGE_MODE`, `GET_LOCATION`, `VALUE_TRUNCATION_LENGTH`, …). |

**The shared tree of errors** — raised by every simplibs library, grouped by what failed

| Name | Description |
|------|-------------|
| `SimpleError` | Root of all named, categorized errors; never raised directly. |
| `ValidationError` → `ParamError` | A value failed a condition → a function or constructor parameter failed validation. |
| `StateError` → `InitializationError`, `ConfigurationError` | An object is not in the state an operation needs → used before initialized, or configuration missing or invalid. |
| `ResourceError` → `NotFoundError`, `AlreadyExistsError`, `AccessError` | A problem with an identifiable resource → it does not exist, already exists, or cannot be accessed. |
| `OperationError` | A runtime operation or process failed while executing. |
| `ConversionError` | A value could not be converted from one type or format to another. |
| `DependencyError` | A required dependency is missing, incompatible or failed to load. |
| `build_validation_error` | Builds a `ValidationError` naming the rule a value broke. |
| `with_exception()` | A copy of an existing error that can also be caught as the given classes, typically the marker of a library. |

**Output modes, tools and testing**

| Name | Kind | Description |
|------|------|-------------|
| `PRETTY`, `SIMPLE`, `ONELINE`, `LOG` | mode | Framed card (default), the same without frame, one line, logfmt for log aggregators. |
| `ModeBase` | base class | The base of your own mode; write one method, `_render(data)`. |
| `raise_location_offset` | decorator | Makes an error point at the caller of a helper, not at the helper. |
| `raise_with_location_offset` | function | Raises an exception with its reported location moved. |
| `bool_or_exception` | function | Returns `False` or raises the configured exception, by one flag. |
| `SimpleExceptionDataProtocol`, `SimpleExceptionProtocol`, `ModeBaseProtocol` | protocol | The shapes of the state, a whole exception and an output mode. |
| `assert_exception_class`, `assert_exception_function`, `exceptions_bulk_test` | testing (pytest 9+) | Audit an exception class or function, or a whole list of cases as one matrix; 11 smaller helpers sit behind them. |
| `assert_exception_origin` | testing | A static check of a whole library: every error card carries the library's marker and a well-formed `error_name`. |

Full reference: [exception](https://github.com/simplibs/simplibs-exception/blob/main/docs/README_EXCEPTION.md),
[settings](https://github.com/simplibs/simplibs-exception/blob/main/docs/README_SETTINGS.md),
[errors](https://github.com/simplibs/simplibs-exception/blob/main/docs/exceptions/README_EXCEPTIONS.md),
[modes](https://github.com/simplibs/simplibs-exception/blob/main/docs/modes/README_MODES.md),
[tools](https://github.com/simplibs/simplibs-exception/blob/main/docs/tools/README_BOOL_OR_EXCEPTION.md),
[testing](https://github.com/simplibs/simplibs-exception/blob/main/docs/testing/README_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

## 📏 `simplibs-rules`

Composable validation rules built on one `Rule` abstraction: pure predicates that only answer "does this value satisfy
me?" and never transform it. Rules combine with `&`, `|` and `~`, fail with a structured diagnostic, and understand
Python's typing annotations. Every rule exists as a class (`IsInteger`) and as a snake_case shortcut (`is_integer`).

`pip install simplibs-rules` · [PyPI](https://pypi.org/project/simplibs-rules/) · [GitHub](https://github.com/simplibs/simplibs-rules) · builds on `exception`

**Containers — composing other rules**

| Rule | Shortcut | Description |
|------|----------|-------------|
| `AllOf` | `all_of` | Logical AND across rules. Behind `&`. |
| `AnyOf` | `any_of` | Logical OR across rules. Behind `\|`. |
| `Not` | `negate` | Logical NOT of one rule. Behind `~`. |
| `NoneOf` | `none_of` | The value must satisfy none of the given rules. |
| `ForEach` | `for_each` | Validates every item of an iterable. |
| `ForEachKey`, `ForEachValue` | `for_each_key`, `for_each_value` | Validates every key or value of a mapping; a failing value is named by its key. |
| `Compose` | `compose` | Transforms the value before checking it. |
| `Described` | — | Behaves like the wrapped rule but describes itself with a fixed text. |

**Predicates — atomic checks**

| Folder | What it checks | Rules |
|--------|----------------|-------|
| `numeric/` | Kind and state of numbers | `IsBool`, `IsInteger`, `IsFloat`, `IsDecimal`, `IsNumber`, `IsPrimitiveNumber`, `IsZero`, `IsNan`, `IsInfinity`, `IsPi`, `IsEven`, `IsOdd`, `IsFinite` |
| `strings/` | Content and shape of strings | `IsString`, `Contains`, `IsSubstringOf`, `StartsWith`, `EndsWith`, `Regex`, `IsBlank`, `NotBlank`, `IsAlnum`, `IsAlpha`, `IsAscii`, `IsDigitString`, `IsLowercase`, `IsTitlecase`, `IsUppercase`, `IsIdentifier`, `IsPrintable`, `IsWhitespace` |
| `comparisons/` | Order and equality | `Equals`, `NotEquals`, `GreaterThan`, `GreaterOrEqual`, `LessThan`, `LessOrEqual`, `InRange` |
| `collections/` | Membership and set relations | `IsContainer`, `HasItem`, `HasKey`, `HasKeys`, `AllUnique`, `IsSubsetOf`, `IsSupersetOf` |
| `introspection/` | Type and capabilities | `IsInstance`, `IsType`, `IsSubclass`, `IsDataclass`, `IsCallable`, `IsHashable`, `IsIterable`, `IsReiterable`, `HasAttribute`, `HasLength` |
| `logic/` | Identity, membership, your own rule | `Is`, `IsNot`, `IsIn`, `NotIn`, `UserRule` |
| `checkers/` | Emptiness and truth | `IsEmpty`, `NotEmpty`, `IsNone`, `IsTrue`, `IsFalse` |
| `arithmetic/` | Arithmetic relations | `CloseTo`, `DivisibleBy`, `HasRemainder` |

**Annotation-driven evaluation and testing**

| Name | Kind | Description |
|------|------|-------------|
| `IsTyping` | rule | Recursively turns an annotation (`list[int]`, `dict[str, int] \| None`, `Literal[...]`, …) into a rule tree. |
| `build_typing_rule` | function | The functional entry point of the same annotation decomposition. |
| `IsAny` | rule | Always passes; stands for `typing.Any`. |
| `SimplibsRulesError` | marker | Carried by every error card of the library. |
| `assert_rule_contract` | testing | Audits any `Rule`: results, return modes, exception consistency, description text, `__slots__`. |

Full reference: [containers](https://github.com/simplibs/simplibs-rules/blob/main/docs/rules/README_RULE_CONTAINERS.md),
[numeric](https://github.com/simplibs/simplibs-rules/blob/main/docs/rules/README_RULE_PREDICATE_NUMERIC.md),
[strings](https://github.com/simplibs/simplibs-rules/blob/main/docs/rules/README_RULE_PREDICATE_STRINGS.md),
[typing](https://github.com/simplibs/simplibs-rules/blob/main/docs/rules/README_RULE_TYPING.md),
[testing](https://github.com/simplibs/simplibs-rules/blob/main/docs/testing/README_TESTING_ASSERTS_RULE_CONTRACT.md).

[▲ Back to top](#-table-of-contents)

---

## ⚖️ `simplibs-validate`

The validation layer on top of `simplibs-rules`: it turns a rule — or a whole function signature — into an actual check.
One `validate()` call, a ready-made `validate_*` wrapper for common types, or a decorator that validates a function or
dataclass from its own type hints.

`pip install simplibs-validate` · [PyPI](https://pypi.org/project/simplibs-validate/) · [GitHub](https://github.com/simplibs/simplibs-validate) · builds on `rules`, `exception`, `sentinels`

**Entry points and ready-made validators**

| Name | Description |
|------|-------------|
| `validate` | Evaluates a rule (or plain callable) against a value; returns or raises by the flags given. |
| `raise_invalid` | Raises the diagnostic error for a rule without evaluating it — for values your own code already found invalid. |
| `validate_bool` | A boolean, optionally against an exact expected value. |
| `validate_int` | An integer: comparisons, range, divisibility, remainder. |
| `validate_float` | A float: comparisons, range, approximate equality, finiteness. |
| `validate_number` | Any number (`int`, `float`, `Decimal`, `complex`): comparisons, range, membership. |
| `validate_str` | A string: length, prefix, suffix, substring, regex, blankness, membership. |
| `validate_container` | Any non-string container: length, uniqueness, membership, subset or superset, per-item rule. |
| `validate_mapping` | A mapping: length, single or multiple key membership. |
| `validate_type` | A class: subclass, identity, membership. |

Each `validate_*` is a thin wrapper over its matching `*_rule(...)` factory; build the rule once and reuse it when you
validate in a loop.

**Decorators, tools and testing**

| Name | Kind | Description |
|------|------|-------------|
| `validate_call` | decorator | Validates a function's arguments (and optionally its return value) against its own annotations on every call. |
| `validate_dataclass` | decorator | Validates every field against its annotation when an instance is constructed. |
| `log_this` | decorator | Entry, exit, timing and exception logging for any function, independent of validation. |
| `validated_type` | tool | Names a reusable `Annotated[type, rule(s)]` combination once. |
| `override_rules` | tool | Builds the `overrides=` mapping the decorators expect from keyword arguments. |
| `unwrap_call_decorators`, `get_call_decorator_settings` | tool | Remove the `validate_call` and `log_this` layers of a callable, or read their options first (`CallDecoratorSettings`). |
| `assert_validate_wrapper`, `assert_type_contract`, `assert_type_validate_call_integration` | testing | Audit a `validate_*` wrapper, a validated type, and a type's behaviour under `@validate_call`. |

**Errors:** `ValidationError` for an invalid runtime value, `ParamError` for a mistake in setting up a rule or decorator,
both marked with `SimplibsValidateError`. With `exception=`, the decorators also mark every failed validation with a
class of yours.

Full reference: [validators](https://github.com/simplibs/simplibs-validate/blob/main/docs/validators/README_VALIDATORS.md),
[exceptions](https://github.com/simplibs/simplibs-validate/blob/main/docs/README_EXCEPTIONS.md),
[decorators](https://github.com/simplibs/simplibs-validate/blob/main/docs/decorators/README_DECORATORS.md),
[tools](https://github.com/simplibs/simplibs-validate/blob/main/docs/tools/README_TOOLS.md).

[▲ Back to top](#-table-of-contents)

---

## 🧩 `simplibs-types`

A pure type-definition library: a catalog of 136 ready-made `Annotated` types for constraints that come up again and
again, so `Annotated[int, greater_than(0)]` is written once as `int_positive`. Every type carries its own docstring,
readable on hover. Parameterless presets are ready-made constants; parameterized ones (`int_gt`, `str_length_range`) are
factories that build a fresh type per call.

`pip install simplibs-types` · [PyPI](https://pypi.org/project/simplibs-types/) · [GitHub](https://github.com/simplibs/simplibs-types) · builds on `rules`, `exception`

| Family | Presets | What it covers | Examples |
|--------|---------|----------------|----------|
| Numeric | 62 | Sign, zero, parity, ranges, fixed values, integers of 8 to 64 bits, ports, percentages, coordinates, NaN and infinity; `True` and `False` are not numbers | `int_positive`, `int_port`, `int_uint8`, `float_probability`, `float_latitude`, `int_float_finite` |
| String | 39 | Emptiness and blankness, character classes, naming styles, shapes such as email, URL, UUID, semantic version and ISO date, length, patterns | `str_not_blank`, `str_slug`, `str_email`, `str_semver`, `str_iso_date`, `str_one_of` |
| Collections | 27 | Non-emptiness, length and length ranges, uniqueness and rules for items, keys and values of `dict`, `list`, `set`, `tuple` | `list_not_empty`, `list_unique`, `list_of`, `list_length_range`, `dict_values_of` |
| Bytes | 6 | Emptiness and length of `bytes` | `bytes_not_empty`, `bytes_length_range` |
| Boolean | 2 | A boolean that must be `True` or `False` | `bool_true`, `bool_false` |

The table lists representative names; the full catalog with every parameter is in the references.
Full reference: [int](https://github.com/simplibs/simplibs-types/blob/main/docs/README_INT.md),
[float](https://github.com/simplibs/simplibs-types/blob/main/docs/README_FLOAT.md),
[int or float](https://github.com/simplibs/simplibs-types/blob/main/docs/README_INT_FLOAT.md),
[string](https://github.com/simplibs/simplibs-types/blob/main/docs/README_STR.md),
[collections](https://github.com/simplibs/simplibs-types/blob/main/docs/README_COLLECTION.md),
[bytes](https://github.com/simplibs/simplibs-types/blob/main/docs/README_BYTES.md),
[bool](https://github.com/simplibs/simplibs-types/blob/main/docs/README_BOOL.md).

[▲ Back to top](#-table-of-contents)

---

## 🔗 `simplibs-actions`

Turns ordinary functions — sync or async — into `Action` objects, single-purpose pipeline steps that chain with plain
Python operators: no pipeline framework, no DSL. Type-checked construction and calls, native `acall` for async, and
structured diagnostics on failure. An action prints as its composition (`sequence(strip, shout)`), and with
`exception=` a library can mark the validation errors of its own actions.

`pip install simplibs-actions` · [PyPI](https://pypi.org/project/simplibs-actions/) · [GitHub](https://github.com/simplibs/simplibs-actions) · builds on `rules`, `validate`, `types`, `exception`, `sentinels`

**Creating and composing**

| Name | Kind | Description |
|------|------|-------------|
| `to_action` | decorator | Turns a function into an `Action` class — the everyday way. |
| `create_action` | function | The same, without the decorator, for building actions dynamically. |
| `Action` | base class | One contract (`__call__`, `acall`) plus composition: `then`, `>>`, `&`, `\|`, `resolve_action`. |

**Built-in containers**

| Name | Description |
|------|-------------|
| `sequence` | Chains any number of steps left to right. |
| `parallel` | Runs several actions over the same input and returns a flat tuple; concurrent through `acall`. |
| `fallback` | Tries one action; on failure runs another or returns the original data. |
| `guard` | Hard gate: passes data through or raises, by a rule or condition. |
| `branch` | Soft conditional: runs one of two actions, no error either way. |
| `for_each` | Applies an action to every item of an iterable and collects the results. |
| `retry` | Retries an action up to N times on failure. |
| `tap` | Runs an action for its side effect and returns the original data. |
| `log_action` | Logs the data flowing through one point of the pipeline, unchanged. |
| `lambda_action` | Adapts a raw callable into an `Action`. |
| `identity`, `constant` | No-op, or a fixed value regardless of input. |

Every container also ships under a more descriptive alias (`guarded_action`, `run_in_sequence`, `pass_through`, …).

**Testing:** `assert_action` audits an action's whole contract; `assert_action_alias` checks identity and a smoke test of an alias.

Full reference: [Action](https://github.com/simplibs/simplibs-actions/blob/main/docs/README_ACTION.md),
[containers](https://github.com/simplibs/simplibs-actions/blob/main/docs/README_CONTAINERS.md),
[creator](https://github.com/simplibs/simplibs-actions/blob/main/docs/README_CREATOR.md),
[decorator](https://github.com/simplibs/simplibs-actions/blob/main/docs/README_DECORATOR.md),
[testing](https://github.com/simplibs/simplibs-actions/blob/main/docs/README_TESTING_ASSERT_ACTION.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
