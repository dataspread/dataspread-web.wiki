### Motivation
Spreadsheet software is the tool of choice for ad-hoc tabular data management, manipulation, querying, and visualization with adoption by billions of users. However, spreadsheets are not scalable, unlike database systems. We develop DataSpread, a system that holistically unifies databases and spreadsheets with the goal of working with massive spreadsheets: DataSpread retains all of the advantages of spreadsheets, including ease of use, ad-hoc analysis and visualization capabilities, and a schema-free nature, while also adding the scalability and collaboration abilities of traditional relational databases. We design DataSpread with a spreadsheet front-end and a regular relational database back-end.

### Features
DataSpread is built using [PostgreSQL][postgressite] and [ZKSpreadsheet][zksite], an open-source web-based spreadsheet tool.

DataSpread's version 0.1 enables users to scale to **billions of cells and return results for common spreadsheet operations within seconds**. It does so via on-demand loading of spreadsheet data. DataSpread's version 0.3 introduces table functionality and relational operators, which enable users to manage relational tables using DataSpread's frontend.


Like traditional spreadsheet software, DataSpread supports standard spreadsheet book and sheet operations like Load, Rename, Delete, and Import (via XLS and XLSX, and CSV). Any updates to the spreadsheets are automatically reflected in the underlying database.

Also like traditional spreadsheet software, DataSpread supports the use of 225+ spreadsheet functions, along with formatting and styling operations. It supports row and column operations like insert, delete, cut, copy, and paste; during insertion and deletion, formulae are updated, as is the case in traditional spreadsheet software. 

It supports all of these operations while scaling to *arbitrarily large* spreadsheets.

### Key Design Innovations

* DataSpread employs a _flexible hybrid data model_ to represent spreadsheet data within a database. 
* DataSpread uses _positional indexing techniques_ to both locate data by position and keeps it up-to-date as the data is updated. 
* DataSpread employs an _LRU caching mechanism_ to retrieve and keep in memory data from the database on demand. 
* DataSpread employs _speculative fetching_ to fetch additional data beyond the user's current spreadsheet window. 
* DataSpread enables users to link spreadsheet cells with relational tables and allows simple table operations.  
* DataSpread evaluates the formulae asynchronously thereby not holding the users for long running operations.
* DataSpread introduces relational operations to enable users to issue SQL queries to the underlying database.  

### Future Plan

* Optimize the computation of spreadsheet formulae by using joint formula evaluation and optimization. 
* Create multiple views for displayed tables using different orderings.  
* Allow for multi-user sharing. 


[zksite]: https://www.zkoss.org/product/zkspreadsheet
[postgressite]: https://www.postgresql.org/