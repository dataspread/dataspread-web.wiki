```
POST /api/addBook
```

Return the new [book](Book-Object) of the added book.

## Parameters

### URI Parameters

None
### JSON Body Parameters
| Field | Data Type | Description                 |
| ----- | --------- | --------------------------- |
| name  | string    | The name of the added book. |

### Request

```
POST https://localhost:8080/api/addBook
```

### Response

```json
{
    "book": 
    {
            "name": "new_book",
            "id": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```