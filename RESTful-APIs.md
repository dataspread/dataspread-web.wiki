To allow programmatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 
These APIs abstract the backend functionality of DataSpread and be used to build an interface for DataSpread. 
We currently support the following set of API. 

* `api/getBooks`

  Gets a list of books names.
  
  Output: List(String)

  Sample: {"books":["GPA","strike_locations","global_inflation_rates","tuition_waivers"]}

* `api/getSheets/{book}`

  Gets a list of sheet names for a specific book.

  Output: List(String)

  Sample: {"sheets":["Strikes","activities","equipments"]}


* `api/getCell/{book}/{sheet}/{row}/{col}`

  Gets a specific cell of a sheet based on a row and column number.

  Output: Cell

  Sample: {"cell":{row="1", col="1", value="test", formula=""}}

* `api/getCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Get a collection of cells based on a range. 

  Output: List(Cell)

  Sample: {"cells":[{row="1", col="1", value="test", formula=""},{row="1", col="2", value="test2", formula=""}]}

* `api/putCell/{book}/{sheet}/{row}/{col}/{value}`

  Update the value of a cell.

  Input: Path variables: book, sheet, row, col, value. 

  Output: Boolean

  Sample: {"success":"True"}

* `api/putCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Update the value of all the cells that are specified by a range.
This request accepts the value as the body of the request. 

  Input: Path variables: book, sheet, row1, row2, col1, col2. Request body: value.

  Output: Boolean

  Sample: {"success":"True"}

## **Book Functions**

* `api/getBooks`

  Gets a list of books names.
  
  Output: List(String)

  Sample: {"books":["GPA","strike_locations","global_inflation_rates","tuition_waivers"]}

* `api/addBook/{book}`

  Add a new book

  Input: Path variables: book

  Sample: /addBook/students

  Output: Boolean

  Sample: {"success":"True"}

* `api/changeBookname/{book}/{new_book}`

  Change the existing book name

  Input: Path variables: book, new_book

  Sample: /addBook/students/teachers

  Output: Boolean

  Sample: {"success":"True"}

* `api/openBook/{book}`

  Open an existing book

  Input: Path variables: book

  Sample: /openBook/students/teachers

  Output: a list of sheet names and a collection of cells of the first sheet

  Sample: {"sheets":["Strikes","activities","equipments"], "cells":[{row="1", col="1", value="test", formula=""}]}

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

## **Book Functions**

* `/getBooks`

  Gets a list of books names.
  
  Output: List(String)

  Sample: {"books":["GPA","strike_locations","global_inflation_rates","tuition_waivers"]}

* `/addBook/{book}`

  Add a new book

  Input: Path variables: book

  Sample: /addBook/students

  Output: Boolean

  Sample: {"success":"True"}

* `/changeBookname/{book}/{new_book}`

  Change the existing book name

  Input: Path variables: book, new_book

  Sample: /addBook/students/teachers

  Output: Boolean

  Sample: {"success":"True"}

* `/openBook/{book}/{new_book}`

  Change the existing book name

  Input: Path variables: book, new_book

  Sample: /addBook/students/teachers

  Output: Boolean

  Sample: {"success":"True"}

## **Sheet Functions**

* `/getSheets/{book}`

  Gets a list of sheet names for a specific book.

  Output: List(String)

  Sample: {"sheets":["Strikes","activities","equipments"]}

## **Table Functions**

* `/createTable/{book}/{sheet}/{table}/{row1}-{row2}/{col1}-{col2}`

  Create a new table in the specified book, sheet, and range on the sheet.

  Input: Path variables: book, sheet, row1, row2, col1, col2. 

  Output: Boolean

  Sample: {"success":"True"}

* `/linkTable/{book}/{sheet}/{table}/{row1}-{row2}/{col1}-{col2}`

  Link a table from the database to the specified book, sheet, and range on the sheet.

  Input: Path variables: book, sheet, row1, row2, col1, col2.

  Output: List(Cell)

  Sample: {"cells":[{row="1", col="1", value="test", formula=""},{row="1", col="2", value="test2", formula=""}]}

* `/sortTable/{table}/{attribute}/{order}/{row1}-{row2}/{col1}-{col2}`

  Sort a table by the given order clause.

  Input: Path variables: table, order(the statement in the ORDER BY clause in SQL query), the range(row1, row2, row3, row4).

  Input Sample: Suppose there's a table called students with attributes name, class, and GPA. We want to sort this table by GPA from highest to lowest in the given range. The table input would be the table name "students", the attribute would be "GPA", and the order would be "DESC" for descending order. 

  Output: Range

  Output Sample: {"range": {"row1 = 1", "col1 = 1", "row2 = 3", "col2 = 4"}}

* `/filterTable/{table}/{filter}/{row1}-{row2}/{col1}-{col2}`

  Filter the table with the given filter clause. 

  Input: Path variables: table, filter(the statement in the WHERE clause in SQL query), the range(row1, row2, row3, row4).

  Input Sample: Suppose there's a table called students with attributes name, class, and GPA. We want to filter out all the non-seniors from the students table in the given range. The table input would be the table name "students", the filter input would be "class = senior".

  Output: Range

  Output Sample: {"range": {"row1 = 1", "col1 = 1", "row2 = 3", "col2 = 4"}}
### TODOs
* Get Sheet Metadata, e.g., the total number of rows and columns.
* Insert/Delete row/column.
* Link table.
* Push formula updates from the back-end.
* Integrate with DataSpread interface. 
