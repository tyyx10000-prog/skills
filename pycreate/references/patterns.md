# Common Patterns for pycreate

Copy, adapt, and paste as needed.

## File I/O

### Read lines from a text file

```python
from pathlib import Path

def read_lines(path: str) -> list[str]:
    """Read file, strip whitespace, skip blank lines."""
    return [
        line.strip()
        for line in Path(path).read_text(encoding="utf-8").splitlines()
        if line.strip()
    ]
```

### Write JSON to file (pretty-printed)

```python
import json
from pathlib import Path

def write_json(data: object, path: str) -> None:
    Path(path).write_text(
        json.dumps(data, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )
```

### Atomic file write (via tempfile)

```python
import tempfile
from pathlib import Path

def atomic_write(content: str, dest: str) -> None:
    dest = Path(dest)
    with tempfile.NamedTemporaryFile(
        mode="w", delete=False, dir=dest.parent, suffix=".tmp",
        encoding="utf-8",
    ) as f:
        f.write(content)
        tmp = f.name
    Path(tmp).replace(dest)
```

### Write CSV rows

```python
import csv
from pathlib import Path

def write_csv(rows: list[dict], path: str) -> None:
    if not rows:
        return
    with Path(path).open("w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=rows[0].keys())
        writer.writeheader()
        writer.writerows(rows)
```

## Subprocess

### Run a command and capture output

```python
import subprocess

def run_cmd(cmd: list[str], timeout: int = 30) -> subprocess.CompletedProcess:
    result = subprocess.run(
        cmd, capture_output=True, text=True, timeout=timeout,
    )
    if result.returncode != 0:
        logger.error("Command failed: %s\nstderr: %s", cmd, result.stderr)
    return result
```

## GUI File Dialogs

### Single file picker

```python
import tkinter as tk
from tkinter import filedialog

def pick_file(title: str = "Select file", filetypes: list | None = None) -> str:
    root = tk.Tk()
    root.withdraw()
    root.attributes("-topmost", True)
    path: str = filedialog.askopenfilename(title=title, filetypes=filetypes or [])
    root.destroy()
    return path
```

### Multiple file picker

```python
def pick_files(title: str = "Select files") -> list[str]:
    root = tk.Tk()
    root.withdraw()
    root.attributes("-topmost", True)
    paths: list[str] = list(filedialog.askopenfilenames(title=title))
    root.destroy()
    return paths
```

### Save-as dialog

```python
def pick_save_path(title: str = "Save as") -> str:
    root = tk.Tk()
    root.withdraw()
    root.attributes("-topmost", True)
    path: str = filedialog.asksaveasfilename(title=title)
    root.destroy()
    return path
```

## Output Folder

### Timestamped output folder next to script

```python
from datetime import datetime
from pathlib import Path

SCRIPT_DIR = Path(__file__).resolve().parent
OUTPUT_DIR = SCRIPT_DIR / f"output_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
```

## Data Processing

### Deduplicate a list while preserving order

```python
def dedupe(seq: list) -> list:
    seen: set = set()
    return [x for x in seq if not (x in seen or seen.add(x))]
```

### Chunk an iterable

```python
from itertools import islice

def chunked(iterable, size: int):
    it = iter(iterable)
    while batch := list(islice(it, size)):
        yield batch
```

### Flatten a nested list

```python
def flatten(nested: list) -> list:
    result = []
    for item in nested:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result
```
