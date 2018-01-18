To allow programatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 



* `/getBooks`

Gets a list of books names.

* `/getSheets/{book}`

Gets a list of sheet names for a specific book.

* `/getCell/{book}/{sheet}/{row}/{col}`



* `/getCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`

* `/putCell/{book}/{sheet}/{row}/{col}/{value}`

* `/putCells/{book}/{sheet}/{row1}-{row2}/{col1}-{col2}`