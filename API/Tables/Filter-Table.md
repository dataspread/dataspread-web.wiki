

    PUT /api/filterTable

 Return a status indicates whether the operation has been successfully done or not.

## Parameters

### JSON Body Parameters

| Field    | Data Type    | Description                                                  |
| -------- | ------------ | ------------------------------------------------------------ |
|linkTableId|String|The unique linkTableId corresponding to a table and a region of sheet.|
filter|List(String)|A List of predicates to perform the filter on. These predicates will be joined by "AND"|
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
    "data": null
}
```

