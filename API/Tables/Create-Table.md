```
POST /api/createTable
```

Return the created [table](Table-Object).

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
| book_id    | string    | The id of the current book.                     |
| sheet_name | string    | The name of the current sheet.                  |
| table_name | string    | The name of the created table.                  |
| row_1      | int       | The row where the table begins on the sheet.    |
| row_2      | int       | The row where the table ends on the sheet.      |
| col_1      | int       | The column where the table begins on the sheet. |
| col_2      | int       | The column where the table ends on the sheet.   |

### Request

```
POST https://localhost:8080/api/createTable
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade",
    "table_name": "GPA",
    "row_1": "3",
    "row_2": "15",
    "col_1": "4",
    "col_2": "18"
}
```

### Response

```json
{
    "table": [
        {
            "name": "students",
            "table_id": "cjfx4leqo",
            "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg",
            "range": [1, 12, 1, 13]
        }
    ]
}
```