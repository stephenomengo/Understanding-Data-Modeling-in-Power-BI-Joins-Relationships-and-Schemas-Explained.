# Understanding-Data-Modeling-in-Power-BI-Joins-Relationships-and-Schemas-Explained.
Data modeling is a critical step in building effective Power BI reports. It shows how data is structured, connected, and used to generate understanding. A well-designed model improves performance and ensures accuracy, while a poor one can lead to slow dashboards and incorrect results.
This article explains data modeling in *Power BI*, covering *SQL* *joins*, *relationships*, *schemas*, and how to implement each step in practice.

# Data Modeling 
Data modeling is the process of organizing data into tables and showing how those tables relate to one another. This happens after data is *imported and transformed*.
Purpose of data modelling: 
1. Efficient calculations
2. Structure of data 
3. improve efficiency and clarity

# SQL joins
What are *joins*? They are used to combine rows from two or more tables based on a related column.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/n7mledi4x857duznz7uk.webp)

# 1. Inner join
Returns only matching rows from both tables.
# 2. LEFT JOIN (LEFT OUTER)
Returns all rows from the left table and matching rows from the right.
# 3. RIGHT JOIN (RIGHT OUTER)
Returns all rows from the right table and matching rows from the left.
# 4. FULL OUTER JOIN
Returns all rows from both tables.
# 5. LEFT ANTI JOIN
Returns rows from the left table with no match in the right.
# 6. RIGHT ANTI JOIN
Returns rows from the right table with no match in the left.

*How to Create Joins in Power BI*
.Open Power BI Desktop
.Click Transform Data
.Select a table
.Click Merge Queries
.Select the second table
.Choose a matching column
*Select join type*:
.Inner
.Left Outer
.Right Outer
.Full Outer
.Left Anti
.Right Anti
*Click OK*
.Expand merged columns

# Relationships in Power BI

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/akd8ncy8gsgx1zlntb8s.png)

Type of relationships:
1. One-to-Many (1) -Most common type.
2. Many-to-Many (M) -Both tables contain duplicate values.
3. One-to-One (1:1) -Each record matches exactly one record in another table.

# Creating relationships in Power BI
.Go to Home → Manage Relationships
.Click New
.Select tables and columns
.Set cardinality and filter direction
.Click OK

# Conclusion 
Data modeling in Power BI is the foundation of effective reporting. Understanding joins, relationships, and schemas allows you to build models that are both efficient and reliable.
