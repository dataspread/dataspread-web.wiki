Users can navigate the spreadsheet by interacting with the bins of the overview via clicking and semamtic zooming operations.

### Clicking
When a user clicks on a specific bin, the system displays the corresponding spreadsheet data; users can use this to jump to a specific spreadsheet location without having to scroll endlessly. For example, in Figure 2b, as the user clicks on the _Boston_ bin, the data corresponding to Boston is displayed (Figure 2c). Note that the click operation is different from the traditional spreadsheet `Filter` operation. `Filter` hides spreadsheet data that do not satisfy the filtering condition while clicking brings the desired subset of data in view without hiding the rest. Users are free to navigate to other portions through scrolling
even after clicking a bin, unlike filtering, where users need to issue another `Filter` to bring other data into view.
![](./Images/navigationOp.PNG)
<p align="center"> 
Figure 2: The Navigational Operations.
</p>

### Semantic Zooming 
Users can zoom into a specific bin to view more fine-grained information or zoom out to view a more coarse-grained information, via semantic zooming. For example, in Figure 2a, from the bin _Ashville-Boston_ when the user zooms in to the next level, the system displays the bins _Ashville_, _Austin_, and _Boston_ (Figure 2b). If the user zooms out of the current granularity, again the system displays the bins _Ashville-Boston_, _Chicago-Denver_, and others. Users can only zoom into any bin that
contains multiple unique values.
 
