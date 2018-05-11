```
POST /api/unlinkTable
```

Return the unlinked [table](Table-Object).

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
| book_id    | string    | The id of the current book.                        |
| sheet_name | string    | The name of the current sheet.                     |
| table_id   | string    | The unique table_id to be unlinked from the sheet. |
| row_1      | int       | Starting row number of the linked region.          |
| row_2      | int       | Ending row number of the linked region.            |
| col_1      | int       | Starting column number of the linked region.       |
| col_2      | int       | Ending column number of the linked region.         |

### Request

```
POST https://localhost:8080/api/linkTable
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade",
    "table_id": "jjbqw8sdt",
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
            "table_id": "jjbqw8sdt",
            "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg",
            "range": [1, 12, 1, 13]
        }
    ]
}
```