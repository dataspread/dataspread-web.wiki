![DataSpread logo](../../dataspread.github.io/raw/master/images/dataspread-fiverr2-cropped.png)

DataSpread is a _spreadsheet-database hybrid system_ with a spreadsheet front end and a database backend. Thus, DataSpread inherits the flexibility and ease-of-use of spreadsheets, as well as the scalability and power of databases. DataSpread is a multi-year project supported by the National Science Foundation via award number 1633755.

You can directly use DataSpread via our cloud-hosted [site][siteinfo]. Try this step-by-step guide to get a quick glimpse of what DataSpread is and what it can do [[Quick Start Guide]].

### Features
DataSpread is built using [PostgreSQL][postgressite] and [ZKSpreadsheet][zksite], an open-source web-based spreadsheet tool.

DataSpread's version 0.1 enables users to scale to **billions of cells and return results for common spreadsheet operations within seconds**. It does so via on-demand loading of spreadsheet data. DataSpread's version 0.3 introduces **the ability to declare and operate on tables, along with the ability to employ relational operators and SQL, all within the spreadsheet interface**, enabling users to perform interactive tabular data management.

Like traditional spreadsheet software, DataSpread supports standard spreadsheet book and sheet operations like Load, Rename, Delete, and Import (via XLS and XLSX, and CSV). Any updates to the spreadsheets are automatically reflected in the underlying database.

Also like traditional spreadsheet software, DataSpread supports the use of 225+ spreadsheet functions, along with formatting and styling operations. It supports row and column operations like insert, delete, cut, copy, and paste; during insertion and deletion, formulae are updated, as is the case in traditional spreadsheet software.

It supports all of these operations while scaling to *arbitrarily large* spreadsheets.

In addition, starting from version 0.3, DataSpread supports **tables management** and **SQL and relational algebra**, all within the spreadsheet interface. That is, DataSpread allows users to declare and use tables from the spreadsheet front-end or the relational database back-end, and reuse the same tables multiple times across the same or different spreadsheets. Moreover, DataSpread enables users to express SQL queries or relational algebra within the spreadsheet interface, allowing users to compose complex relational expressions beyond what spreadsheets can currently offer. For example, expressing joins is now a simple matter of a few clicks on the frontend.

Also starting from version 0.3, DataSpread no longer requires users to wait for complex or large formulae to be evaluated, by displaying placeholder values, and filling these values asynchronously via our **asynchronous formula evaluation engine**.

## [[User Guide]]
1. [[Setup Instructions]]
2. [[Basic Spreadsheet Usage]]
    1. [[Book Management]]
    2. [[Data Operations]]
    3. [[User Management]]
3. [[Tables Management]]
4. [[Formulae Using Tables]]
5. [[Querying Tables]]


[siteinfo]: http://kite.cs.illinois.edu:8080
