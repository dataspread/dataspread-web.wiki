```
PUT /api/changeBookName/{book_id}/{new_book_name}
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
PUT https://localhost:8080/api/changeBookName/cjfx4leqo/curved_GPA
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
        "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```