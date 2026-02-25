## Cursor Cloud specific instructions

This repository is a collection of 17 standalone Python data structure implementations, each in its own directory with unit tests. There is no web application, API, or external service to run.

### Running tests

Tests use Python's `unittest` and **must be run from inside each module's directory**:

```bash
cd ll && python3 -m unittest tests
cd BST && python3 -m unittest bst_tests
```

To discover and run all tests in a module directory:

```bash
cd <module_dir> && python3 -m unittest discover -p "*test*.py"
```

To run all tests across all modules at once:

```bash
for dir in ll ll2 dyn_array stack queue deque ol ht nd ps nc tree BST aBST heap graph; do
  echo "=== $dir ==="; (cd "$dir" && python3 -m unittest discover -p "*test*.py" 2>&1); echo "---"
done
```

### Known pre-existing issues

- `ps/ps.py` — forward reference `PowerSet` in type annotation causes `NameError` at import time; tests cannot run.
- `nc/nc.py` — uses `void` (undefined) as a return type annotation; tests cannot run.
- `nd/tests.py` — `test_is_key` fails due to a bug in the implementation (typo: `AssertionError`).

### Dependencies

The only external Python package is `bitarray` (used by `bf/bf.py`, the Bloom Filter module). All other modules use only the Python standard library.

### Linting

No linter is configured in this repository. You can optionally run `pyright` or `mypy` for type checking, or `flake8`/`ruff` for style checks, but none are part of the project's toolchain.
