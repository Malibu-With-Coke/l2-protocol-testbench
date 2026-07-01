# Excel importer guide

The initial importer targets document-style spreadsheets where each message is represented as a repeated block in a sheet.

## 1. Supported spreadsheet pattern

A typical block has this shape:

```text
전문명      PLC Information1 (PLC -> PC)
T/C명       1234    Station    PLC1    전문길이    64    Byte    비고
No          항목명   Type       Byte길이 시작위치    Description
1           data_size char      4        0           데이터 사이즈
2           tc_code   char      4        4           Tc 코드
...
```

Multiple message blocks may appear in the same sheet:

```text
Row 2   : 전문명 / PLC Information1 (PLC -> PC)
Row 3   : T/C명 / 1234 / Station / PLC1 / 전문길이 / 64 / Byte / 비고
Row 4   : No / 항목명 / Type / Byte길이 / 시작위치 / Description
Row 5+  : field rows

Row 16  : 전문명 / PLC Information2 (PLC -> PC)
Row 17  : T/C명 / 1234 / Station / PLC1 / 전문길이 / 64 / Byte / 비고
Row 18  : No / 항목명 / Type / Byte길이 / 시작위치 / Description
Row 19+ : field rows
```

## 2. Block detection

The importer scans every sheet and starts a message block when the first meaningful cell in a row is a message-name label.

Initial labels:

- `전문명`
- `전문 명`
- `MessageName`
- `Message Name`

A block ends immediately before the next message-name row or at the end of the sheet.

## 3. Merged cells

Spreadsheet authors often merge cells for message names and section headers. `excel_reader.py` should expose helpers that return the merged range's top-left value for any cell inside that range.

Message name extraction should find the first non-empty value to the right of the `전문명` label.

## 4. Message name and direction parsing

The importer preserves the original message name and also derives normalized fields.

Example input:

```text
PLC Information1 (PLC -> PC)
```

Expected output:

```json
{
  "rawMessageName": "PLC Information1 (PLC -> PC)",
  "messageName": "PLC Information1",
  "normalizedName": "PLC_INFORMATION1",
  "direction": "PLC_TO_PC",
  "directionSource": "MESSAGE_NAME_SUFFIX"
}
```

Initial direction aliases:

| Spreadsheet suffix | Direction |
| --- | --- |
| `PLC -> PC` | `PLC_TO_PC` |
| `PC -> PLC` | `PC_TO_PLC` |
| `PLC → PC` | `PLC_TO_PC` |
| `PC → PLC` | `PC_TO_PLC` |

If direction cannot be parsed, set `direction` to `UNKNOWN` and emit `DIRECTION_UNKNOWN`.

## 5. Metadata parsing

Metadata rows should be parsed by key-value scanning instead of fixed column positions.

Initial metadata aliases:

| Model field | Spreadsheet labels |
| --- | --- |
| `tcName` | `T/C명`, `TC명`, `T/C`, `TC` |
| `station` | `Station`, `STATION`, `장비`, `설비` |
| `declaredLength` | `전문길이`, `전문 길이`, `Length`, `Message Length` |

For a row like this:

```text
T/C명  1234  Station  PLC1  전문길이  64  Byte  비고
```

The importer should produce:

```json
{
  "tcName": "1234",
  "station": "PLC1",
  "declaredLength": 64
}
```

## 6. Field header detection

The field table header is detected by matching known column aliases.

Initial header aliases:

| Model field | Spreadsheet labels |
| --- | --- |
| `rawNo` | `No`, `NO`, `번호`, `순번` |
| `fieldName` | `항목명`, `필드명`, `Field`, `Field Name`, `Name` |
| `dataType` | `Type`, `Data Type`, `자료형`, `타입` |
| `byteLength` | `Byte길이`, `Byte 길이`, `Length`, `길이`, `Bytes` |
| `offset` | `시작위치`, `시작 위치`, `Offset`, `Start`, `Start Position` |
| `description` | `Description`, `Desc`, `설명` |
| `remark` | `비고`, `Remark`, `Note` |

A row may be considered the field header when enough required columns are matched. The MVP should require at least `fieldName`, `dataType`, `byteLength`, and `offset`.

## 7. Field row parsing

A row is treated as a field when it has at least:

- a non-empty field name;
- a numeric-like byte length;
- a numeric-like offset.

The importer should preserve raw values and produce normalized values.

```json
{
  "seq": 7,
  "rawNo": "6",
  "fieldName": "info3",
  "rawFieldName": "info3",
  "dataType": "char",
  "rawDataType": "char",
  "byteLength": 30,
  "offset": 22,
  "rawOffset": "22",
  "description": "정보3",
  "sourceLocation": {
    "sheet": "Sheet1",
    "row": 25
  }
}
```

## 8. Offset policy

Internal offsets are always zero-based byte offsets.

If a future spreadsheet uses one-based positions, the importer should convert them to zero-based offsets and keep the original value in `rawOffset`.

## 9. Length calculation

`computedLength` is calculated from field ranges:

```text
max(field.offset + field.byteLength)
```

The spreadsheet may also include a manually calculated length row below the field table. That value may be preserved as `rawComputedLength` later, but importer-owned calculation remains authoritative.

## 10. Validation behavior

The importer should continue when possible and emit diagnostics instead of failing the entire import for spreadsheet quality issues.

### Warning examples

- Declared length differs from computed field range.
- Computed field range exceeds declared length.
- Duplicate `No` values inside a message.
- Duplicate field names inside a message.
- Duplicate `T/C명` values across messages.
- Direction cannot be determined.
- Field gaps exist between adjacent ranges.

### Error examples

- Field name is missing.
- Byte length cannot be parsed.
- Offset cannot be parsed.
- Field ranges overlap.
- Required message metadata cannot be parsed enough to create a model.

## 11. Expected diagnostics for the reference spreadsheet shape

For the photographed spreadsheet shape, the importer should be able to produce the model while warning about likely issues:

- `PLC Information1` declares length `64`, but its computed field range is `50`.
- `PLC Information2` declares length `64`, but its computed field range is `100`.
- Both messages use `T/C명` value `1234`.
- `attribute` appears more than once in each message.
- `PLC Information2` repeats `No` value `6` across several rows.
