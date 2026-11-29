# Shared use cases

Copyright (c) 2026 S M Nazmuz Sakib <sakibpedia@gmail.com> — MIT License.

The five applications share one workflow. Replace `<app>` with any application
name from the project README.

## 1. Health check
```powershell
.\<app>.exe --version
.\<app>.exe list
.\<app>.exe self-test
```

## 2. One-off analysis
```powershell
.\<app>.exe run <module> input.json
```

## 3. Machine-readable result
```powershell
.\<app>.exe run <module> input.json --json > result.json
```

## 4. Briefing report
```powershell
.\<app>.exe run <module> input.json --report briefing.html
```

## 5. Validate before publishing
```powershell
.\<app>.exe validate <module> input.json
```

## 6. Spreadsheet export
```powershell
.\<app>.exe run <module> export.csv --json
```

## 7. Weekly batch job
```powershell
.\<app>.exe batch incoming --outdir reports
```
Schedule with Windows Task Scheduler; each input yields a result JSON and an
HTML report.

## 8. Desktop workflow
Double-click the executable, load a file, press **Run analysis**, then
**Save HTML**. Use **Run all** to try every compatible engine on one dataset.

## 9. Research cross-check
Run several engines on the same data and compare their insights. Agreement
across different methods is stronger evidence than a single statistic.

## 10. Teaching and audit
Open `src/<pkg>/engines.py`, change an input value in an example, rerun and
compare the report. Every figure is traceable to a short formula.
