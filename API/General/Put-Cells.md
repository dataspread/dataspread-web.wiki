```
PUT /api/putCells
```

Return a collection of [cells](Cell-Object) within the current range of the sheet. 

## Parameters

### JSON Body Parameters

| Field      | Data Type                          | Description                                    |
| ---------- | ---------------------------------- | ---------------------------------------------- |
| book_id    | string                             | The id of the current book.                    |
| sheet_name | string                             | The name of the deleted sheet.                 |
| range      | string                             | The current fetching range of the sheet.       |
| cells      | collection of [cells](Cell-Object) | The collection of cells to put into the sheet. |

## Example

### Request

```
PUT https://localhost:8080/api/putCells
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade",
    "range" : {"row1": 0, "col1": 0, "row2": 100, "col2": 10},
    "cells": [
        {
            "row": "2",
            "col": "1",
            "value": "3.3",
            "formula": "",
            "type": "float",
            "format": ""
        },
        {
            "row": "2",
            "col": "2",
            "value": "A-",
            "formula": "",
            "type": "string",
            "format": ""
        }
    ]
}
```

### Response

```json
{
    "cells": [
        {
            "row": "1",
            "col": "1",
            "value": "3.7",
            "formula": "",
            "type": "float",
            "format": ""
        },
        {
            "row": "1",
            "col": "2",
            "value": "A",
            "formula": "",
            "type": "string",
            "format": ""
        },
        {
            "row": "2",
            "col": "1",
            "value": "3.3",
            "formula": "",
            "type": "float",
            "format": ""
        },
        {
            "row": "2",
            "col": "2",
            "value": "A-",
            "formula": "",
            "type": "string",
            "format": ""
        }
    ]
}
```