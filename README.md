# L2 Protocol Testbench

L2 Protocol Testbench is an MVP-oriented toolkit for converting Excel-based L2 communication protocol documents into normalized protocol definitions and test automation artifacts.

The first milestone focuses on reusable Python core modules and a Typer-based CLI, not a GUI.

```text
Excel
  -> protocol.json
  -> import report
  -> test plan / scenario candidates
  -> scenario runner
  -> HTML report
```

## MVP stack

- Python core
- Typer CLI
- openpyxl Excel importer
- Pydantic protocol model
- YAML/JSON scenario files
- HTML report output

## Planned CLI

```powershell
l2bench import interface_list.xlsx --out outputs/protocol.json --report reports/import_report.html
l2bench analyze outputs/protocol.json --out outputs/test_plan.json
l2bench suggest outputs/protocol.json --prompt-out outputs/llm_scenario_prompt.json
l2bench suggest outputs/protocol.json --send --out scenarios/candidates.json
l2bench run scenarios/normal.yaml --protocol outputs/protocol.json --out outputs/run_result.json
l2bench report outputs/run_result.json --out reports/result.html
```

Before local package installation is available, commands can be run with `src` on `PYTHONPATH`.

```powershell
$env:PYTHONPATH='src'
.\.venv\Scripts\python.exe -m l2bench import interface_list.xlsx --out outputs\protocol.json --report reports\import_report.html
.\.venv\Scripts\python.exe -m l2bench analyze outputs\protocol.json --out outputs\test_plan.json
.\.venv\Scripts\python.exe -m l2bench suggest outputs\protocol.json --prompt-out outputs\llm_scenario_prompt.json
```

`suggest` does not call an external API by default. It only writes the request payload unless `OPENAI_API_KEY` is configured and `--send` is explicitly provided.

## Documents

- [MVP design](docs/mvp-design.md)
- [Data contracts](docs/data-contracts.md)
- [Excel importer guide](docs/excel-importer.md)
- [Project structure](docs/project-structure.md)
