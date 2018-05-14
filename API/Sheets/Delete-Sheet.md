```
DELETE /api/deleteSheet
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
DELETE https://localhost:8080/api/deleteSheet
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
            "num_row": 300,
            "num_col": 100
        },
        {
            "name": "Course",
            "num_row": 500,
            "num_col": 50
        }
    ]
}
```