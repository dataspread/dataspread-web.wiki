

	PUT /api/filterTable

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field    | Data Type    | Description                                                  |
| -------- | ------------ | ------------------------------------------------------------ |
|tableSheetId|string|The unique tableSheetId corresponding to a table and a region of sheet.|
filter|List(string)|A list of predicates to perform the filter on. These predicates will be joined by "AND"|
### Request

```
PUT https://localhost:8080/filterTable
JSON Parameters:
{
    "tableSheetId": "ajh6u3yqb",
    "filter": [
        "grade >= 60"
    ]
}
```

### Response

```
{
    "status": "success",
    "message": null
}
```

