```
POST /api/copySheet
```

Return the ordered list of [sheets](Sheet-Object) including the new copied sheet.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                   |
| ---------- | --------- | ----------------------------- |
| book_id    | string    | The id of the current book.   |
| sheet_name | string    | The name of the copied sheet. |

### Request

```
POST https://localhost:8080/api/copySheet
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade"
}
```

### Response

```json
{
    "sheets": [
        {
            "name": "Student",
            "range": {"row1": 0, "col1": 0, "row2": 100, "col2": 10}
        },
        {
            "name": "Course",
            "range": {"row1": 0, "col1": 0, "row2": 500, "col2": 50}
        },
        {
            "name": "Grade",
            "range": {"row1": 0, "col1": 0, "row2": 500, "col2": 10}
        },
        {
            "name": "Grade(1)",
            "range": {"row1": 0, "col1": 0, "row2": 500, "col2": 10}
        }
    ]
}
```