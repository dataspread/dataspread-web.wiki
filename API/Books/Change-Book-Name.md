```
GET /api/changeBookName/{old_book_name}/{new_book_name}
```

Returns the [book](Book-Object) with the name changed.

## Parameters

### Path Parameters

old_book_name, new_book_name

### URI Parameters

None

## Example

### Request

```
GET https://localhost:8080/api/changeBookName/GPA/curved_GPA
```

### Response

```json
{
    "book": 
    {
            "name": "curved_GPA",
            "id": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
    }
}
```