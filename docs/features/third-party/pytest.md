# pytest

pytest uses parameter names to determine which fixtures supply values to tests and other fixtures.
ty infers the types of unannotated fixture parameters and lets you navigate between fixtures and
the tests that use them.

## Inferring fixture parameter types

Suppose `tests/conftest.py` defines a fixture named `database_path` that returns the path to a
database file. It uses pytest's built-in
[`tmp_path_factory` fixture](https://docs.pytest.org/en/stable/how-to/tmp_path.html#the-tmp-path-factory-fixture)
to create a temporary directory for the file.

```python title="tests/conftest.py"
from pathlib import Path
from typing import reveal_type

import pytest


@pytest.fixture
def database_path(tmp_path_factory) -> Path:
    reveal_type(tmp_path_factory)  # revealed: TempPathFactory
    return tmp_path_factory.mktemp("db") / "test.db"
```

A test in `tests/test_database.py` requests the fixture by declaring a parameter with the same
name.

```python title="tests/test_database.py"
from typing import reveal_type


def test_create_database_file(database_path):
    reveal_type(database_path)  # revealed: Path
    database_path.touch()
    assert database_path.is_file()
```

ty infers `TempPathFactory` for `tmp_path_factory` from pytest's built-in fixture. In the test,
ty infers `Path` for `database_path` from the fixture's `-> Path` annotation.

For generator fixtures, ty infers the type of the yielded value. ty also supports async fixtures,
assuming that a plugin handles their execution.

!!! tip

    By default, ty relies on the fixture's return type annotation. If you omit the annotation,
    ty will generally infer `Unknown` for parameters requesting that fixture. You can enable
    [return type inference](../../reference/configuration.md#return-type-inference) to let ty
    infer the return type from the fixture's body.

## Navigating between fixtures and tests

In the example above, you can navigate between the test and the fixture in your editor.

- **Go to Definition** (`textDocument/definition`) on the test's `database_path` parameter jumps
    to the fixture function in `conftest.py`.

    ```text
     --> tests/test_database.py:4:31
      |
    4 | def test_create_database_file(database_path):
      |                               ^^^^^^^^^^^^^ Selected parameter

     --> tests/conftest.py:8:5
      |
    8 | def database_path(tmp_path_factory) -> Path:
      |     ------------- Fixture definition
    ```

- **Find All References** (`textDocument/references`) on the fixture's function name finds the
    requesting test parameter and its uses.

    ```text
     --> tests/test_database.py:4:31
      |
    4 | def test_create_database_file(database_path):
      |                               -------------
    5 |     reveal_type(database_path)  # revealed: Path
      |                 -------------
    6 |     database_path.touch()
      |     -------------
    7 |     assert database_path.is_file()
      |            -------------
    ```

    If the fixture declares an explicit name (i.e., `@pytest.fixture(name="database_path")`),
    invoking **Find All References** on the quoted name produces the same result.

## Where ty looks for fixtures

For both type inference and navigation, ty searches for the fixture that supplies a test
parameter's value in the following order.

1. The test class and its base classes, if the test is a method.
1. The test module.
1. `conftest.py` files, starting in the test's directory and working up through its parent
    directories in the project.
1. pytest's built-in legacy `tmpdir` and `tmpdir_factory` fixtures.
1. Plugins registered through `pytest_plugins` declarations in the test module or its `conftest.py` files.
1. The remaining core plugins in your pytest installation.

## Known limitations

- ty does not infer parameter types from the values supplied to `@pytest.mark.parametrize`.
- When one fixture requests another, ty searches from the requesting fixture's definition. As a result, it can
    miss an override of the fixture that is visible only from the test from which the fixture is requested.
- ty does not discover fixtures from plugins loaded only through `pytest11` entry points, the `-p` flag,
    or the `PYTEST_PLUGINS` environment variable.
