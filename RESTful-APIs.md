To allow programmatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 
These APIs abstract the backend functionality of DataSpread and be used to build an interface for DataSpread. 
We currently support the following set of API. 

* `/getBooks`

  Gets a list of books names.
  
  Output: List"<String>"

  Sample: ["GPA","strike_locations","global_inflation_rates","tuition_waivers"]

* `/getSheets/{book}`

  Gets a list of sheet names for a specific book.

  Output: List"<String>"

  Sample:["Strikes","activities","equipments"]


* `/getCell/{book}/{sheet}/{row}/{col}`

  Gets a specific cell of a sheet based on a row and column number.

  Output: 

* `/getCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Get a collection of cells based on a range. 

* `/putCell/{book}/{sheet}/{row}/{col}/{value}`

  Update the value of a cell.

* `/putCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

  Update the value of all the cells that are specified by a range.
This request accepts the value as the body of the request. 

### TODOs
* Get Sheet Metadata, e.g., the total number of rows and columns.
* Insert/Delete row/column.
* Link table.
* Push formula updates from the back-end.
* Integrate with DataSpread interface. 
