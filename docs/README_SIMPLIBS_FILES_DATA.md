# 📁 `simplibs` — Paths, files and data

Three libraries for everyday work with the disk: paths you can trust, file content you can trust, and objects turned
into data and back. Every operation exists first as a plain function, and is then offered as a composable `Rule`
(for filters and validation) and as a pipeline `Action` (for chained processing). You can use the plain functions
without ever touching either.

```python
from simplibs.path import collect_files, rebase_path, ensure_parent_dir
from simplibs.path.rules import HasSuffix, IsHidden
from simplibs.file import read_json, write_json, copy_file

sources = collect_files("~/project", include_filter=HasSuffix(".py") & ~IsHidden())
target = rebase_path(sources[0], source_root="~/project", target_root="out", new_suffix=".md")
ensure_parent_dir(target)

settings = read_json("config.json")                         # a BOM-tolerant read, a card on a syntax error
write_json("out/index.json", {"files": 3}, sort_keys=True)  # serialized first, then swapped in atomically
copy_file("report.txt", "backup/report.txt")                # atomic, keeps permissions and times
```

Operations that fail explain exactly why through structured cards of
[`simplibs-exception`](https://pypi.org/project/simplibs-exception/), and the defaults are the safe ones: symlink-aware,
Windows-aware, atomic writes, nothing silently hidden. `path` and `file` also mark their errors with a class of their own
(`SimplibsPathError`, `SimplibsFileError`).

---

## 🧭 Table of Contents

* [Libraries at a glance](#-libraries-at-a-glance)
* [How they fit together](#-how-they-fit-together)
* [Which one do I need?](#-which-one-do-i-need)
* [`simplibs-path`](#-simplibs-path)
* [`simplibs-file`](#-simplibs-file)
* [`simplibs-serialize`](#-simplibs-serialize)

[⬅️ Back to main README](../README.md)

---

## 📦 Libraries at a glance

| Library | Version covered | Status | What it is |
|---------|-----------------|--------|------------|
| [`simplibs-path`](https://pypi.org/project/simplibs-path/) | 1.0.0 | Production | Normalize, check, ensure and scan paths and directory trees, without surprises. |
| [`simplibs-file`](https://pypi.org/project/simplibs-file/) | 1.0.1 | Production | Read, write, copy and inspect file content; writes are atomic by default. |
| [`simplibs-serialize`](https://pypi.org/project/simplibs-serialize/) | 1.0.1 | Production | Objects out as plain data, typed objects back; the annotation is the schema. |

*Status: **Production** = version 1.x, revised against the simplibs guide.*

[▲ Back to top](#-table-of-contents)

---

## 🧩 How they fit together

```
path  ◄──  file  ◄──  serialize
```

| Library | Builds directly on |
|---------|--------------------|
| `simplibs-path` | `rules`, `types`, `validate`, `actions`, `exception` |
| `simplibs-file` | `path`, `rules`, `validate`, `actions`, `exception` |
| `simplibs-serialize` | `file`, `path`, `rules`, `validate`, `actions`, `exception`, `sentinels` |

`path` works with the **paths** themselves, `file` with what is **inside** the files at those paths, and `serialize`
with the **objects** that become that content. The JSON functions of `serialize` are built directly on `write_json` and
`read_json` of `file`. Libraries elsewhere that write files go through `file`, for example
[`simplibs-markdown`](README_SIMPLIBS_TEXT.md#-simplibs-markdown).

[▲ Back to top](#-table-of-contents)

---

## 🎯 Which one do I need?

| You want to … | Use |
|---------------|-----|
| Normalize a path, map it to another root, change its suffix | `simplibs-path` (`normalize_path`, `rebase_path`, `change_suffix`) |
| Check a path safely, or guard against path traversal | `simplibs-path` (`is_within`, `is_path_writable`, `is_valid_filename`) |
| List files and folders, filtered by rules | `simplibs-path` (`collect_files`, `iter_paths`, `HasSuffix`) |
| Read or write text, lines, bytes or JSON | `simplibs-file` (`read_text`, `write_text`, `read_json`) |
| Copy, move, delete or back up a file safely | `simplibs-file` (`copy_file`, `move_file`, `backup_file`) |
| Write a file in several steps and replace it only on success | `simplibs-file` (`SafeFileWriter`) |
| Turn a dataclass or `list[date]` into JSON data and back, with exact error locations | `simplibs-serialize` (`serialize`, `deserialize`) |
| Teach it a type of your own | `simplibs-serialize` (`register_type`, `serialized_field`) |

[▲ Back to top](#-table-of-contents)

---

## 🧭 `simplibs-path`

Paths and directory trees, built around one idea: every operation is a well-behaved function first, then a `Rule`, then
an `Action`. Predicates never raise for disk problems, scans skip `.git`, `__pycache__`, `node_modules`, virtual
environments and IDE folders by default, and symlinks are followed when a path is normalized but never entered during a
scan, so link cycles cannot trap it.

`pip install simplibs-path` · [PyPI](https://pypi.org/project/simplibs-path/) · [GitHub](https://github.com/simplibs/simplibs-path) · builds on `rules`, `types`, `validate`, `actions`, `exception`

| Group | Functions | Description |
|-------|-----------|-------------|
| Transformers | `normalize_path`, `normalize_entry_path` | Absolute, `~`-expanded, collapsed path; the entry variant keeps a final symlink. |
| Transformers | `rebase_path`, `relativize_path`, `change_suffix`, `make_unique_path` | Map to another root, express relative to a root, replace a suffix, find a free `name (1).ext`. Nothing changes the disk. |
| Checks | `is_path_readable`, `is_path_writable`, `is_empty_dir`, `is_hidden_path` | Predicates that return `False` on any refusal by the operating system. |
| Checks | `is_within`, `is_valid_filename` | A symlink-safe path-traversal guard; a name usable on Windows and POSIX. |
| Ensure | `ensure_dir`, `ensure_file`, `ensure_parent_dir` | Make a state true; each returns the normalized path, so it chains. |
| Scanners | `collect_paths`, `collect_files`, `collect_dirs`, `iter_paths`, `filter_paths` | Sorted or lazy listings with include and exclude filters. |
| Shared API | `simplibs.path.shared_api`: five parts that libraries built on `path` can reuse. |
| Ignore sets | `DEFAULT_IGNORE_NAMES`, `IGNORE_VCS`, `IGNORE_ENV`, `IGNORE_BUILD`, `IGNORE_IDE`, `IGNORE_SYSTEM`, `IGNORE_GENERIC` | What scans skip by default; `IGNORE_GENERIC` (`build`, `dist`, …) is opt-in. |
| Annotations | `PathLike`, `PathPredicate`, `RecursionDepth` | Validatable types for your own signatures. |

**Rules** (`simplibs.path.rules`) — lexical, cheap and without disk access: `HasSuffix`, `NameIs`, `StemIs`, `ParentNameIs`,
`AnyParentNameIs`, `IsAbsolutePath`, `IsRelativePath`, `IsHidden`, `IsWithin`, `IsValidFilename`. Asking the disk:
`PathExists`, `IsFile`, `IsDir`, `IsSymlink`, `IsEmptyDir`, `IsEmptyFile`, `IsPathReadable`, `IsPathWritable`.

**Actions** (`simplibs.path.actions`) — thirteen, one per function that takes one main value and returns one result:
`NormalizePath`, `RebasePath`, `ChangeSuffix`, `EnsureDir`, `CollectFiles`, `FilterPaths` and the rest, named after the
function they wrap.

Full reference: [transformers](https://github.com/simplibs/simplibs-path/blob/main/docs/logic/README_PATH_TRANSFORMERS.md),
[checks](https://github.com/simplibs/simplibs-path/blob/main/docs/logic/README_PATH_CHECKS.md),
[ensure](https://github.com/simplibs/simplibs-path/blob/main/docs/logic/README_PATH_ENSURE.md),
[scanners](https://github.com/simplibs/simplibs-path/blob/main/docs/logic/README_PATH_SCANNERS.md),
[rules](https://github.com/simplibs/simplibs-path/blob/main/docs/README_PATH_RULES.md),
[actions](https://github.com/simplibs/simplibs-path/blob/main/docs/README_PATH_ACTIONS.md),
[annotations](https://github.com/simplibs/simplibs-path/blob/main/docs/README_PATH_ANNOTATIONS.md).

[▲ Back to top](#-table-of-contents)

---

## 📄 `simplibs-file`

The **content** of files. Writes are atomic by default, text is encoded in memory before the disk is touched, defaults are
deterministic (UTF-8, `"\n"`, BOM-tolerant reading), and a failure is a structured card instead of a bare `OSError` or
`UnicodeDecodeError`. Copies, backups and cross-device moves are complete, or not there.

`pip install simplibs-file` · [PyPI](https://pypi.org/project/simplibs-file/) · [GitHub](https://github.com/simplibs/simplibs-file) · builds on `path`, `rules`, `validate`, `actions`, `exception`

| Group | Functions | Description |
|-------|-----------|-------------|
| Read | `read_bytes`, `read_text`, `read_lines`, `iter_lines`, `read_json` | Raw bytes, text with `"\n"` endings, a list or lazy stream of lines, parsed JSON with line and column on error; `NaN` is refused unless allowed, duplicate keys can be. |
| Write | `write_bytes`, `append_bytes`, `write_text`, `append_text` | Atomic writes and appends; each returns the target `Path`, and the folder is created when missing. |
| Write | `write_lines`, `write_aggregated`, `write_json` | One item per line, fragments joined by a separator, JSON serialized first and then written. |
| Operations | `copy_file`, `move_file`, `delete_file`, `backup_file` | Atomic copy keeping permissions and times, move or rename across folders and devices, delete, backup that never overwrites an older one. |
| Inspection | `file_size`, `file_hash`, `is_text_file` | Size in bytes, hex digest read in chunks, a text-or-binary predicate. |
| Safe writer | `SafeFileWriter`, `IGNORE_DRAFTS` | A context manager that replaces the target only when the block ends without an exception; an ignore set for leftover drafts. |
| Annotations | `EncodingName`, `EncodingErrors`, `NewlineMode`, `ByteCount`, `TextCollection`, `HashAlgorithm`, `WriterMode` | Validatable types for your own signatures. |

**Rules** (`simplibs.file.rules`): `IsTextFile`, `SizeIs`, `ContentIs`.

**Actions** (`simplibs.file.actions`): read (`ReadText`, `ReadLines`, `ReadJson`, …), write (`WriteText`, `WriteJson`, …),
destinations (`WriteTextTo`, `WriteJsonTo`, … — the path is the input, the content is configured), operations
(`CopyFile`, `MoveFile`, `BackupFile`, …) and inspection (`FileSize`, `FileHash`).

Full reference: [read](https://github.com/simplibs/simplibs-file/blob/main/docs/logic/README_FILE_READ.md),
[write](https://github.com/simplibs/simplibs-file/blob/main/docs/logic/README_FILE_WRITE.md),
[operations](https://github.com/simplibs/simplibs-file/blob/main/docs/logic/README_FILE_OPERATIONS.md),
[inspection](https://github.com/simplibs/simplibs-file/blob/main/docs/logic/README_FILE_INSPECTION.md),
[safe writer](https://github.com/simplibs/simplibs-file/blob/main/docs/logic/README_FILE_SAFE_WRITER.md),
[rules](https://github.com/simplibs/simplibs-file/blob/main/docs/README_FILE_RULES.md),
[actions](https://github.com/simplibs/simplibs-file/blob/main/docs/README_FILE_ACTIONS.md),
[annotations](https://github.com/simplibs/simplibs-file/blob/main/docs/README_FILE_ANNOTATIONS.md).

[▲ Back to top](#-table-of-contents)

---

## 🔄 `simplibs-serialize`

Turns your objects into plain, JSON-compatible data and builds typed objects back from it, around one idea: **the
annotation is the schema**. Nothing is guessed on the way out and nothing is silently cast on the way back — a
dataclass, a `list[date]` or a `dict[Color, Point]` comes back as exactly that, or the library says precisely *where*
and *why* the data does not fit (`$.servers[2].port`). `NaN` and `Infinity` are refused in JSON unless you allow them, and
strict reading refuses a repeated key.

`pip install simplibs-serialize` · [PyPI](https://pypi.org/project/simplibs-serialize/) · [GitHub](https://github.com/simplibs/simplibs-serialize) · builds on `file`, `path`, `rules`, `validate`, `actions`, `exception`, `sentinels`

| Group | Names | Description |
|-------|-------|-------------|
| The way out | `serialize`, `is_serializable` | Any Python object to a structure `json.dumps` accepts; unknown objects are an error or go through your explicit `default`. |
| The way back | `deserialize`, `is_deserializable` | Builds a value of the annotation you give: primitives, containers, unions, `Literal`, `Annotated`, dataclasses, `NamedTuple`, enums. |
| JSON text and files | `to_json`, `from_json`, `dump_json_file`, `load_json_file` | Conversion happens in memory first, so a value that cannot be written leaves the target file untouched. |
| Your own types | `register_type`, `unregister_type` | Add a handler for a class, an annotation or a `NewType`; built in are `datetime`, `date`, `time`, `timedelta`, paths, `UUID`, `Decimal`, `Fraction`, `bytes`, network addresses and every enum. |
| Fields | `serialized_field` | A drop-in for `dataclasses.field` with `alias` and `exclude`. |
| Rules | `IsSerializable`, `IsDeserializable` | `Rule`s of `simplibs-rules`, usable as `Annotated[dict, IsSerializable()]`. |
| Actions | `Serialize`, `Deserialize`, `ToJson`, `FromJson`, `DumpJsonFile`, `LoadJsonFile`, `DumpJsonFileTo` | Pipeline steps over the same functions. |
| Annotations | `ToHandler`, `FromHandler`, `TargetType` | Type aliases for your own handlers. |
| Testing | `assert_round_trip` | Checks that what goes out comes back unchanged, step by step as subtests. |

**Errors:** `SerializeError` with `SerializationError` and `DeserializationError`, each a structured card.

Full reference: [serializer](https://github.com/simplibs/simplibs-serialize/blob/main/docs/logic/README_SERIALIZE_SERIALIZER.md),
[deserializer](https://github.com/simplibs/simplibs-serialize/blob/main/docs/logic/README_SERIALIZE_DESERIALIZER.md),
[JSON I/O](https://github.com/simplibs/simplibs-serialize/blob/main/docs/logic/README_SERIALIZE_JSON_IO.md),
[registry](https://github.com/simplibs/simplibs-serialize/blob/main/docs/logic/README_SERIALIZE_REGISTRY.md),
[fields](https://github.com/simplibs/simplibs-serialize/blob/main/docs/logic/README_SERIALIZE_FIELDS.md),
[testing](https://github.com/simplibs/simplibs-serialize/blob/main/docs/README_SERIALIZE_TESTING.md).

[▲ Back to top](#-table-of-contents)

---

[⬅️ Back to main README](../README.md)
