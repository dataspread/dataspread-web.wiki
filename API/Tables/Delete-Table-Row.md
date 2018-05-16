```
POST /deleteTableRow
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|tableSheetId|string|The unique tableSheetId corresponding to a table and a region of sheet.|
|row|int|The relative row id in the linked region to perform delete|
### Request

```
POST https://localhost:8080/deleteTableRow
JSON Parameters:
{
	"tableSheetId":"tjh5si3w6"
	"row": 1
}
```

### Response

```json
{
    "status": "success",
    "message": null
}
```