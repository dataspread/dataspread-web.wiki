```
PUT /api/deleteSheet
```

Return the ordered list of [sheets](Sheet-Object) without the deleted sheet.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                    |
| ---------- | --------- | ------------------------------ |
| book_id    | string    | The id of the current book.    |
| sheet_name | string    | The name of the deleted sheet. |

## Example

### Request

```
PUT https://localhost:8080/api/deleteSheet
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
            "Range": {"row1": 0, "col1": 0, "row2": 100, "col2": 10}
        },
        {
            "name": "Course",
            "Range": {"row1": 0, "col1": 0, "row2": 500, "col2": 50}
        }
    ]
}
```