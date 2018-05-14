```
PUT /api/clearSheet
```

Return the ordered list of [sheets](Sheet-Object) with the cleaned sheet.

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
            "num_row": 300,
            "num_col": 100
        },
        {
            "name": "Course",
            "num_row": 500,
            "num_col": 50
        },
        {
            "name": "Grade",
            "num_row": 200,
            "num_col": 50
        }
    ]
}
```