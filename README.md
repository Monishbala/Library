# Library Management System using SQL

## Project Overview

**Project Title**: Library Management System  
**Level**: Intermediate  
**Database**: `library_db`

This project demonstrates the implementation of a Library Management System using SQL. It includes creating and managing tables, performing CRUD operations, and executing advanced SQL queries. The goal is to showcase skills in database design, manipulation, and querying.

## Objectives

1. **Set up the Library Management System Database**: Create and populate the database with tables for branches, employees, members, books, issued status, and return status.
2. **CRUD Operations**: Perform Create, Read, Update, and Delete operations on the data.
3. **CTAS (Create Table As Select)**: Utilize CTAS to create new tables based on query results.
4. **Advanced SQL Queries**: Develop complex queries to analyze and retrieve specific data.

## Project Structure

- **Database Creation**: Created a database named `library_db`.
- **Table Creation**: Created tables for branches, employees, members, books, issued status, and return status. Each table includes relevant columns and relationships.

```sql
CREATE DATABASE library_db;

Drop table if exists branch;
create table branch(
	branch_id varchar(10) primary key,
	manager_id varchar(10),
	branch_address varchar(55),
	contact_no varchar(10)
);



-- Create table "Employee"

Drop table if exists employees;
Create table employees(
	emp_id varchar(10) primary key,
	emp_name varchar(25),
	position varchar(15),
	salary int,
	branch_id varchar(25)
);


-- Create table "Members"

Drop table if exists members;
create table members(
	member_id varchar(20) primary key,
	member_name varchar(35),
	member_address varchar(75),
	reg_date Date
);



-- Create table "Books"
Drop table if exists books;
create table books(
	isbn varchar(20) primary key,
	book_title varchar(75),
	category varchar(10),
	rental_price float,
	status varchar(5),
	author varchar(35),
	publisher varchar(55)
);

alter table books
alter column category type varchar(20)



-- Create table "IssueStatus"
create table issued_status(
	issued_id varchar(10) primary key,
	issued_member_id varchar(10),-- FK
	issued_book_name varchar(75),
	issued_date Date,
	issued_book_isbn varchar(25),-- FK
	issued_emp_id varchar(10) --FK
	
);





-- Create table "ReturnStatus"
drop table if exists return_status;
create table return_status(
	return_id varchar(10) primary key,
	issued_id varchar(10),
	return_book_name varchar(75),
	return_date date,
	return_book_isbn varchar(20)
);

-- Foreign key
ALTER TABLE issued_status
add constraint fk_members
foreign key (issued_member_id)
references members(member_id);

ALTER TABLE issued_status
add constraint fk_books
foreign key (issued_book_isbn)
references books(isbn);


ALTER TABLE issued_status
add constraint fk_emp
foreign key (issued_emp_id)
references employees(emp_id);


ALTER TABLE employees
add constraint fk_branch
foreign key (branch_id)
references branch(branch_id);

ALTER TABLE return_status
add constraint fk_status
foreign key (issued_id)
references issued_status(issued_id);

```

### 2. CRUD Operations

- **Create**: Inserted sample records into the `books` table.
- **Read**: Retrieved and displayed data from various tables.
- **Update**: Updated records in the `employees` table.
- **Delete**: Removed records from the `members` table as needed.

**Task 1. Create a New Book Record**
-- "978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co.')"

```sql
insert into books (isbn,book_title,category, rental_price,status,author,publisher)
values ('978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co.');
SELECT * FROM books;
```
**Task 2: Update an Existing Member's Address**

```sql
update members
set member_address='125 Main st'
where member_id='C101'
```

**Task 3: Delete a Record from the Issued Status Table**
-- Objective: Delete the record with issued_id = 'IS121' from the issued_status table.

```sql
delete from issued_status
where issued_id='IS121'
```

**Task 4: Retrieve All Books Issued by a Specific Employee**
-- Objective: Select all books issued by the employee with emp_id = 'E101'.
```sql
select * from issued_status
where issued_emp_id = 'E101';
```


**Task 5: List Members Who Have Issued More Than One Book**
-- Objective: Use GROUP BY to find members who have issued more than one book.

```sql
select issued_emp_id,count(*) from issued_status
group by issued_emp_id
having count(*)>1;
```

### 3. CTAS (Create Table As Select)

- **Task 6: Create Summary Tables**: Used CTAS to generate new tables based on query results - each book and total book_issued_cnt**

```sql
create table books_counts
as
select b.book_title,b.isbn,count(i.issued_id) as no_of_issue from books as b inner join
issued_status as i on b.isbn=i.issued_book_isbn
group by b.isbn

select * from books_counts;
```


### 4. Data Analysis & Findings

The following SQL queries were used to address specific questions:

Task 7. **Retrieve All Books in a Specific Category**:

```sql
select * from books
where category ='Classic';
```

8. **Task 8: Find Total Rental Income by Category**:

```sql
select b.category,sum(rental_price) from books b
inner join issued_status as ist
on b.isbn = ist.issued_book_isbn
group by b.category
```

9. **List Members Who Registered in the Last 180 Days**:
```sql
select * from members
where reg_date >= CURRENT_DATE-INTERVAL '180 days';
```

10. **List Employees with Their Branch Manager's Name and their branch details**:

```sql
select e.emp_name as emp_name,es.emp_name as manager_name from employees e inner join
branch b on e.branch_id=b.branch_id 
inner join employees es on es.emp_id = b.manager_id;
```

Task 11. **Create a Table of Books with Rental Price Above a Certain Threshold**:
```sql
create table Expensive_price
as
select * from books where rental_price > 7;
```

Task 12: **Retrieve the List of Books Not Yet Returned**
```sql
SELECT * from issued_status  i left join
return_status r on i.issued_id = r.issued_id
where r.return_id is null;
```

## Advanced SQL Operations

**Task 13: Identify Members with Overdue Books**  
Write a query to identify members who have overdue books (assume a 30-day return period). Display the member's_id, member's name, book title, issue date, and days overdue.

```sql
select ist.issued_member_id,m.member_name,bk.book_title,ist.issued_date,rs.return_date,CURRENT_DATE - ist.issued_date as overdue_days from issued_status as ist join
members as m on ist.issued_member_id=m.member_id
inner join books bk on ist.issued_book_isbn=bk.isbn
left join return_status as rs on rs.issued_id=ist.issued_id
where rs.return_date is null and CURRENT_DATE - ist.issued_date > 30
order by 1;
```


**Task 14: Update Book Status on Return**  
Write a query to update the status of books in the books table to "Yes" when they are returned (based on entries in the return_status table).


```sql

create or replace procedure add_return_record(p_return_id varchar(10),p_issued_id varchar(10),p_book_quality varchar(15))
LANGUAGE plpgsql
as $$
declare 
	v_isbn varchar(20);
	v_book_name varchar(75);
begin
	--logic and code
	
	insert into return_status(return_id,issued_id,return_date,book_quality)
	values (p_return_id,p_issued_id,CURRENT_DATE,p_book_quality);

	select issued_book_isbn,issued_book_name into v_isbn,v_book_name from issued_status where issued_id=p_issued_id;

	update books
	set status='yes'
	where isbn = v_isbn;

	raise notice 'Thank You for returning the book: %',v_book_name;
	
end;
$$
-- Testing FUNCTION add_return_records

issued_id = IS135
ISBN = WHERE isbn = '978-0-307-58837-1'

SELECT * FROM books
WHERE isbn = '978-0-307-58837-1';

SELECT * FROM issued_status
WHERE issued_book_isbn = '978-0-307-58837-1';

SELECT * FROM return_status
WHERE issued_id = 'IS135';

-- calling function 
CALL add_return_records('RS138', 'IS135', 'Good');

-- calling function 
CALL add_return_records('RS148', 'IS140', 'Good');

```




**Task 15: Branch Performance Report**  
Create a query that generates a performance report for each branch, showing the number of books issued, the number of books returned, and the total revenue generated from book rentals.

```sql
create table  branch_reports
as
select b.branch_id,b.manager_id,count(ist.issued_id) as no_of_book_issued,count(rs.return_id) as no_of_book_return,sum(bk.rental_price) as total_revenue from issued_status as ist
inner join employees as e on ist.issued_emp_id=e.emp_id
join branch as b on e.branch_id=b.branch_id
left join return_status as rs on rs.issued_id=ist.issued_id
join books as bk on ist.issued_book_isbn=bk.isbn
group by 1,2;

select * from branch_reports;
```

**Task 16: CTAS: Create a Table of Active Members**  
Use the CREATE TABLE AS (CTAS) statement to create a new table active_members containing members who have issued at least one book in the last 2 months.

```sql
create table active_members
as
select * from members where member_id in(
select issued_member_id from issued_status where issued_date >= CURRENT_DATE -Interval '2 month');

select * from active_members;


```


**Task 17: Find Employees with the Most Book Issues Processed**  
Write a query to find the top 3 employees who have processed the most book issues. Display the employee name, number of books processed, and their branch.

```sql
select 
	e.emp_name,
	b.*,
	count(ist.issued_id) as no_of_book_issued
from issued_status as ist 
join employees as e 
on e.emp_id=ist.issued_emp_id
join 
branch as b
on e.branch_id = b.branch_id
group by 1,2

```

**Task 18: Identify Members Issuing High-Risk Books**  
Write a query to identify members who have issued books more than twice with the status "damaged" in the books table. Display the member name, book title, and the number of times they've issued damaged books. 

```sql
select m.member_name,bk.book_title,count(*) from members as m
join
issued_status as ist
on m.member_id=ist.issued_member_id
join books as bk
on bk.isbn = ist.issued_book_isbn
join return_status as rs
on rs.issued_id=ist.issued_id
where rs.book_quality='Damaged'
group by 1,2;
```


**Task 19: Stored Procedure**
Objective:
Create a stored procedure to manage the status of books in a library system.
Description:
Write a stored procedure that updates the status of a book in the library based on its issuance. The procedure should function as follows:
The stored procedure should take the book_id as an input parameter.
The procedure should first check if the book is available (status = 'yes').
If the book is available, it should be issued, and the status in the books table should be updated to 'no'.
If the book is not available (status = 'no'), the procedure should return an error message indicating that the book is currently not available.

```sql


create or replace procedure issue_book(p_issued_id varchar(10),p_issued_member_id varchar(10),p_issued_book_isbn varchar(25),p_issued_emp_id varchar(10))
language plpgsql
as $$

declare
	v_status varchar(5);
begin
--all the code
	select status into v_status from books where isbn = p_issued_book_isbn;

	if v_status='yes' then 
		insert into issued_status(issued_id,issued_member_id,issued_date,issued_book_isbn,issued_emp_id)
		values (p_issued_id,p_issued_member_id,CURRENT_DATE,p_issued_book_isbn,p_issued_emp_id);

		update books
		set status='yes'
		where isbn = p_issued_book_isbn;
		
		raise notice 'Book records added successfully for book isbn : %',p_issued_book_isbn;

	else
		raise notice 'Sorry to inform the book you have requested is not available book_isbn : %',p_issued_book_isbn;
	end if;
	
end;
$$


-- Testing The function
SELECT * FROM books;
-- "978-0-553-29698-2" -- yes
-- "978-0-375-41398-8" -- no
SELECT * FROM issued_status;

CALL issue_book('IS155', 'C108', '978-0-553-29698-2', 'E104');
CALL issue_book('IS156', 'C108', '978-0-375-41398-8', 'E104');

SELECT * FROM books
WHERE isbn = '978-0-375-41398-8'

```

## Reports

- **Database Schema**: Detailed table structures and relationships.
- **Data Analysis**: Insights into book categories, employee salaries, member registration trends, and issued books.
- **Summary Reports**: Aggregated data on high-demand books and employee performance.

## Conclusion

This project demonstrates the application of SQL skills in creating and managing a library management system. It includes database setup, data manipulation, and advanced querying, providing a solid foundation for data management and analysis.






