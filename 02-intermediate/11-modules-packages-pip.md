# 11 — Modules, packages and pip

A module is a Python file. Import standard-library or third-party functionality.

```python
import math
from pathlib import Path
print(math.sqrt(81))
print(Path("notes.txt").suffix)
```

Use an entry point:

```python
def main():
    print("Start")

if __name__ == "__main__":
    main()
```

Install libraries in a virtual environment with `python -m pip install requests`. Avoid naming files after libraries (e.g. json.py) because they shadow imports.

**Practice:** create/import helper module; create package; install pytest; explain virtual environments.

**Mini project:** reusable CLI package with main entry point.
