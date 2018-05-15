```
GET /api/getCells/{book_id}/{sheet_name}/{row1}/{col1}/{row2}/{col2}
```

Return a collection of [cells](Cell-Object) and [table_cells](Table-Cell-Object) within the current range of the sheet and some metadata. 

## Parameters

### Path Parameters

book_id, sheet_name, row1, col1, row2, col2

## Example

### Request

```
GET https://localhost:8080/api/getCells/cjfx4leqo/GPA/0/0/10/10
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
        }
    ],
    "tables":[
        {
            "cells": [
                {
                    "row": "1",
                    "col": "1",
                    "value": "3.7"
                }, 
                {
                    "row": "1",
                    "col": "2",
                    "value": "A"
                }
            ],
            "attributes": [
                {
                    "name": "GPA",
                    "type": "float"
                },
                {
                    "name": "Grade",
                    "type": "text"
                }
            ]
            "range": {
                "row1": "1",
                "row2": "2",
                "col1": "1",
                "col2": "2"
            }
            "linkTableId": "1jds9u13ie"
            "link": "1wde8u132ijwe0ufi132ne90"
        }
    ]
}
```
