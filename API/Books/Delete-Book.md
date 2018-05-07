```
PUT /api/deleteBook/{book_id}
```

Returns the deleted [book](Book-Object).

## Parameters

### JSON Body Parameters

| Field   | Data Type | Description                 |
| ------- | --------- | --------------------------- |
| book_id | string    | The id of the deleted book. |

## Example

### Request

```
PUT https://localhost:8080/api/deleteBook/cjfx4leqo
JSON Parameters:
{
    "book_id": "cjfx4leqo"
}
```

### Response

```json
{
    "book": {
        "name": "GPA",
        "id": "cjfx4leqo",
        "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```