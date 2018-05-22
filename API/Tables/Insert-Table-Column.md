```
POST /insertTableColumn
```

 Return a status indicates whether the operation has been successfully done or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|linkTableId|String|The unique linkTableId corresponding to a table and a region of sheet.|
|column|Int|The relative column id in the linked region to perform insert. The id for the first column is 0.|
|type|String|The type of newly inserted column.|
|value|List(Object)|The values of the column to perform insert. The length of the List and the type of its values must be strictly consistent with the schema. Null value can be represented with an empty String "".|
### Request

```
POST https://localhost:8080/insertTableColumn
JSON Parameters:
{
    "linkTableId":"tjh5si3w6"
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
    "message": null,
    "data": null
}
```