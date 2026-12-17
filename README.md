# University Management Database System

A relational database project that models a complete university system, from requirement analysis and ERD design to a working SQL Server implementation with sample data and reporting queries.

Built as a first-year university database project using **SQL Server** and **SQL Server Management Studio (SSMS)**.

## What the system covers

The database manages the core parts of a university:

- Colleges and the departments they host
- Departments, their locations, and the instructor who manages each one
- Instructors, their rank and salary, their department, and their supervisor
- Students, their major, and the department they belong to
- Courses, their credits, and the department that offers them
- Course prerequisites
- Student enrollment in courses, with the grade for each course
- Instructor dependents, removed automatically with `ON DELETE CASCADE` when the instructor record is deleted

## Design process

1. **Requirement analysis and conceptual design** — identifying the entities, attributes, and relationships, then drawing the Entity Relationship Diagram (ERD).
2. **Logical design** — mapping the ERD into a relational schema, defining primary keys and foreign keys, and normalizing the tables to reduce redundancy and protect data integrity.
3. **Physical implementation** — writing the SQL in SSMS: creating the tables, inserting sample data, and running queries to retrieve and report on the data.

## Entity Relationship Diagram

![University database ERD](erd.jpeg)

Main entities: **College, Department, Instructor, Student, Course, Dependent**.

Key relationships:

- A college hosts many departments (1:N).
- A department offers many courses (1:N) and has many students belonging to it (1:N).
- Instructors work for one department, and one instructor manages a department with a manager start date.
- An instructor can supervise other instructors (self-referencing relationship).
- Students enroll in many courses and courses have many students (M:N), with the grade stored on the enrollment.
- A course can have prerequisites (self-referencing relationship).
- An instructor can have dependents; dependent is a weak entity identified by the instructor and the dependent name.

## Relational schema

![Relational schema mapping](10.png.png)

The implemented schema has 9 tables:

| Table | Purpose |
| --- | --- |
| `COLLEGE` | Colleges, with code, name, and dean |
| `DEPARTMENT` | Departments, their college, manager, and manager start date |
| `DEPT_LOCATIONS` | The multiple locations of each department |
| `INSTRUCTOR` | Instructors, rank, salary, department, and supervisor |
| `DEPENDENT` | Instructor dependents, with `ON DELETE CASCADE` |
| `STUDENT` | Students, major, and department |
| `COURSE` | Courses, credits, and offering department |
| `PREREQUISITE` | Course prerequisite pairs |
| `ENROLLMENT` | Student-course enrollment with grade |

Primary keys, foreign keys, `UNIQUE`, and `NOT NULL` constraints enforce referential integrity across the schema. Composite primary keys are used where the design needs them, for example in `DEPT_LOCATIONS`, `DEPENDENT`, `PREREQUISITE`, and `ENROLLMENT`.

## SQL implementation

### Creating the tables (DDL)

![CREATE TABLE statements in SSMS](frist%20image.jpeg)

### Inserting sample data (DML)

Sample data simulates a live university: departments such as Computer Engineering, Mechanical Engineering, Software Engineering, and Business Administration, with instructors, students, courses such as Database Systems and Operating Systems, prerequisites, enrollments, and grades.

![INSERT statements in SSMS](second%20image.jpeg)

### Queries (DQL)

The project includes reporting queries using `JOIN`, `LEFT JOIN`, `GROUP BY`, `COUNT`, `AVG`, `WHERE`, `LIKE`, and `ORDER BY`, for example:

- Student grades in every course
- Number of courses offered by each department
- Each instructor with their supervisor, using a self-join
- A full student transcript across college, department, course, and grade
- Students who failed a course
- Average instructor salary and instructor count per department
- The prerequisite chain between courses
- Dependents count per instructor, including instructors with none
- Pattern matching on student and course names with `LIKE`

![SELECT queries in SSMS](third%20image.jpeg)

### Query results

![Query result sets](num%204.jpeg)

## Tools

- SQL Server
- SQL Server Management Studio (SSMS)
- SQL (DDL, DML, DQL)
- ERD and relational schema design

## What I learned

- Turning business requirements into entities, attributes, and relationships
- Drawing an ERD with weak entities, multivalued attributes, and self-referencing relationships
- Mapping an ERD into normalized relational tables with the right primary and foreign keys
- Handling many-to-many relationships through junction tables such as `ENROLLMENT` and `PREREQUISITE`
- Writing SQL to create tables, insert data, and answer real questions with joins and aggregation
