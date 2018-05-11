

	PUT /api/filterTable

Return the filtered [table](Table-Object).

## Parameters

### JSON Body Parameters

| Field    | Data Type    | Description                                                  |
| -------- | ------------ | ------------------------------------------------------------ |
| table_id | string       | The unique table_id which tells the reference of the table object. |
| filter   | List(string) | The attribute to perform the filter on.                      |

### Request

```
PUT https://localhost:8080/api/filterTable
JSON Parameters:
{
    "table_id": "cjfx4leqo",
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

