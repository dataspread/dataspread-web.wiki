```
POST /api/referenceTable
```

Given a shared link of table which created by other user. Reference it to a new local table.

Return a status indicates whether the operation has been successfully done or not.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                  |
| ---------- | --------- | -------------------------------------------- |
| tableName | String    | The new local name of the linked table.                  |
| tableSharedLink      | String      | A unique shared link for the referenced table.    |
### Request

```
POST https://localhost:8080/api/referenceTable
JSON Parameters:
{
    "tableSharedLink":"Sheet1",
    "tableName":"vjh6u3yqsFYTAMONBUX"
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": {
                "linkTableId":"ajh6u3yqb",
                "link":"vjh6u3yqsFYTAMONBUX"
            }
}
```