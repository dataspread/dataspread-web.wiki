```
PUT /api/createTable
```

Return the a unique identifier between the created table and the given sheet region and a unique shared link 
for the created table.

## Requirement and Assumptions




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
  "book_name":"demo",
  "sheet_name":"Sheet1",
  "user_id":"uuuuuuuu",
  "table_name":"newtable",
  "row_1":0,
  "row_2":4,
  "col_1":0,
  "col_2":3,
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
    "table_sheet_id":"ajh6u3yqb",
    "link":"vjh6u3yqsFYTAMONBUX"
}
```