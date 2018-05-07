To allow programmatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 
These APIs abstract the backend functionality of DataSpread and be used to build an interface for DataSpread. 
We currently support the following set of API. 

### [Cells](Cell-Object)

- **[<code>GET</code> Get Cells](Get-Cells)**
- **[<code>PUT</code> Put Cells](Put-Cells)**

### [Books](Book-Object)

- **[<code>GET</code> Get Books](Get-Books)**
- **[<code>POST</code> Add Book](Add-Book)**
- **[<code>PUT</code> Delete Book](Delete-Book)**
- **[<code>PUT</code> Change Book Name](Change-Book-Name)**

### [Sheets](Sheet-Object)

- **[<code>GET</code> Get Sheets](Get-Sheets)**
- **[<code>POST</code> Add Sheet](Add-Sheet)**
- **[<code>POST</code> Copy Sheet](Copy-Sheet)**
- **[<code>PUT</code> Delete Sheet](Delete-Sheet)**
- **[<code>PUT</code> Change Sheet Name](Change-Sheet-Name)**
- **[<code>PUT</code> Shift Sheets](Shift-Sheets)**

### [Tables](Table-Object)

- **[<code>POST</code> Create Table](Create-Table)**
- **[<code>PUT</code> Filter Table](Filter-Table)**
- **[<code>POST</code> Link Table](Link-Table)**
- **[<code>PUT</code> Sort Table](Sort-Table)**
- **[<code>POST</code> Unlink Table](Unlink-Table)**

### [Format](Format)

- **[<code>PUT</code> Change Format](Change-Format)**

### [Authenication](Authenication)

### TODOs
* Get Sheet Metadata, e.g., the total number of rows and columns.
* Insert/Delete row/column.
* Link table.
* Push formula updates from the back-end.
* Integrate with DataSpread interface. 

[Books]: /accounts/
[Sheets]: /services/
[Format]: /channel-types
