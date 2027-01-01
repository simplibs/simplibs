# 🧬 `simplibs` — Object family

Four libraries that make deterministic objects out of declarations: a validated value of one type, a value calculated
from other values and kept in step with them, and the behaviours you add one at a time. They were once one library and
now form one closed system — each layer stands on the one below it, so a program that needs only constants does not
carry the code of objects and mixins.

```python
from simplibs.object import create_simple_object

Width = create_simple_object("Width", default=2, value_type=int)
Height = create_simple_object("Height", default=3, value_type=int)
Area = create_simple_object(
    "Area",
    inners=(Width, Height),
    logic=lambda width, height: width * height,
    decompose=lambda value: (value // 3, 3),
)

area = Area()
area.value                    # -> 6
area.width = 5
area.value                    # -> 15
area.value = 30
area.width                    # -> 10
```

A mistake in a definition is an error when the class is written, not a surprise at first use, and every error is a
structured card of [`simplibs-exception`](https://pypi.org/project/simplibs-exception/).

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [A note on why four libraries](#a-note-on-why-four-libraries)
* [`simplibs-base`](#-simplibs-base)
* [`simplibs-constant`](#-simplibs-constant)
* [`simplibs-object`](#-simplibs-object)
* [`simplibs-mixins`](#-simplibs-mixins)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-base`](https://pypi.org/project/simplibs-base/) | 1.0.0 | Production | The engine of declarative classes: write-once metadata, mixins with checked definitions, instance building. |
| [`simplibs-constant`](https://pypi.org/project/simplibs-constant/) | 1.0.0 | Production | One value of one type, with a default and a rule, checked before it can be used wrong. |
| [`simplibs-object`](https://pypi.org/project/simplibs-object/) | 1.0.0 | Production | Composite constants: a value calculated from inner constants, split back into them, never out of step. |
| [`simplibs-mixins`](https://pypi.org/project/simplibs-mixins/) | 1.0.0 | Production | Behaviours composed onto constants and objects: compare, calculate, copy, serialize, undo. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

A straight line: every library uses only the ones to its left.

```
base  ◄──  constant  ◄──  object  ◄──  mixins
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-base` | `exception`, `sentinels` |
| `simplibs-constant` | `base`, `exception`, `sentinels` |
| `simplibs-object` | `constant`, `base`, `exception`, `sentinels` |
| `simplibs-mixins` | `object`, `constant`, `base`, `exception`, `sentinels` |

`simplibs-base` creates no instance by itself: *what* an instance is belongs to the layer above it. `constant` and
`object` are two such layers, and `base` can in theory carry other layers too.

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Build your own kind of declarative class, or write a mixin | `simplibs-base` (`SimpleBase`, `SimpleMixin`) |
| Hold one value of one type, with a default and a rule | `simplibs-constant` (`SimpleConstant`, `create_constant_class`) |
| Calculate a value from other constants and keep both directions in step | `simplibs-object` (`SimpleObject`, `create_simple_object`) |
| Make many such classes from a table, JSON, YAML or CSV | `simplibs-object` (`create_simple_object_bulk`) |
| Let an instance compare, calculate, copy, serialize or undo | `simplibs-mixins` (`Equality`, `Arithmetic`, `Serialization`, `History`) |

[▲ Back to top](#-table-of-contents)

---

## A note on why four libraries

The system began as a single library. `simplibs-constant` was needed on its own, by libraries that only want a validated
value, so the object logic was split off; the engine underneath both became `simplibs-base`, and the behaviours became
`simplibs-mixins`. Each layer now depends only on the layers below it.

[▲ Back to top](#-table-of-contents)

---

## 🧱 `simplibs-base`

The engine every class of the family stands on. A *declarative class* is a blueprint: when it is written, its names,
blueprint path and cache are calculated and locked; when it is called, the engine resolves the mixins, generates one
instance class for that combination and hands you an instance. Most programs never import `base` directly — it is for
those who build a new layer or write a mixin.

`pip install simplibs-base` · [PyPI](https://pypi.org/project/simplibs-base/) · [GitHub](https://github.com/simplibs/simplibs-base) · builds on `exception`, `sentinels`

**The classes of the root**

| Name | Description |
|------|-------------|
| `SimpleBase` | The root of declarative classes; holds only markers such as `__metadata__` and `__core_class__`. |
| `SimpleBaseMetadata` | The write-once record of a class: eight fields and three hooks a layer implements (`build_profile`, `instance_base_class`, `_process_user_data`). |
| `InstanceBase` | The root of every generated instance: the link to the metadata, reserved names, a readable `repr`. |
| `SimpleMixin` | The base of mixins: `_state_slots`, five fit flags, `_allowed_types`, and the hooks `init_mixins` and `contribute`. |
| `verify_mixin_definition` | Checks a mixin definition against ten rules. |
| `SimpleMeta` | The metaclass: calculates metadata when a class is written and turns a call into an instance. |

**The engine** *(for layer authors)*

| Folder | What it does | Names |
|--------|--------------|-------|
| `init_processors/` | Derives names and the blueprint path when a class is written | `create_names`, `split_class_name`, `calculate_blueprint_path` |
| `instance_builder/` | Builds an instance; the instance class is created once per mixin combination | `create_instance`, `get_instance_class`, `create_instance_class`, `build_class_namespace`, `InstanceProfile` |
| `mixin_plan/` | Turns mixins into a plan: C3 order, slots, contributions, init hooks | `MixinPlan`, `EMPTY_MIXIN_PLAN`, `resolve_mixins`, `linearize_mixins`, `check_requirements`, `collect_state_slots`, … |
| `protocols/` | Shapes for annotations | `SimpleBaseProtocol`, `InstanceBaseProtocol`, `SimpleMixinProtocol`, `SimpleMetaProtocol`, the `*Like` aliases, … |

Full reference: [SimpleBase](https://github.com/simplibs/simplibs-base/blob/main/docs/README_BASE_SIMPLE_BASE.md),
[InstanceBase](https://github.com/simplibs/simplibs-base/blob/main/docs/README_BASE_INSTANCE_BASE.md),
[mixin definition](https://github.com/simplibs/simplibs-base/blob/main/docs/README_BASE_MIXIN_DEFINITION.md),
[instance builder](https://github.com/simplibs/simplibs-base/blob/main/docs/metadata/README_BASE_INSTANCE_BUILDER.md),
[protocols](https://github.com/simplibs/simplibs-base/blob/main/docs/README_BASE_PROTOCOLS.md).

[▲ Back to top](#-table-of-contents)

---

## ⚛️ `simplibs-constant`

The atomic layer: small classes that each describe one kind of value. You declare the type, the default and, if you
need one, a rule; the class checks all three when it is written and validates every value afterwards. Calling the class
gives an instance holding one value, mutable or frozen, with any mixins you add. A write checks everything first and
stores afterwards, so a refused write changes nothing.

`pip install simplibs-constant` · [PyPI](https://pypi.org/project/simplibs-constant/) · [GitHub](https://github.com/simplibs/simplibs-constant) · builds on `base`, `exception`, `sentinels`

**Declaring and using a constant**

| Name | Description |
|------|-------------|
| `SimpleConstant` | The core class: derive from it and declare `_type`, `_default` and, optionally, `_validate`. |
| `_validate` | The rule to override; `False` rejects, `True` or `None` accept. |
| `validate_type` | Checks only the type of a value. |
| `validate` | Checks the type, then the rule. |
| `is_valid` | `validate` that never raises. |
| `normalize` | Returns the value to store; `None` becomes the default with `process_none=True`. |
| `bool_or_raise_validate_error` | Says no from inside `_validate`, with a reason. |
| `create_constant_class` | Writes the `class` statement for you from a call. |
| `SimpleConstantMetadata` | The write-once record of a constant class, read through `meta`. |
| `on_value_change`, `log_value_event` | The hook and the `DEBUG` log (logger `simplibs.constant`) of every value change. |

**For layers built on constant, and for tests**

| Name | Description |
|------|-------------|
| `shared_api/` | Twenty-two parts a layer above may import in one place (`process_type`, `create_value_property`, `write_value`, `plan_state`, …). |
| `protocols/` | Shapes for annotations: `SimpleConstantProtocol`, `AtomInstanceProtocol`, the `*Like` and `*Type` aliases, … |
| `assert_simple_constant` | One call runs the standard suite for your constant class; seven single asserts and a `TestMixin` sit behind it. |

Full reference: [SimpleConstant](https://github.com/simplibs/simplibs-constant/blob/main/docs/README_CONSTANT_SIMPLE_CONSTANT.md),
[creators](https://github.com/simplibs/simplibs-constant/blob/main/docs/README_CONSTANT_AUTOMATE_CREATORS.md),
[settings](https://github.com/simplibs/simplibs-constant/blob/main/docs/README_CONSTANT_SETTINGS.md),
[shared API](https://github.com/simplibs/simplibs-constant/blob/main/docs/README_CONSTANT_SHARED_API.md),
[testing](https://github.com/simplibs/simplibs-constant/blob/main/docs/README_CONSTANT_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

## 🧬 `simplibs-object`

The composite layer. A composite is a constant whose value is not stored but **calculated** from inner constants (or other
composites), and which can take a new value and **hand it down** to its inners. The tree stays consistent in both
directions, and immutability reaches every node. A write is planned and checked as one whole step, so a tree is never
left half written.

`pip install simplibs-object` · [PyPI](https://pypi.org/project/simplibs-object/) · [GitHub](https://github.com/simplibs/simplibs-object) · builds on `constant`, `base`, `exception`, `sentinels` · extras: `[yaml]`, `[testing]`

| Name | Kind | Description |
|------|------|-------------|
| `SimpleObject` | class | Base of every composite: declare `_type`, `_inners`, `_logic` and optionally `_decompose` and `_validate`. |
| `create_simple_object` | function | Makes a constant or composite class (or its instance) from arguments, with the same checks as a class body. |
| `create_object_class` | function | Makes a composite class from `inners`, `logic`, `value_type`, `validate`, `decompose`. |
| `create_simple_object_bulk` | function | Makes many classes at once from cases, dictionaries, table rows, or JSON, YAML or CSV text. |
| `BulkCase` | class | One definition of a bulk, with the arguments of `create_simple_object`. |
| `assert_simple_object` | testing | One call runs the whole set of checks a composite should pass; each step is a pytest subtest (pytest 9+). |

An instance gives you `area.value` and `area.width`; `Area(mutable=False)` refuses every assignment in its tree, and
`Area(as_atom=True)` shows the composite from outside as a value without inners. `set_inners(width=4, height=5)` writes
several inners at once, and `copy.copy` and `copy.deepcopy` give an independent tree.

Full reference: [SimpleObject](https://github.com/simplibs/simplibs-object/blob/main/docs/README_OBJECT_SIMPLEOBJECT.md),
[creators](https://github.com/simplibs/simplibs-object/blob/main/docs/README_OBJECT_AUTOMATE_CREATORS.md),
[bulk](https://github.com/simplibs/simplibs-object/blob/main/docs/README_OBJECT_BULK.md),
[protocols](https://github.com/simplibs/simplibs-object/blob/main/docs/README_OBJECT_PROTOCOLS.md),
[testing](https://github.com/simplibs/simplibs-object/blob/main/docs/testing/README_OBJECT_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

## 🧩 `simplibs-mixins`

The behaviour library of the family. A constant or composite stays small and holds a validated value; when an instance
should also compare, iterate, serialize, undo or count in steps, you name the mixins at the moment you create it. A
combination that makes no sense is refused right there.

```python
from simplibs.constant import create_constant_class
from simplibs.mixins import Arithmetic, Equality

Price = create_constant_class("Price", default=100)
price = Price(mixins=(Arithmetic, Equality))
(price + 20).value == 120       # -> True
price == 100                    # -> True
```

`pip install simplibs-mixins` · [PyPI](https://pypi.org/project/simplibs-mixins/) · [GitHub](https://github.com/simplibs/simplibs-mixins) · builds on `object`, `constant`, `base`, `exception`, `sentinels` · extra: `[testing]`

| Group | Mixin | Description |
|-------|-------|-------------|
| Core | `Serialization` | `to_dict`, `to_json`, `from_dict`, `from_json`, `update_constants`. |
| Core | `NodesTuple`, `NodesIndex`, `Snapshot`, `Infrastructure` | The foundation: nodes, indexes, snapshots, changes by name. |
| Collections | `CollectionBase`, `Iterable`, `Mapping`, `Collection` | Dict-like composites: `keys()`, iteration, `obj[key]`, `get()`, `in`, `len()`. |
| Comparison | `Equality` | `==` and `hash()`; equal only within one blueprint. |
| Comparison | `Ordering` | `<`, `<=`, `>`, `>=`. |
| Representation | `ValueDisplay`, `ValueFormatting` | `repr()` and `str()` show the value; `format()`, f-strings, `bytes()`, `bool()`. |
| Interfaces | `Call`, `ContextManager`, `ClassGetItem` | `obj(width=5)` without changing the instance; `with obj:`; `SomeClass[int]`. |
| Lifecycle | `Copyable`, `PickleState`, `PickleReduce`, `Lifecycle` | `copy`, `deepcopy` and `pickle`, or all together. |
| Numeric | `Arithmetic`, `Inplace`, `Unary`, `Bitwise`, `Conversion` | `+ - * / // % **` (new instance); `+=` and the others; `-obj`, `abs`; bit operators; `int()`, `float()`, `round()`. |
| Immutable | `ImmutableMethods`, `ImmutableMethodsWithInners` | Changed copies: `with_value`, `with_changes`, … and a `with_<name>()` for every node. |
| Steppers | `Volume`, `Equalizer` | A value stepper with steps, limits and limit actions; a `<name>_stepper` for every node. |
| Shortcuts | `InnersProperty`, `MetaShortcuts` | Properties for the inners of nested composites; `name_snake`, `value_type`, `default`, `is_atom`. |
| State | `DefaultState`, `DirtyTracking`, `Permission`, `History` | Reset and clone; `is_dirty` and `mark_clean()`; `lock()` and `unlock()`; `undo`, `redo`, jumps, diff, export. |
| Testing | `assert_simple_mixin`, `MixinCase`, `bulk_test` | Full check of one mixin on a test class; scenarios as data, run together (pytest 9+). |

Full reference: [core](https://github.com/simplibs/simplibs-mixins/blob/main/docs/README_MIXINS_CORE.md),
[collections](https://github.com/simplibs/simplibs-mixins/blob/main/docs/dunders/README_MIXINS_COLLECTIONS.md),
[comparison](https://github.com/simplibs/simplibs-mixins/blob/main/docs/dunders/README_MIXINS_COMPARISON.md),
[numeric](https://github.com/simplibs/simplibs-mixins/blob/main/docs/dunders/README_MIXINS_NUMERIC.md),
[immutable](https://github.com/simplibs/simplibs-mixins/blob/main/docs/others/README_MIXINS_IMMUTABLE.md),
[state](https://github.com/simplibs/simplibs-mixins/blob/main/docs/others/README_MIXINS_STATE.md),
[testing](https://github.com/simplibs/simplibs-mixins/blob/main/docs/README_MIXINS_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
