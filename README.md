<a name="readme-top"></a>

# 

Module 2 Assignment: DDL Queries and Relational Algebra Expressions
Due: Tue Jan 20, 2026 11:59pmDue: Tue Jan 20, 2026 11:59pm
Ungraded, 100 Possible Points100 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed
📜 Purpose

Implement DDL Queries

Write Relational Algebra Expression
🏆 Goals

    Understand and Practice DDL Implementation
    Understand and Practice Relational Algebra Expression

📋 Requirements

Question 1 (Use DDL Query) (70 points): 

Extend the existing book database to add the assignment table. To create the table, use the ER diagram that you created as part of the previous assignment. 

You will have to create at least an assignment table and a submission table. You may need additional tables based on your ER diagram. 

Use the following domain types:

Assignment Table

assignment id (int), assignment title - string , due date - date time , assignment description - string , Maximum possible points - decimal, and submission type - string. Add appropriate column to add an assignment to a section using the proper foreign key. Use correct update and delete rules. 

Submission Table

 Received grade: decimal, submission date: date time, submission id (PK) int. Add columns to connect submissions with a student, assignment using the appropriate foreign key. Use correct update and delete rules. 

Add the following constraints. 

    The assignment title cannot be empty.
    The assignment title cannot have more than 200 characters. 
    The assignment description cannot be empty
    Maximum possible points are between 0 to 200. 
    Submission type can be "File Submission"  or "Text Entry"
    Received grade can only be positive, no negative grading.

 

Question 2 (30 points)

Express the following queries in terms of relational algebra expression. You don't need to use any tool. You can write the relational algebra expression on a paper. Take a screenshot and submit it. 

    List name of all the instructors who teaches in department "physics".
    List title all the courses in "Computer Science" department whose credit hours are less than 4. 
    For the extended database with assignments and submissions, write a relational algebra expression to find name of all students who submitted the assignment with assignment title "Module 2 Assignment: DML Queries and Relational Algebra Expressions" late. 

📌 Additional Instructions 
Submissions:

        assignment2_q1.sql that contains your DDL queries to complete question 1. 
        assignment2_q2.pdf/docx/png/.... that contains relational algebra expression.


<p align="right"><a href="#readme-top">back to top</a></p>
