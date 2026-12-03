# 12 — Files, JSON, CSV and paths

Use `pathlib` and context managers.

```python
from pathlib import Path
import json

path = Path("student.json")
data = {"name": "Asha", "scores": [80, 91]}
path.write_text(json.dumps(data, indent=2), encoding="utf-8")
loaded = json.loads(path.read_text(encoding="utf-8"))
print(loaded["scores"])
```

Use standard-library `csv` for CSV files. Handle missing files, invalid JSON and encoding errors. Treat user-supplied paths as untrusted; never allow writes outside the intended directory.

**Practice:** count lines; save/load tasks; total a CSV column; handle missing/corrupt files.

**Mini project:** persistent notes app.
