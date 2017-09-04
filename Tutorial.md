This tutorial aims to give you a brief overview of what DataSpread provides you which covers some basic operations and database functions. By completing this tutorial, you should be able to understand how to use DataSpread in a generic way. For more detailed operations, please refer to our [User Guide](Home).

1. [Register Account and Manage Book](#register-account-and-manage-book)
2. [Copy Data and Create Table](#copy-data-and-create-table)
3. [Formula and Query Table](#formula-and-qeury-table)
4. [Load Table and Use Relational Operators](#load-table-and-use-relational-operators)

### Start
When you open the application in the browser, you will be logged in as a guest with a new book opened in the application.

![New Application](./Images/DataSpread-NewApplication.png)

### Register Account and Manage Book
Click on the "Register" button on top-right, register with your unique username and password. 

![Tutorial Register](./Images/DataSpread-TutorialRegister.png)

Then, click on the "submit" button and you will be automatically logged in with a new book opened. Next, Go to the "File" menu on top-left and select the "rename" option. 

![Tutorial Menu](./Images/DataSpread-TutorialMenu.png)

Put a name for this book such as "tutorial" and Click on "save" button. 

![Tutorial RenameBook](./Images/DataSpread-TutorialRenameBook.png)

Go to the "File" menu again and select the "open" option. You should get a popup window with "tutorial" in the book list. 

![Tutorial CheckBook](./Images/DataSpread-TutorialCheckBook.png)

Let's check out some sheet operations. Click on the green "+" button on bottom-left which will create a new sheet. 

![Tutorial AddSheet](./Images/DataSpread-TutorialAddSheet.png)

Double click on "sheet3" which will allow you to rename the sheet. Rename the sheet to "My Sheet" and press enter to confirm the action.

### Copy Data and Create Table
Now let's create some data on the sheet. Please copy the table below.

| employee |  dept  | supervisor | salary |
| -------- | ------ | ---------- | ------ |
|  Jesse   |   IT   |  Paul      | 80000  |
|  Mike    |  Sales |  Naomi     | 100000 |
|  Rhonda  |  Engr  |  Mel       | 120000 |
|  Lee     |  Engr  |  Mel       | 130000 |

Select the cell A1 and use your paste shortcut to copy the data. The above table should be automatically filled into the sheet with a range of `A1:D4`.

![Tutorial Copy](./Images/DataSpread-TutorialCopy.png)

Next, select the region `A1:C4` (Don't include the salary column) and right click on the selected region. On the popup menu, move your cursor to table and select the "create" option.

![Tutorial CreateTable](./Images/DataSpread-TutorialCreateTable.png)

In the popup window, put your desired table name such as "employeelist" and click on the "create" button. A Message with "Table EMPLOYEELIST is Successfully Created" will be shown and the format of the region should be changed as below. 

![Tutorial CreateTableSuccess](./Images/DataSpread-TutorialCreateTableSuccess.png)

Please copy the table below to the sheet using range `G1:J3` which will be used in the last section.

| employee |  dept  | supervisor | salary |
| -------- | ------ | ---------- | ------ |
|  Jay     |   IT   |  Paul      | 100000 |
|  Rhonda  |  Engr  |  Mel       | 120000 |
|  Lee     |  Engr  |  Mel       | 140000 |

TODO:// Change the table according to the relational operators and add a screenshot for the final sheet.

### Formula and Query Table
This section will teach you how to write a formula and how to do sql queries in our application. 
Click on cell `E1` and type in "Average Salary". Click on cell `E2` and enter the below formula:

`=AVERAGE(D2:D5)`

Press enter and the formula will be evaluated with the value "110000" shown in cell `E2`.
Let's see how to use the SQL query. Click on cell `A7` and enter the below query:

`=SQL("SELECT employee FROM employeelist WHERE dept = 'Engr'")` 

This query will return two rows which are Rhonda and Lee. Enter the four formulas accordingly from the table below.

|     |         A        |         B        |
| --- | ---------------- | ---------------- |
| ... |        ...       |        ...       |
|  8  | `=INDEX(E4,0,1)` | `=INDEX(E4,0,2)` |
|  9  | `=INDEX(E4,1,0)` | `=INDEX(E4,1,1)` |

You should be able to get the same results as below.

### Load Table and Use Relational Operators
This last section will tell you how to load your created table and how to use the relational operators. We will use the previous two tables from above as examples. The original table(indexed at A1) represents the employee list from the past, and the modified table(indexed at G1) represents the current employee list. 

What can we do if want to see all the newly hired employees? We can accomplish this task by using the `DIFFERENCE` operator. Click on cell `E7` and enter the below operator:

`=DIFFERENCE(G1:J3, A1:D4)`

This value returned in cell `E7` is `[1*4]` which indicated that this is a table value with 1 row and 4 column. Next, type in the `Index` formula according to the below table:

|     | ... |         E        |         F        |         G        |         H        |
| --- | --- | ---------------- | ---------------- | ---------------- | ---------------- |
| ... | ... |        ...       |        ...       |        ...       |        ...       |
|  8  | ... | `=INDEX(E7,0,1)` | `=INDEX(E7,0,2)` | `=INDEX(E7,0,3)` | `=INDEX(E7,0,3)` |

The result shows the set difference of these two regions, which is, intuitively, the newly hired employees.
Now we want to see the see all the hired employees including both previous and current. To achieve this goal, we can use the `UNION` operator. Put the below formula into cell `A11`:

`=UNION(A1:A4, E7)`

You will see a table value with `[5*4]` shown in cell `A11`. If you want to check the result of the `UNION`, Type in the `INDEX` formula according to the below table:

|      |         A         |         B         |         C         |         D         |
| ---- | ----------------- | ----------------- | ----------------- | ----------------- |
|  ... |        ...        |        ...        |        ...        |        ...        |
|  12  | `=INDEX(A11,0,1)` | `=INDEX(A11,0,2)` | `=INDEX(A11,0,3)` | `=INDEX(A11,0,3)` |
|  13  | `=INDEX(A11,1,1)` | `=INDEX(A11,1,2)` | `=INDEX(A11,1,3)` | `=INDEX(A11,1,3)` |
|  14  | `=INDEX(A11,2,1)` | `=INDEX(A11,2,2)` | `=INDEX(A11,2,3)` | `=INDEX(A11,2,3)` |
|  15  | `=INDEX(A11,3,1)` | `=INDEX(A11,3,2)` | `=INDEX(A11,3,3)` | `=INDEX(A11,3,3)` |
|  16  | `=INDEX(A11,4,1)` | `=INDEX(A11,4,2)` | `=INDEX(A11,4,3)` | `=INDEX(A11,4,3)` |

You final sheet should be the same as below:

### End
By completing this tutorial, you are exposed to different functionalities that we provide in DataSpread. You can follow our [User Guide](Home) and explore more detailed functionalities.