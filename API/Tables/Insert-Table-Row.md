```
POST /insertTableRow
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|linkTableId|String|The unique linkTableId corresponding to a table and a region of sheet.|
|row|Int|The relative row id in the linked region to perform insert|
|value|List(Object)|The values of the row to perform insert. The length of the List and the type of each element must be strictly consistent with the schema|
### Request

```
POST https://localhost:8080/insertTableRow
JSON Parameters:
{
    "linkTableId":"tjh5si3w6"
    "row": 1
    "value":[
        1,
        "David",
        3.62
    ]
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