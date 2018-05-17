```
POST /changeTableColumn
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|linkTableId|string|The unique linkTableId corresponding to a table and a region of sheet.|
|column|int|The relative column id in the linked region to change|
|columnName|string|The target columnName|
### Request

```
POST https://localhost:8080/changeTableColumn
JSON Parameters:
{
    "linkTableId":"tjh5si3w6",
    "column": 1,
    "columnName":"Age"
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