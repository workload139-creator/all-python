# 11 — Modules, packages and pip

A module is a Python file. Import only what you need.

```python
import math
from pathlib import Path

print(math.sqrt(81))
print(Path("notes.txt").suffix)
```

When running a file directly, `__name__ == "__main__"` is true:

```python
def main():
    print("Program starts here")

if __name__ == "__main__":
    main()
```

A package groups modules; modern Python packages commonly use an `__init__.py` file. Install third-party libraries with pip inside a virtual environment:

```bash
python -m pip install requests
python -m pip show requests
```

Do not name your own files `json.py`, `random.py` or `requests.py`; they can shadow standard or installed modules.

## Practice
1. Create a module with math helper functions and import it.
2. Create a package with two modules.
3. Install pytest in a virtual environment.
4. Explain why virtual environments prevent dependency conflicts.

**Mini project:** reusable command-line utility package with a `main()` entry point.
