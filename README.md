# Student-Database-Part-2

Bash script running SQL queries against the `students` PostgreSQL database, built for the **Learn SQL by Building a Student Database: Part 2** module from the freeCodeCamp Relational Databases curriculum.

## Repository Contents

| File | Description |
| :--- | :--- |
| `questionnaire.sh` | Bash script executing SQL queries (`SELECT`, `JOIN`, `GROUP BY`, `HAVING`, filtering, and ordering) via `psql`. |
| `students.sql` | PostgreSQL dump generated with `pg_dump` containing the schema and data for the `students` database. |
| `.gitattributes` | Enforces `LF` line endings for `.sh` scripts across platforms. |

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
2. Restore the `students` database from the SQL dump (make sure the freecodecamp role exists in PostgreSQL beforehand):

   ```bash
   psql -U postgres < students.sql
   ```
3. Make `questionnaire.sh` executable and run it:

   ```bash
   chmod +x questionnaire.sh
   ./questionnaire.sh
   ```
