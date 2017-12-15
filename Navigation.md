The navigation panel provides a high level overview of the Spreadsheet. This helps users to sift through a large amount of data by abstracting the spreadsheet at different levels of granularity. The abstraction is a hierarchical navigation tree. At any given level of the tree, users can click through the nodes to access specific portions of the spreadsheet they are interested in without having to scroll through millions of rows. Each nodes contains the following information:
* The name of the node (**Name**)
* The first and last row numbers of the rows the node spans (**[Start, End]**)
* The number of children of that node (**Sub-categories**)
* The histogram distribution of the children nodes.
We will talk about the operations that a user can perform on the navigation panel in the sections below. 

### Show/Hide the Navigation Panel
The navigation panel is hidden by default. After either importing or loading a spreadsheet, users can choose to display the navigation panel by checking View->Navigation Panel. Unchecking the option would hide the panel. 

### Scroll the Navigation Tree
The navigation tree always displays the highest level of abstraction, i.e. the uppermost level of the tree. At each level, users can scroll through the navigation tree to view all the nodes within that level.

### Click Through the Tree Nodes (substitutes scroll)
Each node at any given level spans several rows within the spreadsheet. When user clicks on a node, the spreadsheet focus is shifted to the first row corresponding to that node. This is a substitution of the users scrolling to specific regions of interest. This feature comes in handy for large spreadsheets.

### Click Through the Histogram Columns (also substitutes scroll)
Has the same effect as clicking through the nodes. The columns in the histogram of a node at level _**k**_ corresponds to the children of that node, i.e. nodes in the next level _**k+1**_.
