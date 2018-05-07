

	PUT /api/createTable

Return the filtered [table](Table-Object).

## Parameters

### JSON Body Parameters

| Field      | Data Type    | Description                           |
| ---------- | ------------ | ------------------------------------- |
| table_name | string       | The table to be filtered.             |
| filter     | List(string) | The attribute to perform the sort on. |

### Request

```
PUT https://localhost:8080/api/sortTable
JSON Parameters:
{
    "table_name": "students",
    "filter": [
        "GPA >= 3.0"
    ]
}
```

### Response

```
{
    "table": [
        {
            "name": "students",
            "table_id": "cjfx4leqo",
            "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg",
            "range": [1, 12, 1, 13]
        }
    ]
}
```

