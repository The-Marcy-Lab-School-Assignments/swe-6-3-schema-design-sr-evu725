# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
The table repeats patron and book information across multiple rows, causing redundancy. To fix this, patrons' information should be stored in a separate table with `patron_id`, `name`, and `email`. Book information should be stored in a separate table with `book_id`, `book_title`, and `author_name`. Since the genres column contains multiple values in a single field, it should be moved into a separate table where each book can have multiple rows, each containing a single genre. Finally, a checkout table should store `checkout_id`, `patron_id`, and `book_id` to represent each checkout transaction.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**
A one-to-many relationship is used when one record in one table is associated with many rows in another table. For example, one teacher can teach many classes, but each class is taught by only one teacher. This can be represented by adding a foreign key in the Classes table that references the primary key in the Teachers table.

A many-to-many relationship is used when multiple records in the parent table are related to multiple records in another table. For example, students can take many classes, and each class can have many students. This can be represented by using an association table where the Enrollment table contains foreign keys that link both the Students and Classes tables.
---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity ensures that relationships between tables remain consistent by requiring foreign key values to match existing rows in another table. PostgreSQL enforces this using foreign key constraints, which prevent inserting or updating a foreign key value unless the referenced row exists. This means a referenced table must be created before any table that depends on it so that foreign keys can be validated. When dropping tables, any table that depends on another must be removed first to avoid foreign key constraint errors. Referential integrity determines the order in which tables must be created and dropped.
---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
The `UNIQUE (col1, col2)` constraint makes sure that there cannot be duplicate rows that have the same col1 and col2. This prevents duplicate relationships, such as the same two records being linked multiple times in separate rows. Making each column individually `UNIQUE` would not work because it would prevent one record from being associated with multiple records.
---
