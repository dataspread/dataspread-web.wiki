```
PUT /api/createTable
```

Return the a unique identifier between the created table and the given sheet region and a unique shared link 
for the created table.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
| bookName    | string    | The name of the current book.                    |
| sheetName | string    | The name of the current sheet.                  |
| tableName | string    | The name of the created table.                  |
|userId  |  string|The id of user|
| row1      | int       | The row where the table begins on the sheet.    |
| row2      | int       | The row where the table ends on the sheet.      |
| col1      | int       | The column where the table begins on the sheet. |
| col2      | int       | The column where the table ends on the sheet.   |
|schema|list(string)|List of type corresponding to each column|


### Request



```
POST https://localhost:8080/createTable
JSON Parameters:
{
  "bookName":"demo",
  "sheetName":"Sheet1",
  "userId":"uuuuuuuu",
  "tableName":"newtable",
  "row1":0,
  "row2":4,
  "col1":0,
  "col2":3,
  "schema":[
    "TEXT",
    "INTEGER",
    "FLOAT",
    "INTEGER"
  ]
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": {
                "tableSheetId":"ajh6u3yqb",
                "link":"vjh6u3yqsFYTAMONBUX"
            }
}
```