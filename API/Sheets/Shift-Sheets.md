```
PUT /api/shiftSheets
```

Return the ordered list of [sheets](Sheet-Object) which is the same as the input list.

## Parameters

### JSON Body Parameters

| Field   | Data Type                     | Description                     |
| ------- | ----------------------------- | ------------------------------- |
| book_id | string                        | The id of the current book.     |
| Sheets  | List of [Sheet](Sheet-Object) | The new ordered list of sheets. |

### Request

```
PUT https://localhost:8080/api/shiftSheets
JSON Parameters:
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
            "range": {"row1": 0, "col1": 0, "row2": 0, "col2": 0}
        }
    ]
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
            "range": {"row1": 0, "col1": 0, "row2": 0, "col2": 0}
        }
    ]
}
```