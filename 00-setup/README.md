# Level 0 — Install and run Python

## 1. Install
Download Python 3 from [python.org](https://www.python.org/downloads/). On Windows, enable the option that adds Python to PATH if the installer offers it. Install VS Code or use another editor.

Open a terminal and check:

```bash
python --version
```

On some systems the command is `python3 --version`.

## 2. First folder

```text
python-practice/
  main.py
```

Put this in `main.py`:

```python
print("Hello, Python!")
```

Run it:

```bash
python main.py
```

## 3. Virtual environment

Inside a project folder:

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

Activate on macOS/Linux:

```bash
source .venv/bin/activate
```

Install packages only inside the project's environment, for example `python -m pip install pytest`. Save dependencies with `python -m pip freeze > requirements.txt` for a simple project.

## 4. Editor and terminal
Learn to create files, open a folder, use the integrated terminal, run scripts, read error messages and search documentation.

## Practice
1. Print your name and a sentence about why you are learning Python.
2. Create `about.py` and run it from the terminal.
3. Make a virtual environment and install pytest.
4. Explain the difference between Python itself, an editor and a terminal.
