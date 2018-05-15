```
PUT /api/shiftSheets
```

Return the ordered list of [sheets](Sheet-Object) which is the same as the input list.

## Parameters

### JSON Body Parameters

| Field  | Data Type    | Description                           |
| ------ | ------------ | ------------------------------------- |
| bookId | String       | The id of the current book.           |
| Sheets | List(String) | The new ordered list of sheets names. |

### Request

```
PUT https://localhost:8080/api/shiftSheets
JSON Parameters:
{
    "sheets": ["Student", "Course", "Grade"]
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": {
        "sheets": [
            {
                "name": "Student",
                "numRow": 300,
                "numCol": 100
            },
            {
                "name": "Course",
                "numRow": 500,
                "numCol": 50
            },
            {
                "name": "Grade",
                "numRow": 200,
                "numCol": 50
            }
        ]
    }
}
```