# Contributing

Copyright (c) 2026 S M Nazmuz Sakib <sakibpedia@gmail.com> — MIT License.

## Adding an analytical engine

1. Choose the application whose domain fits the new calculation.
2. Add a pure function `engine_<name>(data)` and `insight_<name>(result)` to
   `src/<pkg>/engines.py`.
3. Register it in `ENGINES` with a title, description, analyzer, insight and a
   sample input dictionary.
4. Add an example JSON file under `examples/`.
5. The shared test suite automatically exercises every registered engine, so
   no new test file is needed for a straightforward addition.
6. Run `pytest -q`, rebuild the executable, and tag a new release.

## Style

- Keep engines dependency-free apart from the standard library.
- Never print from an engine; return data.
- Do not add network calls, API keys or telemetry.
- Preserve the copyright header and MIT licence in every file.

## Reporting bugs

Open an issue in the relevant application repository with the exact command,
the input file and the output received. Include the application version from
`--version`.
