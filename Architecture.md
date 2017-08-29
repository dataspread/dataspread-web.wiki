We have implemented DATASPREAD as a web-based tool on top of a PostgreSQL relational database implementing the Model-View-Controller approach. 

The above figure shows the DataSpread's architecture, which at a high level can be divided into three main layers, i.e., (a) user interface, (b) execution engine, and (c) storage.
 
The user interface layer consists of a spreadsheet widget, which presents a spreadsheet on a web-based interface to users and records the interactions on it. 

The execution engine layer is a web application developed in Java that resides on an application server. 
The controller accepts user interactions in form of events and identifies the corresponding actions, e.g., a formula update is sent to the formula parser, an update to a cell is sent to the cell cache. 
The dependency graph captures the formula dependencies between the cells and aids in triggering the computation of dependent cells. The positional mapper translates the row and column numbers into the corresponding stored identifiers and vice versa. 
The ROM, COM, RCV, and hybrid translators use their corresponding spreadsheet representations and provide a "collection of cells" abstraction to the upper layers. This collection of cells are then cached in memory via an LRU cell cache. 

The storage layer consists of a relational database, which is responsible for persisting data. This data is persisted using a combination of ROM, COM and RCV data models along with positional indexes, which map row and column numbers to corresponding stored identifiers and metadata, which records information about the hybrid data model, and which tables are responsible for handling which rectangular areas on the spreadsheet. 
The hybrid optimizer determines the optimal hybrid data model and is responsible for migrating data across different tables and primitive data models.


Formula evaluation in system is triggered by updates to cells from the user interface. 
In brief, mappings between cells and dependent cells are maintained in a dependency graph;
when users add a formula, the dependent cells are fetched from the LRU cell cache in a read-through manner, with the result being written in a write-through manner.
When users update cells, computation of the cells dependent on it via formulae are triggered, with prioritization given to the cells visible to the user.
When a formula is entered into a cell, the parser interprets it and identifies the cells required for its computation.
The cell containing the formula is then said to be \emph{dependent} on the cells required for its computation. The parser captures this dependency, \ie the mapping between a cell and its dependent cells, in a so-called "dependency graph".
The \textit{evaluator} fetches the cells required for computing the formula from the \textit{LRU cell cache} in a read-through manner, \ie the cache fetches the cells that are not present on demand from the underlying layer, and then computes the result of the formula. Finally, it persists the computed result by passing it back to the LRU cell cache in a write-through manner, \ie the cache pushes its updates to the database via the hybrid translator.  
Whenever a user updates a cell, the \textit{evaluator} uses the dependency graph to identify the cells that are dependent on the updated cell and triggers their computations.  
The triggered computations are performed by the evaluator and resultant values are persisted in the database by passing them to the LRU cell cache.   
If the resultant values are different from the old ones, then the \textit{evaluator} triggers computation of the cells dependent on them, if any.

There are a number of challenges in efficient formula evaluation, including compact representation of dependencies, batched evaluation of formulae, and optimizing further for user attention---these are important, but beyond the scope of the present paper on the storage engine.

## Relational Operations
Since \system is built on top of a traditional relational database, it can leverage the SQL engine of the database
and seamlessly support SQL queries on the front-end spreadsheet interface. 