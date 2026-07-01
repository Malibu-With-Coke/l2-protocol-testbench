# Data contracts

This document defines the primary files exchanged between core modules.

## 1. `protocol.json`

`protocol.json` is the canonical protocol model extracted from Excel.

```json
{
  "protocolName": "interface_list",
  "version": "0.1.0",
  "encoding": "ascii",
  "source": {
    "fileName": "interface_list.xlsx",
    "sheetNames": ["Sheet1"],
    "importedAt": "2026-06-30T00:00:00+09:00"
  },
  "messages": [
    {
      "messageId": "Sheet1:2",
      "messageName": "PLC Information1",
      "normalizedName": "PLC_INFORMATION1",
      "rawMessageName": "PLC Information1 (PLC -> PC)",
      "direction": "PLC_TO_PC",
      "directionSource": "MESSAGE_NAME_SUFFIX",
      "tcName": "1234",
      "station": "PLC1",
      "formatType": "FIXED_LENGTH",
      "declaredLength": 64,
      "computedLength": 50,
      "sourceLocation": {
        "sheet": "Sheet1",
        "row": 2
      },
      "fields": [
        {
          "seq": 1,
          "rawNo": "1",
          "fieldName": "data_size",
          "rawFieldName": "data_size",
          "dataType": "char",
          "rawDataType": "char",
          "byteLength": 4,
          "offset": 0,
          "rawOffset": "0",
          "description": "데이터 사이즈",
          "remark": "",
          "sourceLocation": {
            "sheet": "Sheet1",
            "row": 5
          }
        }
      ]
    }
  ],
  "diagnostics": [
    {
      "severity": "warning",
      "code": "DECLARED_LENGTH_MISMATCH",
      "message": "Declared length 64 differs from computed field range 50.",
      "location": {
        "sheet": "Sheet1",
        "row": 2
      },
      "details": {
        "declaredLength": 64,
        "computedLength": 50
      }
    }
  ]
}
```

### Required model policies

- Internal `offset` values are always zero-based byte offsets.
- Original spreadsheet values are preserved in `rawNo`, `rawFieldName`, `rawDataType`, `rawOffset`, and `rawMessageName` where available.
- `seq` is assigned by importer row order and must remain unique inside a message even when spreadsheet `No` values are duplicated.
- `fields` is a list, not a dictionary, because field names may be duplicated in real spreadsheets.
- `sourceLocation` should identify the original sheet and row whenever possible.

## 2. Diagnostics

Diagnostics are shared by importer, validator, analyzer, and report modules.

```json
{
  "severity": "warning",
  "code": "DUPLICATE_FIELD_NO",
  "message": "Field number 6 is duplicated in message PLC Information2.",
  "location": {
    "sheet": "Sheet1",
    "row": 25
  },
  "details": {
    "rawNo": "6",
    "messageId": "Sheet1:16"
  }
}
```

### Severity values

- `error`: the affected model element cannot be safely created or used.
- `warning`: the model can be created, but the spreadsheet may contain ambiguity or inconsistency.
- `info`: useful contextual information for reports.

### Initial diagnostic codes

- `DECLARED_LENGTH_MISMATCH`
- `COMPUTED_LENGTH_EXCEEDS_DECLARED_LENGTH`
- `DUPLICATE_TC_NAME`
- `DUPLICATE_FIELD_NO`
- `DUPLICATE_FIELD_NAME`
- `FIELD_RANGE_OVERLAP`
- `FIELD_GAP`
- `DIRECTION_UNKNOWN`
- `INVALID_BYTE_LENGTH`
- `INVALID_OFFSET`
- `MISSING_FIELD_NAME`

## 3. `test_plan.json`

`test_plan.json` contains rule-based tests that can be generated from `protocol.json` without inferring business flows.

```json
{
  "protocolName": "interface_list",
  "tests": [
    {
      "testId": "message.PLC_INFORMATION1.round_trip",
      "type": "ROUND_TRIP",
      "messageId": "Sheet1:2",
      "messageName": "PLC Information1",
      "description": "Default field values can be built and parsed back."
    },
    {
      "testId": "message.PLC_INFORMATION1.length",
      "type": "STRUCTURE_VALIDATION",
      "messageId": "Sheet1:2",
      "messageName": "PLC Information1",
      "description": "Declared length and computed field range are checked."
    }
  ]
}
```

## 4. `scenario_candidates.json`

Scenario candidates may be created by rule generators or LLMs. They are drafts until reviewed by a user.

```json
{
  "scenarioCandidates": [
    {
      "scenarioName": "PLC_INFORMATION_FLOW_CANDIDATE",
      "status": "draft",
      "confidence": 0.65,
      "assumptions": [
        "Direction was inferred from the message name suffix.",
        "Response relation is not present in the Excel file."
      ],
      "missingInformation": [
        "Confirm whether PLC Information1 expects PLC Information2 as a response."
      ],
      "steps": [
        {
          "action": "send",
          "messageRef": "Sheet1:2",
          "messageName": "PLC Information1",
          "fields": {}
        },
        {
          "action": "expect",
          "messageRef": "Sheet1:16",
          "messageName": "PLC Information2",
          "timeoutMs": 3000,
          "fields": {}
        }
      ]
    }
  ],
  "questionsForUser": [
    "Which message is the expected response to PLC Information1?"
  ]
}
```

## 5. `run_result.json`

`run_result.json` captures scenario execution results. The first MVP may produce this from dry-run validation before real TCP support exists.

```json
{
  "scenarioName": "PLC_INFORMATION_FLOW",
  "result": "FAIL",
  "startedAt": "2026-06-30T00:00:00+09:00",
  "steps": [
    {
      "stepNo": 1,
      "action": "SEND",
      "messageRef": "Sheet1:2",
      "messageName": "PLC Information1",
      "result": "PASS",
      "rawPayload": "..."
    },
    {
      "stepNo": 2,
      "action": "EXPECT",
      "messageRef": "Sheet1:16",
      "messageName": "PLC Information2",
      "result": "FAIL",
      "errorCode": "TIMEOUT",
      "errorMessage": "Expected message was not received within 3000 ms."
    }
  ]
}
```
