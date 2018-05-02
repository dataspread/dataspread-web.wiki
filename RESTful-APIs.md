To allow programmatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 
These APIs abstract the backend functionality of DataSpread and be used to build an interface for DataSpread. 
We currently support the following set of API. 

* `/getBooks`

  Gets a list of books names.
  
  Output: List(String)

  Sample: {"books":["GPA","strike_locations","global_inflation_rates","tuition_waivers"]}

* `/getSheets/{book}`

  Gets a list of sheet names for a specific book.

  Output: List(String)

  Sample: {"sheets":["Strikes","activities","equipments"]}


* `/getCell/{book}/{sheet}/{row}/{col}`

  Gets a specific cell of a sheet based on a row and column number.

  Output: Cell

  Sample: {"cell":{row="1", col="1", value="test", formula=""}}

* `/getCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Get a collection of cells based on a range. 

  Output: List(Cell)

  Sample: {"cells":[{row="1", col="1", value="test", formula=""},{row="1", col="2", value="test2", formula=""}]}

* `/putCell/{book}/{sheet}/{row}/{col}/{value}`

  Update the value of a cell.

  Input: Path variables: book, sheet, row, col, value. 

  Output: Boolean

  Sample: {"success":"True"}

* `/putCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Update the value of all the cells that are specified by a range.
This request accepts the value as the body of the request. 

  Input: Path variables: book, sheet, row1, row2, col1, col2. Request body: value.

  Output: Boolean

  Sample: {"success":"True"}

## **Table Functions**

* `/createTable/{book}/{sheet}/{table}/{row1}-{row2}/{col1}-{col2}`

  Create a new table in the specified book, sheet, and range on the sheet.

  Input: Path variables: book, sheet, row1, row2, col1, col2. 

  Output: Boolean

  Sample: {"success":"True"}

* `/linkTable/{book}/{sheet}/{table}/{row1}-{row2}/{col1}-{col2}`

  Link a table from the database to the specified book, sheet, and range on the sheet.

  Input: Path variables: book, sheet, row1, row2, col1, col2.

  Output: Range

  Sample: {"range": {"row1 = 1", "col1 = 1", "row2 = 3", "col2 = 4"}}

* `/sortTable/{table}/{order}`

  Sort a table by the given order clause.

  Input: Path variables: table, order.

  Output: Boolean

  Sample: {"success":"True"}

* `/filterTable/{table}/{filter}`

  Filter the table with the given filter clause. 

  Input: Path variables: table, filter.

  Output: Boolean

  Sample: {"success":"True"}
### TODOs
* Get Sheet Metadata, e.g., the total number of rows and columns.
* Insert/Delete row/column.
* Link table.
* Push formula updates from the back-end.
* Integrate with DataSpread interface. 
