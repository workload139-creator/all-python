# 12 — Files, JSON, CSV and paths

Use `with` so files close even if an error occurs.

```python
from pathlib import Path

path = Path("notes.txt")
path.write_text("Learning Python\n", encoding="utf-8")
text = path.read_text(encoding="utf-8")
print(text)
```

JSON stores structured data:

```python
import json
from pathlib import Path

data = {"name": "Asha", "scores": [80, 91]}
Path("student.json").write_text(
    json.dumps(data, indent=2),
    encoding="utf-8",
)
loaded = json.loads(Path("student.json").read_text(encoding="utf-8"))
print(loaded["scores"])
```

For CSV use the standard-library `csv` module. Treat file names and paths from users as untrusted; avoid writing outside the intended directory.

## Practice
1. Count lines in a text file.
2. Save and load a list of tasks as JSON.
3. Read a CSV and calculate a column total.
4. Handle missing files and invalid JSON.

**Mini project:** persistent notes app with add/list/search commands.
