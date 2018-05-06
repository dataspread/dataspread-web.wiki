```
PUT /api/changeSheetName
```

Returns the ordered list of [sheets](Sheet-Object) including the sheet with name changed.

## Parameters

### JSON Body Parameters

| Field          | Data Type | Description                    |
| -------------- | --------- | ------------------------------ |
| book_id        | string    | The id of the current book.    |
| old_sheet_name | string    | The current name of the sheet. |
| new_sheet_name | string    | The new name of the sheet.     |

## Example

### Request

```
PUT https://localhost:8080/api/changeSheetName
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "old_sheet_name": "Grade",
    "new_sheet_name": "curvedGrade"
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
            "name": "curvedGrade",
            "range": {"row1": 0, "col1": 0, "row2": 0, "col2": 0}
        }
    ]
}
```