```
POST /api/unlinkTable
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|tableSheetId|string|The unique tableSheetId corresponding to a table and a region of sheet.|

### Request

```
POST https://localhost:8080/api/linkTable
JSON Parameters:
{
	"tableSheetId":"tjh5si3w6"
}
```

### Response

```json
{
    "status": "success",
    "message": null
}
```