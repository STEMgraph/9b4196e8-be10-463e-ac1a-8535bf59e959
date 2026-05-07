<!---
{
  "id": "a3f72c1e-d84b-4e9a-b61f-2d0c95e3f117",
  "depends_on": [],
  "author": "Stephan Bökelmann",
  "first_used": "2026-05-07",
  "keywords": ["database", "normalization", "1NF", "2NF", "3NF", "SQL", "relational model", "functional dependency"],
  "license":"
Copyright 2026 Stephan Bökelmann

Licensed under the Apache License, Version 2.0 (the \"License\");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
"
}
--->

# Database Normalization Using a Pharmacy Order List

> In this exercise you will learn how to transform an unnormalized table from a pharmacy step by step into First, Second, and Third Normal Form. Each step is explained in detail and reinforced through fill-in-the-blank tasks.

## Introduction

When data is stored in a relational database without careful design, several problems arise: information is duplicated across rows, updates must be made in multiple places, and deleting one record can accidentally destroy unrelated information. These problems are called **anomalies**.

**Normalization** is a systematic process for structuring tables so that:

- **Redundancy** is minimized (no unnecessary repetition of data),
- **Anomalies** during insertion, update, and deletion are avoided,
- **Functional dependencies** are represented cleanly and completely.

The three most important normal forms are:

- **1NF (First Normal Form)**: All attribute values are atomic — no sets, lists, or repeating groups in a single cell.
- **2NF (Second Normal Form)**: 1NF is satisfied, and every non-key attribute is **fully functionally dependent** on the entire primary key.
- **3NF (Third Normal Form)**: 2NF is satisfied, and no non-key attribute is **transitively dependent** on the primary key.

A **functional dependency** `A → B` means: the value of `A` uniquely determines the value of `B`. The **primary key** is the attribute (or combination of attributes) that uniquely identifies a row.

### Further Readings and Other Sources

* Elmasri & Navathe: *Fundamentals of Database Systems*, Chapters 14–15
* [Wikipedia: Database normalization](https://en.wikipedia.org/wiki/Database_normalization)
* YouTube: Search for "Database Normalization 1NF 2NF 3NF" for video walkthroughs

---

## Starting Point: Pharmacy Order List (Unnormalized)

A pharmacy tracks orders, suppliers, and medications in a single flat table:

**Table: `orders`**

| order_id | customer_name | customer_address        | medications                          | supplier_id | supplier_name | supplier_city | price_per_unit  |
|----------|---------------|-------------------------|--------------------------------------|-------------|---------------|---------------|-----------------|
| 1001     | Miller, A.    | 5 Main St, Berlin       | Ibuprofen 400mg, Paracetamol 500mg   | S01         | PharmaGross   | Hamburg       | 2.50, 1.80      |
| 1002     | Smith, B.     | 12 Garden Rd, Munich    | Amoxicillin 500mg                    | S02         | MedDirect     | Frankfurt     | 8.90            |
| 1003     | Miller, A.    | 5 Main St, Berlin       | Ibuprofen 400mg                      | S01         | PharmaGross   | Hamburg       | 2.50            |
| 1004     | Weber, C.     | 3 Castle Ave, Cologne   | Paracetamol 500mg, Aspirin 100mg     | S02         | MedDirect     | Frankfurt     | 1.80, 0.95      |

This table has several structural problems that we will fix step by step.

---

## Step 1: Analyzing the Problems

Before normalizing, we identify the issues:

1. **Multi-valued attributes**: The columns `medications` and `price_per_unit` each contain multiple values in a single cell (e.g., `"Ibuprofen 400mg, Paracetamol 500mg"`).
2. **Redundancy**: The address of Miller, A. and the data for PharmaGross repeat across multiple rows.
3. **Supplier city does not depend on the order**: `supplier_city` is determined solely by `supplier_id`, not by `order_id`.

---

## Step 2: First Normal Form (1NF)

### Explanation

A table is in **First Normal Form (1NF)** if:

1. All attribute values are **atomic** — each cell holds exactly one value.
2. There are no repeating groups.
3. Each row is uniquely identifiable by a primary key.

In our starting table, `medications` and `price_per_unit` are not atomic: one cell holds multiple medications and multiple prices. This violates 1NF.

### Solution: Split Multi-Valued Rows

Each medication in an order gets its own row. The primary key is now the combination `(order_id, medication)`.

**Table: `orders_1nf`**

| order_id | customer_name | customer_address        | medication         | supplier_id | supplier_name | supplier_city | price_per_unit |
|----------|---------------|-------------------------|--------------------|-------------|---------------|---------------|----------------|
| 1001     | Miller, A.    | 5 Main St, Berlin       | Ibuprofen 400mg    | S01         | PharmaGross   | Hamburg       | 2.50           |
| 1001     | Miller, A.    | 5 Main St, Berlin       | Paracetamol 500mg  | S01         | PharmaGross   | Hamburg       | 1.80           |
| 1002     | Smith, B.     | 12 Garden Rd, Munich    | Amoxicillin 500mg  | S02         | MedDirect     | Frankfurt     | 8.90           |
| 1003     | Miller, A.    | 5 Main St, Berlin       | Ibuprofen 400mg    | S01         | PharmaGross   | Hamburg       | 2.50           |
| 1004     | Weber, C.     | 3 Castle Ave, Cologne   | Paracetamol 500mg  | S02         | MedDirect     | Frankfurt     | 1.80           |
| 1004     | Weber, C.     | 3 Castle Ave, Cologne   | Aspirin 100mg      | S02         | MedDirect     | Frankfurt     | 0.95           |

The composite primary key is now `(order_id, medication)`.

---

### Fill-in-the-Blank: 1NF

Complete the gaps:

> First Normal Form requires that all attribute values are **\_\_\_\_\_\_\_\_\_\_**. In our original table, the columns `medications` and `price_per_unit` violated this rule because they each held **\_\_\_\_\_\_\_\_\_\_** values in a single cell. To satisfy 1NF, we split each medication entry into its own **\_\_\_\_\_\_\_\_\_\_**. The new composite primary key consists of the columns `\_\_\_\_\_\_\_\_\_\_` and `\_\_\_\_\_\_\_\_\_\_`.

<details>
<summary>Click to reveal answer</summary>

> First Normal Form requires that all attribute values are **atomic**. In our original table, the columns `medications` and `price_per_unit` violated this rule because they each held **multiple** values in a single cell. To satisfy 1NF, we split each medication entry into its own **row**. The new composite primary key consists of the columns `order_id` and `medication`.

</details>

---

## Step 3: Second Normal Form (2NF)

### Explanation

A table is in **Second Normal Form (2NF)** if:

1. It is already in 1NF.
2. Every non-key attribute is **fully functionally dependent** on the entire primary key — not just part of it.

2NF is only relevant when the primary key is **composite** (made up of multiple columns).

In `orders_1nf`, the primary key is `(order_id, medication)`. Let us check which attributes depend on the full key:

| Attribute         | Depends on                        | Problem?                     |
|-------------------|-----------------------------------|------------------------------|
| `customer_name`   | only `order_id`                   | **Partial dependency!**      |
| `customer_address`| only `order_id`                   | **Partial dependency!**      |
| `supplier_id`     | only `order_id`                   | **Partial dependency!**      |
| `supplier_name`   | only `supplier_id`                | **Partial dependency!**      |
| `supplier_city`   | only `supplier_id`                | **Partial dependency!**      |
| `price_per_unit`  | only `medication`                 | **Partial dependency!**      |

Not a single non-key attribute depends on the *full* key `(order_id, medication)` — a clear violation of 2NF.

### Solution: Split into Four Tables

We separate data according to what it actually depends on:

**Table: `order_headers`** (Primary key: `order_id`)

| order_id | customer_name | customer_address        | supplier_id |
|----------|---------------|-------------------------|-------------|
| 1001     | Miller, A.    | 5 Main St, Berlin       | S01         |
| 1002     | Smith, B.     | 12 Garden Rd, Munich    | S02         |
| 1003     | Miller, A.    | 5 Main St, Berlin       | S01         |
| 1004     | Weber, C.     | 3 Castle Ave, Cologne   | S02         |

**Table: `order_lines`** (Primary key: `(order_id, medication)`)

| order_id | medication         |
|----------|--------------------|
| 1001     | Ibuprofen 400mg    |
| 1001     | Paracetamol 500mg  |
| 1002     | Amoxicillin 500mg  |
| 1003     | Ibuprofen 400mg    |
| 1004     | Paracetamol 500mg  |
| 1004     | Aspirin 100mg      |

**Table: `medications`** (Primary key: `medication`)

| medication         | price_per_unit |
|--------------------|----------------|
| Ibuprofen 400mg    | 2.50           |
| Paracetamol 500mg  | 1.80           |
| Amoxicillin 500mg  | 8.90           |
| Aspirin 100mg      | 0.95           |

**Table: `suppliers`** (Primary key: `supplier_id`)

| supplier_id | supplier_name | supplier_city |
|-------------|---------------|---------------|
| S01         | PharmaGross   | Hamburg       |
| S02         | MedDirect     | Frankfurt     |

---

### Fill-in-the-Blank: 2NF

Complete the gaps:

> Second Normal Form is only relevant when the primary key is **\_\_\_\_\_\_\_\_\_\_**. It requires that every non-key attribute is fully functionally dependent on the **\_\_\_\_\_\_\_\_\_\_** primary key. A dependency on only **\_\_\_\_\_\_\_\_\_\_** of the key is called a **partial dependency**. In our example, `price_per_unit` depended only on the attribute `\_\_\_\_\_\_\_\_\_\_`, not on the full key `(order_id, medication)`. To fix this, we split the table into **\_\_\_\_** separate tables.

<details>
<summary>Click to reveal answer</summary>

> Second Normal Form is only relevant when the primary key is **composite**. It requires that every non-key attribute is fully functionally dependent on the **entire** primary key. A dependency on only **part** of the key is called a **partial dependency**. In our example, `price_per_unit` depended only on the attribute `medication`, not on the full key `(order_id, medication)`. To fix this, we split the table into **four** separate tables.

</details>

---

## Step 4: Third Normal Form (3NF)

### Explanation

A table is in **Third Normal Form (3NF)** if:

1. It is already in 2NF.
2. No non-key attribute is **transitively dependent** on the primary key.

A **transitive dependency** exists when:

```
Primary Key → Attribute A → Attribute B
```

This means `B` does not depend directly on the primary key, but indirectly through `A`.

Let us inspect `order_headers` (primary key: `order_id`):

- `order_id → supplier_id` (direct — fine)
- `order_id → customer_name` (direct — fine so far)
- `order_id → customer_address` ... but if the same customer places multiple orders (like Miller, A. in orders 1001 and 1003), `customer_address` is repeated. The address actually depends on the **customer**, not the order:

```
order_id → customer_name → customer_address
```

This is a transitive dependency and violates 3NF.

> Note: `supplier_name` and `supplier_city` are no longer in `order_headers` — we already moved them to `suppliers` in Step 3. That table is already in 3NF: both attributes depend directly on `supplier_id`.

### Solution: Extract a Customers Table

**Table: `customers`** (Primary key: `customer_id`)

| customer_id | customer_name | customer_address        |
|-------------|---------------|-------------------------|
| C01         | Miller, A.    | 5 Main St, Berlin       |
| C02         | Smith, B.     | 12 Garden Rd, Munich    |
| C03         | Weber, C.     | 3 Castle Ave, Cologne   |

**Table: `order_headers`** (Primary key: `order_id`, updated)

| order_id | customer_id | supplier_id |
|----------|-------------|-------------|
| 1001     | C01         | S01         |
| 1002     | C02         | S02         |
| 1003     | C01         | S01         |
| 1004     | C03         | S02         |

Now all tables are in 3NF: no non-key attribute is transitively dependent on any primary key.

---

### Fill-in-the-Blank: 3NF

Complete the gaps:

> Third Normal Form prohibits **transitive dependencies**. A transitive dependency exists when a non-key attribute does not depend directly on the **\_\_\_\_\_\_\_\_\_\_**, but instead depends on another **\_\_\_\_\_\_\_\_\_\_** attribute. In our example, `customer_address` did not depend directly on `order_id`, but went through the intermediate attribute `\_\_\_\_\_\_\_\_\_\_`. The solution was to introduce a new table called `\_\_\_\_\_\_\_\_\_\_` and store only a **\_\_\_\_\_\_\_\_\_\_** to that table in `order_headers`.

<details>
<summary>Click to reveal answer</summary>

> Third Normal Form prohibits **transitive dependencies**. A transitive dependency exists when a non-key attribute does not depend directly on the **primary key**, but instead depends on another **non-key** attribute. In our example, `customer_address` did not depend directly on `order_id`, but went through the intermediate attribute `customer_name`. The solution was to introduce a new table called `customers` and store only a **foreign key** to that table in `order_headers`.

</details>

---

## Final Result: Fully Normalized Schema (3NF)

After normalization, the schema consists of five tables:

```
customers     (customer_id PK, customer_name, customer_address)
suppliers     (supplier_id PK, supplier_name, supplier_city)
order_headers (order_id PK, customer_id FK, supplier_id FK)
order_lines   (order_id FK, medication FK)   ← composite PK
medications   (medication PK, price_per_unit)
```

Each table has exactly one clearly defined responsibility. Changing a customer's address or a supplier's city requires an update in **one place only**.

---

## Questions

**1. What is the difference between a partial dependency and a transitive dependency?**

<details>
<summary>Click to reveal answer</summary>

A **partial dependency** occurs when a non-key attribute depends on only *part* of a composite primary key (violates 2NF). A **transitive dependency** occurs when a non-key attribute depends on another non-key attribute rather than directly on the primary key (violates 3NF).

</details>

**2. Why is 2NF only relevant when the primary key is composite?**

<details>
<summary>Click to reveal answer</summary>

With a single-column primary key there is no concept of a "part" of the key. A non-key attribute either depends on the key or it does not — partial dependency requires at least two key columns to make sense.

</details>

**3. What anomaly would occur if we kept `supplier_city` inside `order_headers`?**

<details>
<summary>Click to reveal answer</summary>

An **update anomaly**: if supplier PharmaGross moves from Hamburg to Kiel, `supplier_city` would need to be updated in every row where `supplier_id = S01`. Missing even one row leaves the database in an inconsistent state.

</details>

**4. What is a foreign key, and what role does it play after normalization?**

<details>
<summary>Click to reveal answer</summary>

A **foreign key** is an attribute in one table that references the primary key of another table. It enforces **referential integrity**: a row can only reference values that actually exist in the referenced table. After normalization, foreign keys replace the redundant repetition of data that was moved into separate tables.

</details>

**5. Is a fully normalized schema always the best choice for a production database?**

<details>
<summary>Click to reveal answer</summary>

Not necessarily. Normalization minimizes redundancy and anomalies but can hurt query performance because it requires many `JOIN` operations. Read-heavy systems such as data warehouses often deliberately **denormalize** to speed up queries. The right choice depends on the use case and access patterns.

</details>

---

## Advice

Normalization is not an end in itself — it is a tool for controlling data quality and maintainability. Systematically analyzing functional dependencies trains the skill of thinking in relationships, which is central to database design. Practice by taking any flat table and asking: *what does each attribute really depend on?* The more disciplined your analysis, the cleaner and more robust your schema will be.
