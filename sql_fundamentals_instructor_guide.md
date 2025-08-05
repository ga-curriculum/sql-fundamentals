# SQL Fundamentals — Instructor Guide

**Session Time:** 60 min

---

## **Quick-Start Instructor Overview**

**What This Session is About:**\
A hands-on, real-world introduction to SQL using a recipe database. You'll seed tables, practice CRUD operations, master filtering, and understand how PostgreSQL enforces data integrity through constraints.

**Core Objectives:**

- Insert seed data into tables while maintaining referential integrity
- Execute and explain basic CRUD operations in PostgreSQL
- Use advanced filtering with WHERE and operators
- Apply data type constraints and validation rules

**Must-Hit Topics:**

- Seeding the Recipe Database
- CRUD Operations
- Filtering and Querying Data
- Data Type Constraints & Validation

---

## **Seeding the Recipe Database**

**Key Talking Points:**

- Seeding means populating tables with sample data—order matters due to foreign key dependencies.
- Users must come first; profiles, categories, then recipes follow the dependency chain.
- Demo inserts, resets, and quick checks for each table (users, profiles, categories, recipes).

**Demo/Show (if any):**

- Show the insertion of users, then dependent tables in correct order.
- Run `SELECT COUNT(*)` after each insert to confirm.

**Why It Matters:**\
Seeding creates a working dataset for practicing SQL, and teaches the importance of referential integrity in relational databases.

**Pro Tip:**\
If inserts fail, check for missing foreign keys or sequence mismatches.

---

## **CRUD Operations**

**Key Talking Points:**

- CRUD = Create, Read, Update, Delete: the four basic database interactions.
- "Create" with INSERT, "Read" with SELECT, "Update" with UPDATE, "Delete" with DELETE.
- Always verify results—demo simple SELECT or COUNT after every change.

**Demo/Show (if any):**

- Add a user and related records, then remove them to show all four operations.
- Show verification queries for each step.

**Why It Matters:**\
CRUD skills are the foundation of working with any database—every application relies on these operations.

**Common Pitfall:**\
Cascading deletes: removing a parent can wipe out related records; always double-check what will be deleted.

---

## **Filtering and Querying Data**

**Key Talking Points:**

- Filtering with WHERE narrows results; use comparison operators (=, <, >), LIKE, BETWEEN, IN, NULL, AND, OR, NOT.
- Pattern matching (LIKE/ILIKE) finds partial matches; BETWEEN & IN for ranges/lists; combining logic for complex queries.
- LIMIT and OFFSET control result pagination.

**Demo/Show (if any):**

- Live demo: find all easy recipes, recipes over 30 minutes, users with "chef" in name, etc.
- Show combining filters and using LIMIT/OFFSET.

**Why It Matters:**\
Real-world analysis and application features require precise, flexible querying. Filtering lets you extract exactly what you need.

**Pro Tip:**\
Use `ORDER BY` with LIMIT/OFFSET to make pagination predictable.

---

## **Data Type Constraints and Validation**

**Key Talking Points:**

- Constraints protect data: Primary Key (uniqueness), Foreign Key (relationships), UNIQUE, CHECK, NOT NULL.
- Demos: Try to break constraints and see PostgreSQL block bad data.
- Data type enforcement—Postgres rejects invalid types and formats.

**Demo/Show (if any):**

- Attempt to insert duplicates or invalid foreign keys—watch errors.
- Show queries to inspect constraints (`information_schema`).

**Why It Matters:**\
Constraints are guardrails that prevent data corruption and enforce business rules automatically.

**Common Pitfall:**\
Confusing validation errors for syntax issues—carefully read error messages; they often point to the problem column or constraint.

---

## **Summary**

**Recap:**

- Seeding and respecting table order is step one for working in relational databases.
- CRUD is the backbone of all data operations.
- Mastering filters and constraints lets you extract, protect, and control your data.

**Next Steps:**\
Point learners to the README for async practice, deep dives, and real-world projects.
