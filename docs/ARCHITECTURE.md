# Architecture

Copyright (c) 2026 S M Nazmuz Sakib <sakibpedia@gmail.com> — MIT License.

Each application is a standalone Python package with the same four-layer design:

```
main.py                 entry point: GUI by double-click, CLI with arguments
src/<pkg>/engines.py    analytical engines + insight generators (pure functions)
src/<pkg>/analysis.py   orchestration, validation, CSV/JSON loading, batch, HTML/SVG reports
src/<pkg>/cli.py        argparse commands: list, run, batch, report, validate, explain, self-test, gui
src/<pkg>/gui.py        Tkinter desktop application
```

## Data flow

1. User supplies a JSON or CSV file (or pastes JSON into the GUI).
2. `validate()` checks required keys; `analyze()` delegates to one engine.
3. The engine returns a numeric `result`; `insight()` turns it into prose.
4. The CLI prints JSON/text; the GUI shows structured output; `render_html()`
   produces a self-contained report with inline CSS and an SVG chart.
5. `batch()` repeats the flow over a directory and writes per-file artifacts.

## Why engines are separated

Engines have no dependency on the CLI, GUI or reporting layer. This keeps the
mathematics testable in isolation and lets a reviewer verify a formula without
understanding the interface code. It also allows an engine to be copied into
another application or a notebook with no refactoring.

## Error contract

All user-facing commands catch errors and print `error: <message>` to stderr
with exit code 2. Malformed numbers, missing keys and unknown modules never
produce a traceback in a released executable.

## Packaging

PyInstaller builds a one-file Windows executable from `main.py`. The same
source can be installed with `pip install -e .` and invoked through the
generated console script.

## Testing

Each application ships 11 tests covering: every engine against its example,
module listing, HTML rendering, batch processing, validation failures,
self-test, CSV loading, CLI exit codes, error messages, and GUI construction.
An external playtest exercises all five executables end-to-end.
