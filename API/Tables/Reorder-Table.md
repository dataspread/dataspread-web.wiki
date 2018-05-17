```
PUT /api/reorderTable
```
Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field     | Data Type    | Description                                                  |
| --------- | ------------ | ------------------------------------------------------------ |
|linkTableId|String|The unique linkTableId corresponding to a table and a region of sheet.|
|attributeOrderPair|List(List(String))|The attributes and orders to perform the sort on.|

### Request

```
PUT https://localhost:8080/api/reorderTable
JSON Parameters:
{
    "linkTableId":"sjh5wamgj",
    "attributeOrderPair": [
        ["age", "DESC"],
        ["grade", "ASC"]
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