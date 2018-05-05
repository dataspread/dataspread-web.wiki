```
GET /api/deleteBook/{book_id}
```

Returns the deleted [book](Book-Object).

## Parameters

### Path Parameters

book_id

## Example

### Request

```
GET https://localhost:8080/api/deleteBook/cjfx4leqo
```

### Response

```json
{
    "book": 
    {
        "name": "GPA",
        "id": "cjfx4leqo",
        "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```