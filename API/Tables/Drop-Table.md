```
PUT /api/dropTable
```

Return a status indicates it success or not.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
|tableName|string|The name of the table.|


### Request



```
POST https://localhost:8080/dropTable
JSON Parameters:
{
    "tableName":"newtable1"
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data":null
}
```