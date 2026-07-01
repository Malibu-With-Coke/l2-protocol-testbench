# Project structure

This repository is organized around reusable core modules first and user interfaces second.

```text
l2-protocol-testbench/
  README.md
  docs/
    mvp-design.md
    data-contracts.md
    excel-importer.md
    project-structure.md
  src/
    l2bench/
      protocol/
      importer/
      analyzer/
      codec/
      message/
      scenario/
      transport/
      llm/
      report/
        templates/
  tests/
    fixtures/
  outputs/
  reports/
  scenarios/
```

## Module responsibilities

### `protocol`

Defines the canonical data model shared by all other modules.

Planned files:

- `models.py`: `ProtocolDefinition`, `MessageDefinition`, `FieldDefinition`, diagnostics, source locations.
- `repository.py`: JSON save/load helpers for protocol definitions.

### `importer`

Reads Excel protocol documents and maps spreadsheet blocks into the canonical protocol model.

Planned files:

- `excel_reader.py`: workbook, sheet, cell, and merged-cell access helpers.
- `block_parser.py`: splits sheets into repeated message blocks starting at `전문명` rows.
- `protocol_mapper.py`: maps parsed blocks into protocol models.
- `import_validator.py`: validates length mismatches, duplicate numbers, duplicate field names, duplicate T/C names, and field ranges.

### `analyzer`

Generates rule-based test plans from `protocol.json`.

Planned files:

- `test_plan.py`: generates structure validation and round-trip test items.

### `codec`

Builds and parses fixed-length byte payloads.

Planned files:

- `fixed_length.py`: offset/length based byte slicing and payload assembly.
- `type_codec.py`: conversion for `char`, `int`, `short`, and raw bytes.

### `message`

Provides message-level operations on top of the protocol model and codec layer.

Planned files:

- `resolver.py`: finds candidate messages for a payload.
- `builder.py`: builds payloads from field values.
- `parser.py`: parses payloads into field values.
- `validator.py`: validates required fields, type constraints, length, code fields, and ranges.

### `scenario`

Loads and runs YAML/JSON scenario files.

Planned files:

- `schema.py`: scenario file schema.
- `loader.py`: YAML/JSON scenario loading.
- `runner.py`: dry-run first, then transport-backed SEND/EXPECT execution later.

### `transport`

Owns transport interfaces. Real TCP execution is intentionally outside the first MVP.

Planned files:

- `tcp_client.py`
- `tcp_server.py`

### `llm`

Generates scenario suggestions and explanations. LLM output is advisory and never performs final PASS/FAIL judgment.

Planned files:

- `prompts.py`: prompt templates and payload construction.
- `scenario_suggester.py`: scenario candidate generation.
- `log_analyzer.py`: future failure-log explanation support.

### `report`

Renders HTML reports from import diagnostics and run results.

Planned files:

- `html_report.py`: report rendering entry points.
- `templates/import_report.html.j2`
- `templates/run_report.html.j2`

## Empty directories

Several directories contain `.gitkeep` files so that the planned structure is available before implementation code is added.
