

    PUT /api/filterTable

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field    | Data Type    | Description                                                  |
| -------- | ------------ | ------------------------------------------------------------ |
|linkTableId|string|The unique linkTableId corresponding to a table and a region of sheet.|
filter|List(string)|A list of predicates to perform the filter on. These predicates will be joined by "AND"|
### Request

```
PUT https://localhost:8080/filterTable
JSON Parameters:
{
    "linkTableId": "ajh6u3yqb",
    "filter": [
        "grade >= 60"
    ]
}
```

### Response

```
{
    "status": "success",
    "message": null,
    "data":null
}
```

