```
PUT /api/sortTable
```
Return the sorted [table](Table-Object).

## Parameters

### JSON Body Parameters

| Field     | Data Type    | Description                                                  |
| --------- | ------------ | ------------------------------------------------------------ |
| table_id  | string       | The unique table_id which reference to the table within the sheet. |
| attribute | List(string) | The attributes to perform the sort on.                       |
| order     | List(string) | The order of the sort with respect to the attributes.        |

### Request

```
PUT https://localhost:8080/api/sortTable
JSON Parameters:
{
    "table_name": "students",
    "attribute": [
        "GPA"
    ],
    "order": [
        "DESC"
    ]
}
```

### Response

```json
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