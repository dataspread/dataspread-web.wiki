```
POST /updateTableCells
```

Return a status indicates it success or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|linkTableId|string|The unique linkTableId corresponding to a table and a region of sheet.|
| row1      | int       | The relative row id where the updates begins on the sheet.    |
| row2      | int       | The relative row id where the updates ends on the sheet.      |
| col1      | int       | The relative column id where the updates begins on the sheet. |
| col2      | int       | The relative column id where the updates ends on the sheet.   |
|values|list(list(object))|The values of the cells to perform insert. The size of the matrix and the type of each element must be strictly consistent with the schema|
### Request

```
POST https://localhost:8080/updateTableCells
JSON Parameters:
{
    "linkTableId":"tjh5si3w6",
    "row1":0,
    "row2":0,
    "col1":0,
    "col2":0,
    "values":[["David"]]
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