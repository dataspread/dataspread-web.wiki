```
PUT /api/changeBookName
```

Returns the [book](Book-Object) with the name changed.

## Parameters

### JSON Body Parameters

| Field         | Data Type | Description                 |
| ------------- | --------- | --------------------------- |
| book_id       | string    | The id of the current book. |
| new_book_name | string    | The new name of the book.   |

## Example

### Request

```
PUT https://localhost:8080/api/changeBookName
JSON Parameters:
{
    "book_id": "cjfx4leqo",
    "new_book_name": "curved_GPA"
}
```

### Response

```json
{
    "book": {
        "name": "curved_GPA",
        "id": "cjfx4leqo",
        "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg",
        "last_modified": "1526212800",
        "created_time": "1482624000"
    }
}
```