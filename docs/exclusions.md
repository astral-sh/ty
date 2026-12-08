# Excluding files

ty automatically discovers all Python files in your project. You can customize where ty searches by using the [`src.include`](./reference/configuration.md#include_1) and [`src.exclude`](./reference/configuration.md#exclude_1) settings.

For example, with the following configuration, ty checks all Python files in the `src` and `tests` directories except those in the `src/generated` directory:

=== "pyproject.toml"

    ```toml
    [tool.ty.src]
    include = ["src", "tests"]
    exclude = ["src/generated"]
    ```

=== "ty.toml"

    ```toml
    [src]
    include = ["src", "tests"]
    exclude = ["src/generated"]
    ```

## Default exclusions

By default, ty excludes a [variety of commonly ignored directories](./reference/configuration.md#exclude_1). If you want to include one of these directories, you can do so by adding a negative `exclude` using a leading `!`:

=== "pyproject.toml"

    ```toml
    [tool.ty.src]
    # Remove `dist` from the excluded directories.
    exclude = ["!**/dist/"]
    ```

=== "ty.toml"

    ```toml
    [src]
    # Remove `dist` from the excluded directories.
    exclude = ["!**/dist/"]
    ```

By default, ty ignores files listed in an `.ignore` or `.gitignore` file. To disable this functionality, set [`respect-ignore-files`](./reference/configuration.md#respect-ignore-files) to `false`.

## Explicit targets

You may explicitly pass the paths that ty should check, e.g.:

```shell
ty check src scripts/benchmark.py
```

By default, paths that are passed as positional arguments to `ty check` are included even if they would otherwise be ignored through `exclude` filters or an ignore-file.
[`--force-exclude`](./reference/cli.md#ty-check--force-exclude) can be used to apply exclusions to these paths as well.

## Include and exclude syntax

Both `include` and `exclude` support glob patterns. In a configuration file, ty resolves relative patterns from the project root. On the command line, it resolves them from the current working directory.

For example, `exclude = ["generated/"]` in `ty.toml` excludes the `generated` directory at the project root. If you run `ty check --exclude generated/` from the `tests` directory, the command-line pattern excludes `tests/generated/`. To exclude directories named `generated` at any depth in the project, use `exclude = ["**/generated/"]` in `ty.toml`.

The following syntax applies to both settings.

- `src/` matches a directory (including its contents) named `src`.
- `src` matches a file or directory (including its contents) named `src`.
- `*` matches any (possibly empty) sequence of characters (except `/`).
- `**` matches zero or more path components when it forms a whole component. For example,
    `src/**/test.py` matches both `src/test.py` and `src/unit/test.py`. Within a longer
    component, `**` is valid only at the end and behaves like `*`, so `b**` matches the same
    names as `b*` and `**a` is invalid. More than two consecutive stars are also invalid.
- `?` matches any single character except `/`
- `[abc]` matches any character inside the brackets. Character sequences can also specify ranges of characters, as ordered by Unicode,
    so e.g. `[0-9]` specifies any character between `0` and `9` inclusive. An unclosed bracket is invalid.

!!! warning

    A prefix `include` pattern like `**/src` can notably slow down file discovery.

All fields accepting patterns use the reduced portable glob syntax from [PEP 639](https://peps.python.org/pep-0639/#add-license-files-key) with the following extensions.

- A backslash can escape a special character. For example, `\*` matches a literal `*`.
- Patterns starting with `/` are absolute. For example, if your project root is `/work/app`,
    `generated/` in `ty.toml` matches `/work/app/generated/`, whereas `/generated/` matches
    a directory at the filesystem root.

## Excluding files from virtual environments

ty excludes directories named `.venv` and `venv` by default. If your virtual environment has a
different name, ty may include diagnostics for its files unless they are ignored.

In Python 3.13+, the `venv` module adds a `.gitignore` file to the virtual environment root by
default. For an environment without this file, you can add one yourself, e.g., for an environment
named `my-env`:

```shell
echo "*" > my-env/.gitignore
```

Or by adding your virtual environment to your `.gitignore` or `.ignore` file.
