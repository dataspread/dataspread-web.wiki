```
GET /api/getBooks/{book_id}
```

Returns a list of [sheets](Sheet-Object) within the current book.

## Parameters

### Path Parameters

book_id

## Example

### Request

```
GET https://localhost:8080/api/getSheets/cjfx4leqo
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
        }
    ]
}
```