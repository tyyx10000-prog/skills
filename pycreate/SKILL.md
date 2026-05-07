---
name: pycreate
description: >
  Write production-quality Python scripts for data processing (Excel/CSV/JSON),
  system diagnostics, file/batch operations, API calls, document generation,
  and general automation. Use when the user asks to "write a Python script",
  "编写一个脚本", "帮我写个 Python 脚本", or describes a task followed by
  "用 Python 实现". This skill enforces consistent output conventions: clear
  input/process/output structure, file selection via GUI dialog, structured
  logging, mature library selection, modular readable code, and default output
  into a new subfolder next to the script. Do NOT use for building web
  applications, REST APIs, or multi-module packages.
---

# PyCreate — Python Script Generator

## Workflow

When asked to write a Python script:

1. **Clarify the task** — If the user's description is vague, ask one round of
   targeted questions before coding. Otherwise proceed directly.
2. **Plan the I/O** — Define what the script takes as input, how it processes
   data, and what it outputs (file, stdout, report, etc.).
3. **Select libraries** — Choose from standard library first; pull third-party
   packages only when they substantially reduce code. See [Library Selection](#library-selection).
4. **Write the script** — Follow [Output Conventions](#output-conventions).
5. **Explain usage** — After the code, give a one-line install command (if
   dependencies exist) and a one-line run command.

## Output Conventions

Every script must follow these rules unless the user explicitly overrides one.

### 1. Input / Process / Output structure

Organise the script into three clearly separated sections:

- **Input** — Where data comes from (file dialog, CLI args, API). Validate
  inputs early and fail fast.
- **Process** — The core logic. Keep it modular: one function per logical step.
- **Output** — Where results land. By default, create a new timestamped folder
  next to the script (see #8). Log what was written and where.

### 2. File selection via GUI dialog

For scripts that need the user to pick a file, use `tkinter.filedialog` (stdlib):

```python
import tkinter as tk
from tkinter import filedialog

def pick_file(title="Select file", filetypes=None):
    root = tk.Tk()
    root.withdraw()
    root.attributes("-topmost", True)
    path = filedialog.askopenfilename(title=title, filetypes=filetypes or [])
    root.destroy()
    return path
```

For multiple files use `askopenfilenames`. For save-as use `asksaveasfilename`.

### 3. Structured logging

Every script must include logging. Use stdlib `logging` with this minimal setup:

```python
import logging
import sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    handlers=[logging.StreamHandler(sys.stderr)],
)
logger = logging.getLogger(__name__)
```

- `logger.info()` for normal progress
- `logger.warning()` for recoverable issues
- `logger.error()` / `logger.exception()` for failures
- Always log script start and successful completion.

### 4. Error handling — fail loud

- Wrap `main()` in `try: ... except Exception:` that logs the traceback and
  calls `sys.exit(1)`.
- Handle expected errors (file not found, API timeout) at the point of failure
  with a clear message and graceful exit.
- Never pass silently on exceptions unless the user explicitly wants best-effort.

### 5. Standard library first

Default to Python's standard library. Pull a third-party package only when it
saves substantial code or is the de-facto standard for a format.

### 6. Clean code style

- Shebang: `#!/usr/bin/env python3`
- Entry point: `def main():` called under `if __name__ == "__main__":`
- Type hints on all function signatures
- Docstrings on `main()` and any function longer than 5 lines
- PEP 8 conventions (4-space indent, descriptive variable names)
- Single-file unless user asks for multiple modules

### 7. Runnable on day one

After the code, always provide:
- **Install dependencies** (if any): a single `pip install` command
- **Run the script**: a single `python3 script_name.py` command

### 8. Default output location

Unless the user specifies otherwise, create a timestamped output folder in the
**same directory as the script**:

```python
from datetime import datetime
from pathlib import Path

SCRIPT_DIR = Path(__file__).resolve().parent
OUTPUT_DIR = SCRIPT_DIR / f"output_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
```

Log the full path of the output folder so the user knows exactly where results
landed. If the user wants a different location (desktop, custom path), they
can specify it in the prompt and that overrides this default.

## Library Selection

| Scenario | First choice | Alternative |
|----------|-------------|-------------|
| CSV / TSV | `csv` (stdlib) | `pandas` for heavy analysis |
| Excel (.xlsx) | `openpyxl` | `pandas` for tabular data |
| JSON | `json` (stdlib) | — |
| HTTP / API | `requests` | `httpx` for async |
| Subprocess / shell | `subprocess` (stdlib) | `sh` for complex pipelines |
| CLI arguments | `argparse` (stdlib) | `click` for subcommands |
| File glob / walk | `pathlib` (stdlib) | `glob` for pattern matching |
| PDF read | `pypdf` or `pdfplumber` | — |
| PDF write | `reportlab` | `fpdf2` |
| Document (.docx) | `python-docx` | — |
| Logging | `logging` (stdlib) | — |
| GUI dialog (file picker) | `tkinter` (stdlib) | — |
| Temp files / dirs | `tempfile` (stdlib) | — |
| Date / time | `datetime` (stdlib) | `python-dateutil` |
| Regex | `re` (stdlib) | — |
| Parallel / pool | `concurrent.futures` (stdlib) | `multiprocessing` |

## Common Patterns

See `references/patterns.md` for copy-paste-ready code templates covering
file I/O, subprocess invocation, GUI dialogs, and common data transforms.
