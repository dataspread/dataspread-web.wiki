The navigation panel provides a high level overview of the Spreadsheet. This helps users to sift through a large amount of data by abstracting the spreadsheet at different levels of granularity. The abstraction is a hierarchical navigation tree. At any given level of the tree, users can click through the nodes to access specific portions of the spreadsheet they are interested in without having to scroll through millions of rows. Each node contains the following information:
* The name of the node (**Name**)
* The first and last row numbers of the rows the node spans (**[Start, End]**)
* The number of children of that node (**Sub-categories**)
* The histogram distribution of the children nodes.

For example, in Figure 1, we can see the first two nodes at topmost level of the tree. We will talk about the operations that a user can perform on the navigation panel in the sections below. 
### Show/Hide the Navigation Panel
The navigation panel is hidden by default. After either importing or loading a spreadsheet, users can choose to display the navigation panel by checking View->Navigation Panel (Figure 1). Unchecking the option would hide the panel. 
![](./Images/viewNav.JPG)
<p align="center"> 
Figure 1: Show/Hide Navigation Panel.
</p>

### Scroll the Navigation Tree
The navigation tree always displays the highest level of abstraction, i.e. the topmost level of the tree. At each level, users can scroll through the navigation tree to view all the nodes within that level.
![](./Images/scrollNav.JPG)
<p align="center"> Figure 2: Scroll the navigation tree.</p>

### Expand/Collapse a Node
Each node (except leaf nodes) in the navigation tree can be expanded. When a node is expanded, it's children nodes are displayed. On the other hand, when an expanded node is collapsed, the children nodes are hidden. Note that, the color of the histogram of all the nodes at any given level is the same, but different from other levels. For example, in Figure 1 , the color of the histograms at level 0 is red(ish) while at level 1, the color is violet.
![](./Images/expandNav.JPG)
<p align="center"> Figure 3: Expand/Collapse a Node.</p>

### Organize the Spreadsheet by Different Attributes
Users can choose to organize a spreadsheet by any attribute. This can be done by selecting an attribute from the drop down menu **Organize By** in the navigation panel. Whenever user selects an attribute, the spreadsheet is sorted and a new navigation tree based on the selected attribute is displayed. In the absence of a organizing attribute (when a spreadsheet is either imported or opened for the first time), the navigation tree is constructed by uniformly distributing the rows to each node, at any given level.
![](./Images/orgNav.JPG)
<p align="center"> Figure 4: Organize a spreadsheet.</p>

### Click Through the Tree Nodes (substitutes scroll)
Each node at any given level spans several rows within the spreadsheet. When user clicks on a node, the spreadsheet focus is shifted to the first row corresponding to that node. This is a substitution of the users scrolling to specific regions of interest. This feature comes in handy for large spreadsheets.
### Click Through the Histogram Columns (also substitutes scroll)
This has the same effect as clicking through the nodes. The columns in the histogram of a node at level _**k**_ corresponds to the children of that node, i.e. nodes in the next level _**k+1**_. This provides an alternate option to expanding a node and clicking through it's children. 
![](./Images/clickNav.JPG)
<p align="center"> Figure 5: Click through (a) Nodes, and (b) Chart columns.</p>

### Restrictions
* The navigation feature only works for tabular data, currently.
* The first row of the table is the header.
* All the computation is in memory and one shot. Therefore, larger the spreadsheet slower the construction time for the navigation panel.
* Only string sort is supported when organizing the spreadsheet.
