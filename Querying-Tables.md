# SQL Querys
Once a user have created the [Tables], they can query the table using SQL via the `SQL` function.
The output of this function has the **Table** value type.

### Syntax

    SQL(query, [param1], ...)

The query and the params must be **String** values.
(We hope to support Number and other types of parameters in future releases.)
The query must be a single SQL SELECT statement, possibly containing `?`.
When `?` exists in the query, the query is treated like a SQL prepared statement,
where each `?` is substituted by the values param1, ... in order.
The number of parameters must match the number of `?` in the query.
Each parameter must evaluate to a single value; that is, it cannot refer to a range.

There can be at most 29 parameters.

### Example
Assume that the following table named *EmployeeList* has been created.

| Employee |  Dept  |
| -------- | ------ |
|  Jesse   |   IT   |
|  Mike    |  Sales |
|  Rhonda  |  Engr  |
|  Lee     |  Engr  |
|  Lanisha |  Engr  |

After entering the formula `=SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'")` into cell A1, it will display the value [3x2].
The displayed value indicates that the cell contains a **Table** value, within which there are
3 rows and 2 columns/attributes. In order to view the entries inside the table value, one must
use the function `INDEX`, as in the example below.

|       |    A    |    B    |
| ----- | ------- | ------- |
| **1** | `=SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'")` [3x2] |    |
| **2** | `=INDEX(A1,1,1)` Rhonda   | `=INDEX(A1,1,2)` Engr |
| **3** | `=INDEX(A1,2,1)` Lee      | `=INDEX(A1,2,2)` Engr |
| **4** | `=INDEX(A1,3,1)` Lanisha  | `=INDEX(A1,3,2)` Engr |

One can also call `SQL` on the result of these operations directly.

|       |    A    |
| ----- | ------- |
| **5** | `=INDEX(SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'"),2,1)` Lee |

It is also possible to use String values stored in other cells.

|       |    A    | B |
| ----- | ------- | - |
| **6** | SELECT * FROM EmployeeList WHERE Dept = ? | Engr | 
| **7** | `=SQL(A6, B6)` [3x2] | |
# Relational Operators
We have basic support of the following relational operators:
      `UNION`,
      `DIFFERENCE`,
      `INTERSECTION`,
      `CROSSPRODUCT`,
      `SELECT`,
      `PROJECT`, and
      `RENAME`.
The output of these functions has the **Table** value type.

## Union, Difference, Intersection, and Cross Product

The Union, Difference, Intersection, and Cross Product functions act like the set/relational operators of the same name.

### Syntax

    UNION(S1, S2)
    DIFFERENCE(S1, S2)
    INTERSECTION(S1, S2)
    CROSSPRODUCT(S1, S2)

Each of S1 and S2 must contain a **Table** value.
Instead of a Table value, one can use a (contiguous)
range of non-Table values instead; it would be treated as a Table.
Each row in the range is treated as a tuple.

For `UNION`, `DIFFERENCE`, and `INTERSECTION`, S1 and S2 must have
the same schema; that is, their sets of attributes must be identical,
otherwise it returns a `#VALUE!` error.
`CROSSPRODUCT` does not carry the same requirement.

### Example
Consider the following worksheet.

|       |    A    |    B    |    C    |    D    |
| ----- | ------- | ------- | ------- | ------- |
| **1** | Employee |  Dept  | Employee |  Dept  |
| **2** |  Jesse   |   IT   |  Mike    |  Sales |
| **3** |  Mike    |  Sales |  Lee     |  Engr  |
| **4** |  Rhonda  |  Engr  |  Lanisha |  Engr  |

After entering the formula `=UNION(A1:B4,C1:D4)` into cell A5, it will display the value [5x2].
The displayed value indicates that the cell contains a **Table** value, within which there are
5 rows and 2 columns/attributes. In order to view the entries inside the table value, one must
use the function `INDEX`, as in the example below.

|       |    A    |    B    |
| ----- | ------- | ------- |
| **5** | `=UNION(A1:B4,C1:D4)` [5x2] |    |
| **6** | `=INDEX(A5,1,1)` Jesse    | `=INDEX(A5,1,2)` IT |
| **7** | `=INDEX(A5,2,1)` Mike     | `=INDEX(A5,2,2)` Sales |
| **8** | `=INDEX(A5,3,1)` Rhonda   | `=INDEX(A5,3,2)` Engr |
| **9** | `=INDEX(A5,4,1)` Lee      | `=INDEX(A5,4,2)` Engr |
| **10** | `=INDEX(A5,5,1)` Lanisha | `=INDEX(A5,5,2)` Engr |

One can also call `INDEX` on the result of these operations directly.

|       |    A    |
| ----- | ------- |
| **11** | `=INDEX(UNION(A1:B4,C1:D4),4,1)` Lee |

[Tables]: [[Tables Management]]