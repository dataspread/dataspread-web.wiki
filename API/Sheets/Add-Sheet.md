```
POST /api/addSheet
```

Return the ordered list of [sheets](Sheet-Object) including the added sheet.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                  |
| ---------- | --------- | ---------------------------- |
| book_id    | string    | The id of the current book.  |
| sheet_name | string    | The name of the added sheet. |

### Request

```
POST https://localhost:8080/api/addSheet
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "sheet_name": "Grade"
}
```

### Response

```json
{
    "Sheets": [
        {
            "name": "Student",
            "Range": {"row1": 0, "col1": 0, "row2": 100, "col2": 10}
        },
        {
            "name": "Course",
            "Range": {"row1": 0, "col1": 0, "row2": 500, "col2": 50}
        },
        {
            "name": "Grade",
            "Range": {"row1": 0, "col1": 0, "row2": 0, "col2": 0}
        },
    ]
}
```