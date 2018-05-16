```
PUT /api/dropTable
```

Return a status indicates it success or not.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
| userId|string|The id of user|
|tableName|string|The name of the table.|


### Request



```
POST https://localhost:8080/dropTable
JSON Parameters:
{
    "userId":"uuuuuuuu",
    "tableName":"newtable1"
}
```

### Response

```json
{
    "status": "success",
    "message": null
}
```