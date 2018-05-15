

	PUT /api/filterTable

Return an empty {} when success and error message otherwise.

## Parameters

### JSON Body Parameters

| Field    | Data Type    | Description                                                  |
| -------- | ------------ | ------------------------------------------------------------ |
|table_sheet_id|string|The unique table_sheet_id corresponding to a table and a region of sheet.|
filter|List(string)|A list of predicates to perform the filter on. These predicates will be joined by "AND"|
### Request

```
PUT https://localhost:8080/filterTable
JSON Parameters:
{
    "table_sheet_id": "ajh6u3yqb",
    "filter": [
        "grade >= 60"
    ]
}
```

### Response

```
{}
```

