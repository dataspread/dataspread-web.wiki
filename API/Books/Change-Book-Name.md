```
GET /api/changeBookName/{book_id}/{new_book_name}
```

Returns the [book](Book-Object) with the name changed.

## Parameters

### Path Parameters

book_id, new_book_name

## Example

### Request

```
GET https://localhost:8080/api/changeBookName/cjfx4leqo/curved_GPA
```

### Response

```json
{
    "book": 
    {
        "name": "curved_GPA",
        "id": "cjfx4leqo",
        "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```