```
DELETE /api/deleteBook/{book_id}
```

Returns the status.

## Parameters

### JSON Body Parameters

| Field   | Data Type | Description                 |
| ------- | --------- | --------------------------- |
| book_id | string    | The id of the deleted book. |

## Example

### Request

```
DELETE https://localhost:8080/api/deleteBook
JSON Parameters:
{
    "book_id": "cjfx4leqo"
}
```

### Response

```json
{
    "status": "success"
}
```