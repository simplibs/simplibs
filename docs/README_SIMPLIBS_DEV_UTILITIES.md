# 🛠️ `simplibs` — Developer utilities

Two stand-alone tools for the work around your code: generating realistic values for any type hint, and giving a
wrapper function the signature it really has. They are independent of each other, and no other simplibs library needs
either of them at runtime.

```python
from simplibs.randomize import randomize

randomize(int, min_value=5, max_value=5)                    # -> 5
type(randomize(dict[str, list[int]]))                       # -> <class 'dict'>
randomize(list[int | None], min_length=3, max_length=3)     # random: three items, each an int or None
```

```python
import inspect
from simplibs.signature import signature_copy

def original(a: int, b: str = "x", *args, **kwargs) -> bool: ...

@signature_copy(original, excepts=["b"])
def wrapper(*args, **kwargs):
    ...

str(inspect.signature(wrapper))     # -> '(a: int, *args, **kwargs) -> bool'
```

Every error raised by either library is a structured card of
[`simplibs-exception`](https://pypi.org/project/simplibs-exception/).

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [`simplibs-randomize`](#-simplibs-randomize)
* [`simplibs-signature`](#-simplibs-signature)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-randomize`](https://pypi.org/project/simplibs-randomize/) | 1.0.0 | Production | A realistic value for any type hint, nested types included, from an extensible registry of randomizers. |
| [`simplibs-signature`](https://pypi.org/project/simplibs-signature/) | 0.3.0 | In upgrade | Build, copy and change the signature a function reports, and keep it valid. |

*Status: **Production** = version 1.x, already revised against the simplibs guide. **In upgrade** = working and
published, still on its way to 1.0.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

They do not use each other; each stands on the core libraries only.

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-randomize` | `exception`, `sentinels` |
| `simplibs-signature` | `validate`, `exception`, `sentinels` |

`simplibs-randomize` also feeds the test-data tools of the object family's testing kits (`random_data_filler`,
`randomize_value`), through the optional `[testing]` extra of `simplibs-object`.

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Make a random but valid value for a type hint, for tests or mock data | `simplibs-randomize` (`randomize`) |
| Generate many values, or find the generator for a type | `simplibs-randomize` (`bulk_randomizer`, `get_randomizer`) |
| Teach it a type of your own, for the whole program or one block | `simplibs-randomize` (`add_randomizer`, `LocalRegistry`) |
| Make a `(*args, **kwargs)` wrapper report the signature it really has | `simplibs-signature` (`signature_copy`, `signature`) |
| Assemble or edit a signature from parameters and other functions | `simplibs-signature` (`create_signature`, `ParameterCollector`) |

[▲ Back to top](#-table-of-contents)

---

## 🎲 `simplibs-randomize`

Reads the type you already write in your annotations and builds a value of it: an `int`, a `list[dict[str, int | None]]`,
a member of your own `Enum`. Every value comes from a small function that checks its parameters, so a bad request is
refused with a clear error instead of a quiet wrong value. The functions live in a registry you can extend for the whole
program, or for one block of code only.

`pip install simplibs-randomize` · [PyPI](https://pypi.org/project/simplibs-randomize/) · [GitHub](https://github.com/simplibs/simplibs-randomize) · builds on `exception`, `sentinels`

**The entry points**

| Function | Description |
|----------|-------------|
| `randomize` | Generates a value of any type the library knows; extra keyword arguments go to the randomizer. |
| `get_randomizer` | Finds the randomizer of a type without calling it. |
| `bulk_randomizer` | Generates many values, or finds many randomizers, in one call. |

**The built-in randomizers** — 27 types in `ALL_DEFAULT`

| Group | Functions | Description |
|-------|-----------|-------------|
| Primitives | `randomize_bool`, `randomize_bytes`, `randomize_decimal`, `randomize_float`, `randomize_int`, `randomize_str` | Basic values in a range, with fixed decimals or a chosen alphabet. |
| Special | `randomize_path`, `randomize_uuid` | A file path (never touches the disk) and a version 4 UUID. |
| Temporal | `randomize_date`, `randomize_datetime`, `randomize_time`, `randomize_timedelta` | Dates and times inside a range, naive or timezone-aware. |
| Collections | `randomize_dict`, `randomize_list`, `randomize_set`, `randomize_tuple` | Built from a parametrized type such as `dict[str, list[int]]`; items are generated by `randomize`. |
| Structural | `randomize_enum`, `randomize_literal`, `randomize_union` | A member of an `Enum`, one value of a `Literal`, a variant of a `Union`. |
| Meta types | `randomize_any`, `get_none` | A value of one of several candidate types, or `None`. |

**Registries and tools**

| Name | Description |
|------|-------------|
| `RANDOMIZERS` | The global registry; your overrides win over the built-ins. |
| `LocalRegistry` | A registry active only inside its `with` block, then gone. |
| `RandomizersRegistry`, `RegistryBase` | The global registry class and the abstract base of both. |
| `add_randomizer`, `add_randomizers` | Register one or many randomizers. |
| `remove_randomizer`, `remove_randomizers`, `reset_randomizers` | Remove overrides, one, many or all. |
| `subclass_search` | Finds the randomizer of the nearest registered base class. |
| `ALL_DEFAULT` | The read-only mapping of every built-in randomizer, with sub-mappings by group. |
| `value_type_name` | A decorator that makes `randomize()` pass the requested type to your own randomizer. |

It does not generate values for a class by reading its `__init__`; what is missing you add with a registry, without
touching the library.

Full reference: [functions](https://github.com/simplibs/simplibs-randomize/blob/main/docs/README_RANDOMIZE_FUNCTIONS.md),
[primitives](https://github.com/simplibs/simplibs-randomize/blob/main/docs/randomizers/README_RANDOMIZE_PRIMITIVES.md),
[collections](https://github.com/simplibs/simplibs-randomize/blob/main/docs/randomizers/README_RANDOMIZE_COLLECTIONS.md),
[registry](https://github.com/simplibs/simplibs-randomize/blob/main/docs/registry/README_RANDOMIZE_REGISTRY.md),
[local registry](https://github.com/simplibs/simplibs-randomize/blob/main/docs/registry/README_RANDOMIZE_LOCAL_REGISTRY.md),
[value_type_name](https://github.com/simplibs/simplibs-randomize/blob/main/docs/tools/README_RANDOMIZE_VALUE_TYPE_NAME.md).

[▲ Back to top](#-table-of-contents)

---

## ✒️ `simplibs-signature`

A wrapper that takes `(*args, **kwargs)` hides everything from your editor, from `help()` and from documentation
generators. This library gives it the signature it really has — copied from the function it wraps, assembled from
parameters and other functions, or written by hand — and keeps it valid: parameters always end up in the order Python
requires, a name is never there twice, and a second `*args` can never sneak in. The decorators change only what
`inspect` *reports*; the call itself goes through unchanged.

`pip install simplibs-signature` · [PyPI](https://pypi.org/project/simplibs-signature/) · [GitHub](https://github.com/simplibs/simplibs-signature) · builds on `validate`, `exception`, `sentinels`

**Decorators — give a wrapper its real signature**

| Name | Description |
|------|-------------|
| `signature` | Assembles the signature from sources and, by default, the function itself. |
| `signature_copy` | Copies another callable's signature, with changes (`returns`, `extras`, `excepts`). |
| `signature_set` | Attaches a finished `inspect.Signature`. |
| `create_signature_decorator` | Turns a finished signature into a reusable decorator. |
| `apply_signature_to_wraps` | Wraps one function in a transparent wrapper with a given signature. |

**Orchestrators, collector and tools**

| Name | Kind | Description |
|------|------|-------------|
| `create_signature` | orchestrator | A signature from any mix of parameters and callables. |
| `copy_signature` | orchestrator | A changed copy of one callable's signature. |
| `ParameterCollector` | class | One valid, ordered set of parameters; `add_param`, `add_params`, `get_ordered_params`. |
| `create_positional_parameter`, `create_keyword_parameter` | tool | Build one parameter. |
| `get_signature`, `set_signature`, `compose_signature` | tool | Read a signature, attach one through `__signature__`, build and check one. |
| `add_params_to_signature`, `delete_params_from_signature`, `replace_return_annotation_in_signature` | tool | Return a changed copy of a signature. |
| `ARGS`, `KWARGS` | constant | Ready-made `*args` and `**kwargs` parameters. |

**Options every builder shares:** `accept_double` and `replace_double` (what happens when a name appears twice),
`include_variadic`, `include_binding` (drop `self` and `cls`) and `flat_to_kwargs` (everything keyword-only).

Full reference: [decorators](https://github.com/simplibs/simplibs-signature/blob/main/docs/README_SIGNATURE_DECORATORS.md),
[orchestrators](https://github.com/simplibs/simplibs-signature/blob/main/docs/README_SIGNATURE_ORCHESTRATORS.md),
[collector](https://github.com/simplibs/simplibs-signature/blob/main/docs/README_SIGNATURE_PARAMETER_COLLECTOR.md),
[tools](https://github.com/simplibs/simplibs-signature/blob/main/docs/README_SIGNATURE_TOOLS.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
