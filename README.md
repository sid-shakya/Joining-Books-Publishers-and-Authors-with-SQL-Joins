# Joining Books, Publishers, and Authors with SQL Joins

## Objective
This project combines data from several related tables in an Oracle database to answer questions about books, the publishers who print them, and their authors. I wrote joins three ways: with WHERE, with USING, and with ON. I then added conditions, arithmetic such as price discounts and profit, and special operators such as BETWEEN, IN, and LIKE. Joining tables is how a database answers questions that span more than one table, so it is one of the most common skills in working with data.

## Skills Learned
- Joining two tables with a WHERE clause that matches keys
- Using JOIN with USING when the join columns share a name
- Using JOIN with ON when the join columns have different names
- Combining conditions with AND and OR and grouping them with parentheses
- Using arithmetic in a query, such as discounts and profit calculations
- Using special operators such as BETWEEN, IN, and LIKE
- Joining four tables and choosing between inner and LEFT joins

## Tools Used
- Oracle Live SQL, named in the assignment (my screenshots were taken in Oracle FreeSQL at freesql.com)
- Generative AI, named in the assignment as ChatGPT (my reflection says I used Claude)
- Microsoft Word, named in the assignment for the solutions document

## Steps

### Part 1: Joining Two Tables with WHERE
I joined the BOOKS and PUBLISHER tables by matching the publisher ID in both tables. The query returns each book title with its publisher's name. The second screenshot shows the sysdate check.

![Ref 1: Query joining the BOOKS and PUBLISHER tables with WHERE, showing book titles and publisher names in the results.](images/ref1.png)
*Ref 1: Query joining the BOOKS and PUBLISHER tables with WHERE, showing book titles and publisher names in the results.*

![Ref 2: Sysdate check run after the WHERE join query.](images/ref2.png)
*Ref 2: Sysdate check run after the WHERE join query.*

### Part 2: Repeating the Join with USING
I repeated the same join with JOIN and USING. Because the publisher ID column has the same name in both tables, USING lists it once. The results match Part 1.

![Ref 3: Query joining BOOKS and PUBLISHER with JOIN and USING, showing book titles and publisher names in the results.](images/ref3.png)
*Ref 3: Query joining BOOKS and PUBLISHER with JOIN and USING, showing book titles and publisher names in the results.*

![Ref 4: Sysdate check run after the JOIN and USING query.](images/ref4.png)
*Ref 4: Sysdate check run after the JOIN and USING query.*

### Part 3: Repeating the Join with ON
This query joins the BOOKAUTHOR and AUTHOR tables with JOIN and ON, and then matches each author's last name to the author ID. Before the join, I ran ALTER TABLE to rename the BOOKAUTHOR column AUTHORID to AID. I used DESCRIBE to show the structure of both the AUTHOR and BOOKAUTHOR tables.

![Ref 5: Commands to rename a BOOKAUTHOR column and describe the AUTHOR and BOOKAUTHOR tables, followed by a JOIN with ON that shows author last names, author IDs, and ISBNs.](images/ref5.png)
*Ref 5: Commands to rename a BOOKAUTHOR column and describe the AUTHOR and BOOKAUTHOR tables, followed by a JOIN with ON that shows author last names, author IDs, and ISBNs.*

![Ref 6: DESCRIBE output for the BOOKAUTHOR table, followed by the sysdate check.](images/ref6.png)
*Ref 6: DESCRIBE output for the BOOKAUTHOR table, followed by the sysdate check.*

### Part 4: Adding Arithmetic and a Special Operator
This query returns each book that costs between 20 and 40, along with its publisher. I used BETWEEN for the price range. I also calculated a Black Friday price equal to 75 percent of the cost, which is a 25 percent discount.

![Ref 7: Query returning books priced between 20 and 40 with their publisher names and a Black Friday price calculated as 75 percent of the cost.](images/ref7.png)
*Ref 7: Query returning books priced between 20 and 40 with their publisher names and a Black Friday price calculated as 75 percent of the cost.*

![Ref 8: Sysdate check run after the BETWEEN query.](images/ref8.png)
*Ref 8: Sysdate check run after the BETWEEN query.*

### Part 5: Multiple Conditions with USING
This query joins BOOKS and PUBLISHER with USING. It returns the title, publisher name, and cost of books where the cost minus 5 is greater than 15, which means the cost is above 20. Of those, it keeps only books from two chosen publishers, or books that cost more than 30. AND and OR combine the conditions, and parentheses control which conditions are grouped together.

![Ref 9: Query using JOIN with USING and conditions combined with AND, OR, IN, and arithmetic, showing title, publisher, and cost in the results.](images/ref9.png)
*Ref 9: Query using JOIN with USING and conditions combined with AND, OR, IN, and arithmetic, showing title, publisher, and cost in the results.*

![Ref 10: Sysdate check run after the USING query with multiple conditions.](images/ref10.png)
*Ref 10: Sysdate check run after the USING query with multiple conditions.*

### Part 6: Joining Multiple Tables
This query uses JOIN with ON to connect four tables: BOOKS, PUBLISHER, BOOKAUTHOR, and AUTHOR. It returns each book's title, publisher name, author last name, cost, and Black Friday price for books priced between 20 and 40. The assignment asks for three tables here, so this query joins one more table than required.

![Ref 11: Query joining four tables with JOIN and ON, returning title, publisher, author last name, cost, and Black Friday price for books priced between 20 and 40.](images/ref11.png)
*Ref 11: Query joining four tables with JOIN and ON, returning title, publisher, author last name, cost, and Black Friday price for books priced between 20 and 40.*

![Ref 12: Sysdate check run after the multi-table join query.](images/ref12.png)
*Ref 12: Sysdate check run after the multi-table join query.*

### Part 7: Four-Table Join with LEFT JOIN
This query joins BOOKS, PUBLISHER, BOOKAUTHOR, and AUTHOR. It uses LEFT JOIN for the author tables, so books without a matching author are kept. It calculates profit as the retail price minus the cost, shows only books where that profit is above 10, and keeps only titles that contain the word DATABASE, using LIKE. The results show three books with a profit of 24.55 each.

![Ref 13: Query joining four tables with JOIN and LEFT JOIN, calculating profit as retail price minus cost and filtering titles with LIKE, showing three results.](images/ref13.png)
*Ref 13: Query joining four tables with JOIN and LEFT JOIN, calculating profit as retail price minus cost and filtering titles with LIKE, showing three results.*

![Ref 14: Sysdate check run after the four-table LEFT JOIN query.](images/ref14.png)
*Ref 14: Sysdate check run after the four-table LEFT JOIN query.*

### Part 8: Reflection on Using AI
I did not use AI for the first three problems. I solved them with class slides and notes. I started using Claude for problems 4 through 7, when I ran into errors and needed examples. It was most useful for errors and examples. It was sometimes misleading when it gave examples that were too complicated or used commands we had not learned in class. I trusted AI-generated SQL only after I understood what it did, matched it to class material, and ran it in FreeSQL. I rejected code that used material we had not covered. I would keep using AI the same way, and only when I needed help finding errors or examples.
