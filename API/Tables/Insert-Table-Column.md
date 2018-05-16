```
POST /insertTableColumn
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|tableSheetId|string|The unique tableSheetId corresponding to a table and a region of sheet.|
|column|int|The relative column id in the linked region to perform insert|
|type|string|The type of newly inserted column|
|value|list(object)|The values of the column to perform insert. The length of the list and the type of its values must be strictly consistent with the schema. Null value can be represented with an empty string "".|
### Request

```
POST https://localhost:8080/insertTableColumn
JSON Parameters:
{
	"tableSheetId":"tjh5si3w6"
	"column": 1
	"value":[
	    "David",
	    ""
	]
}
```

### Response

```json
{
    "status": "success",
    "message": null
}
```