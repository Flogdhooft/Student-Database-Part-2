# Student-Database-Part-2

Bash script running SQL queries against the `students` PostgreSQL database, built for the **Learn SQL by Building a Student Database: Part 2** module from the freeCodeCamp Relational Databases curriculum.

## Repository Contents

| File | Description |
| :--- | :--- |
| `student_info.sh` | Bash script executing SQL queries (`SELECT`, `JOIN`, `GROUP BY`, `HAVING`, filtering, and ordering) via `psql`. |
| `students.sql` | PostgreSQL dump generated with `pg_dump` containing the schema and data for the `students` database. |
| `.gitattributes` | Enforces `LF` line endings for `.sh` scripts across platforms. |

## Database Structure Example

```
students=> \d students
                                          Table "public.students"
   Column   |         Type          | Collation | Nullable |                   Default
------------+-----------------------+-----------+----------+-----------------------------------------------
 student_id | integer               |           | not null | nextval('students_student_id_seq'::regclass)
 first_name | character varying(50) |           | not null |
 last_name  | character varying(50) |           | not null |
 major_id   | integer               |           |          |
 gpa        | numeric(2,1)          |           |          |
Indexes:
    "students_pkey" PRIMARY KEY, btree (student_id)
Foreign-key constraints:
    "students_major_id_fkey" FOREIGN KEY (major_id) REFERENCES majors(major_id)
```

## Prerequisites

- **PostgreSQL** (`psql` and `pg_dump`) installed and running.
- A **Bash** environment (Linux, macOS, WSL, or Git Bash on Windows).
- **Git** installed to clone the repository.

## Installation & Usage

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/Flogdhooft/Student-Database-Part-2.git
   cd Student-Database-Part-2
   ```

2. Restore the `students` database from the SQL dump (make sure the `freecodecamp` role exists in PostgreSQL):

   ```bash
   psql -U postgres < students.sql
   ```

3. Make `student_info.sh` executable and run it:

   ```bash
   chmod +x student_info.sh
   ./student_info.sh
   ```
