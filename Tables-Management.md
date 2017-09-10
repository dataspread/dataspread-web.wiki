The tables functionality enables users to declare a region of the spreadsheet synced with a relational table in the underlying database. DataSpread adds a context menu to deal with tables as shown in the following figure. 
We will talk about those operations that a user can perform using this context menu in the below sections. All the table operations act on a selected region.

![Table Operations](./Images/DataSpread-TableOperations.png)

### Create a table
Users can create a relational table from the spreadsheet cells. For this first select an area that has data organized as rows and columns as shown in the above figure. Then choose the create table option. The create table prompts the for a table name. After entering a table name, DataSpread creates a table in the underlying database and links the table to the selected region. 

### Link a table (Display Table)
Link a table means to display data from an existing database to the sheet in the selected region. To declare a region on the spreadsheet as mapped with a table from the underlying database, select an area on the spreadsheet and choose the link option. Selecting the link option brings up a dialog to pick a table to be associated with the selected area.   
 
### Unlink a table 
Select any cell from the table and choose the unlink operation to remove the association between the table area and the table from the underlying database. Notice here that the table in the database is not deleted, this action only removes the link between the sheet and the table.

### Append/Delete rows
To add rows to a table, select cells organized as rows just below a linked table and choose the append rows option. To remove a tuple select a tuple from the table and choose delete row option. 

### Append/Delete Columns
To add columns to a table, select cells organized as rows just right of a linked table and choose the create columns option. To drop a column select a column from the table and choose the delete column option. 