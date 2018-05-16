```
POST /deleteTableColumn
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|tableSheetId|string|The unique tableSheetId corresponding to a table and a region of sheet.|
|column|int|The relative column id in the linked region to perform delete|
### Request

```
POST https://localhost:8080/deleteTableColumn
JSON Parameters:
{
	"tableSheetId":"tjh5si3w6"
	"column": 1
}
```

### Response

```json
{
    "status": "success",
    "message": null
}
```