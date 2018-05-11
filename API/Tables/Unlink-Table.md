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

### Request

```
POST https://localhost:8080/api/linkTable
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade",
    "table_id": "jjbqw8sdt"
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