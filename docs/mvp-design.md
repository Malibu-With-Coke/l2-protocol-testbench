# L2 Protocol Testbench MVP design

## 1. Goal

The MVP converts an Excel-based L2 protocol document into structured artifacts that can be reused for automated testing.

The first milestone focuses on two outcomes:

1. Convert Excel specifications into a normalized `protocol.json` file.
2. Validate the converted result and generate test plans, scenario candidates, and HTML reports.

The tool separates facts that can be confirmed from the spreadsheet from assumptions that require inference.

```text
Confirmable:
- message list
- field names
- byte offsets
- byte lengths
- data types
- declared length versus computed length
- build/parse round-trip feasibility

Requires inference:
- request/response relationships
- normal business flows
- ACK/NACK meaning
- timeout policy
- expected behavior for negative scenarios
```

LLM support is used only for scenario suggestions and explanations. Final PASS/FAIL decisions remain rule-based.

## 2. MVP scope

Included in the first MVP:

- Document-style Excel parsing.
- Repeated message block recognition.
- `protocol.json` generation.
- Import diagnostics and HTML import report generation.
- CLI command structure.
- Module boundaries for future LLM and TCP runner integration.

Excluded from the first MVP:

- Full GUI.
- Real-time TCP test execution.
- Real-time packet capture.
- LLM-based PASS/FAIL judgment.
- Complete support for every vendor-specific spreadsheet exception.

## 3. Pipeline

```text
Excel file
  -> importer.excel_reader
  -> importer.block_parser
  -> importer.protocol_mapper
  -> importer.import_validator
  -> protocol.json
  -> analyzer/test plan
  -> scenario candidates
  -> scenario runner
  -> result.json
  -> HTML report
```

## 4. CLI design

Planned commands:

```powershell
l2bench import interface_list.xlsx --out outputs/protocol.json --report reports/import_report.html
l2bench analyze outputs/protocol.json --out outputs/test_plan.json
l2bench suggest outputs/protocol.json --prompt-out outputs/llm_scenario_prompt.json
l2bench suggest outputs/protocol.json --send --out scenarios/candidates.json
l2bench run scenarios/normal.yaml --protocol outputs/protocol.json --out outputs/run_result.json
l2bench report outputs/run_result.json --out reports/result.html
```

### Command responsibilities

- `import`: reads Excel, writes `protocol.json`, and optionally writes an import report.
- `analyze`: generates rule-based test plan items that can be derived from `protocol.json`.
- `suggest`: creates scenario candidate prompts by default, and calls an external LLM only when `--send` is specified.
- `run`: initially performs dry-run scenario validation and payload build/parse checks.
- `report`: renders run results into HTML.

## 5. Design principles

### Core-first architecture

The CLI should be a thin wrapper over reusable Python modules. This allows a future GUI, FastAPI service, or CI integration to reuse the same core.

### Spreadsheet adapter isolation

Spreadsheet-specific parsing rules belong in `importer`. The canonical protocol model must not depend on any particular Excel layout.

### Conservative validation

Low-quality spreadsheets should not prevent all analysis. Import should continue when possible, while diagnostics distinguish warnings from errors.

### Explicit external API usage

Protocol data may be sensitive. `suggest` must not transmit protocol contents to an external API unless the user explicitly passes `--send` and provides the required API key.

## 6. Initial implementation order

1. Create package skeleton and CLI entry point.
2. Implement `protocol.models`.
3. Implement `protocol.repository`.
4. Implement `importer.excel_reader` merged-cell helpers.
5. Implement `importer.block_parser`.
6. Implement `importer.protocol_mapper`.
7. Implement `importer.import_validator`.
8. Implement `l2bench import`.
9. Generate import HTML reports from diagnostics.
10. Implement analyzer-generated `test_plan.json`.
11. Add minimal fixed-length codec build/parse support.
12. Add dry-run scenario loader and runner.
13. Add LLM prompt payload generation.
14. Add optional `--send` LLM integration.
