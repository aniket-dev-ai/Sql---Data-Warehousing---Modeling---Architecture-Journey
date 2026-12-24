# Database Design & Data Modeling: My Revision Notes

Today I revised database design from the business conversation all the way to analytics tables. I'm writing it down in simple words so that future me (or you) can follow it. I use one example throughout: an **online shopping app**.

**Topics:** Data Modeling · OLTP vs OLAP · ER Diagrams · SQL Data Types · Keys · Cardinality · Normalization (1NF to BCNF) · Medallion Architecture · Star Schema · Facts & Dimensions

---

## 1. Why not just dump the data?

Suppose everything goes into one table:

| order_id | customer | city | product | price |
|---|---|---|---|---|
| 1 | Ravi | Pune | Mouse | 500 |
| 2 | Ravi | Pune | Keyboard | 900 |

Ravi's details repeat in every order. This **data redundancy** causes:

- **Update anomaly:** Ravi moves city, I update one row and miss the other.
- **Insert anomaly:** I can't add a new product until someone orders it.
- **Delete anomaly:** Deleting the only order of a product also deletes the product.
- Wasted storage and data I can't trust.

## 2. Three layers of data modeling

| Layer | Question it answers | Output |
|---|---|---|
| Conceptual | *What* data does the business care about? | Entities and relationships |
| Logical | *How* is it structured? | ER diagram, columns, types, keys |
| Physical | *How* is it built in a real database? | SQL tables, indexes, partitions |

## 3. OLTP vs OLAP

| | OLTP | OLAP |
|---|---|---|
| Purpose | Run the business | Analyse the business |
| Example | Placing an order | Monthly sales by city |
| Queries | Many small reads and writes | Few large reads |
| Design | Normalized | Usually denormalized (star schema) |

## 4. Conceptual layer: listening to the business

Here a data architect talks to the customer and pulls details out of the conversation. **Waterfall** (finalise requirements first) or **Agile** (build and refine in small cycles) decides how this work is planned.

> "A **customer** places **orders**. Each order has **products**. We need the customer's name and phone numbers."

I sort what I hear into three buckets:

- **Subjects (entities):** Customer, Order, Product
- **Relationships:** Customer *places* Order
- **Characteristics (attributes):** name, phone, price

**My rule of thumb:** if a characteristic is a single value, it becomes a **column**. If it can have many values or has details of its own (many addresses, each with city and pincode), it becomes a **table**.

## 5. Logical layer: ER diagram, types and keys

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : appears_in
```

### Data types

| Type | Use it for | Keep in mind |
|---|---|---|
| INT | Counts, IDs | About ±2.1 billion |
| BIGINT | Very large IDs | 8 bytes instead of 4 |
| FLOAT / DOUBLE | Scientific values | Approximate; DOUBLE is more precise |
| DECIMAL | Money | Exact. Never use FLOAT for money |
| CHAR(n) | Fixed length, like country code | Pads with spaces |
| VARCHAR(n) | Names, emails | Variable length with a limit |
| TEXT | Reviews, descriptions | Long content; indexing has limits in some databases |
| DATE / TIME | Only date / only time | |
| DATETIME / TIMESTAMP | Date with time | Time zone behaviour differs by database |

### Keys

Take `customer(customer_id, email, pan, name)`.

| Key | Meaning | Example |
|---|---|---|
| Super key | Any column set that uniquely identifies a row | (customer_id, name) |
| Candidate key | Minimal super key | customer_id, email, pan |
| Primary key | The chosen candidate key; unique, not NULL | customer_id |
| Alternate key | Candidate keys not chosen | email, pan |
| Unique key | Constraint that blocks duplicates; NULL handling varies | email |
| Foreign key | Refers to a key in another (or the same) table | orders.customer_id |

### Relationships and cardinality

Cardinality tells **how many** rows can relate. The minimum (0 or 1) says whether it is optional; the maximum (1 or many) says how far it can go.

- **1 to 1:** user and profile
- **1 to many:** customer and orders
- **0 or 1 to many:** a coupon may be used on many orders, and an order may have no coupon
- **Many to many:** orders and products

Many-to-many needs a **bridge (junction) table**:

`orders (1) → order_item (many) ← (1) product`

`order_item(order_id, product_id, quantity, unit_price)`, with primary key `(order_id, product_id)`.

## 6. Normalization

Splitting tables step by step to remove redundancy.

| Form | Rule | Fix example |
|---|---|---|
| 1NF | One value per cell | Move multiple phone numbers to separate rows |
| 2NF | 1NF + no dependency on part of a composite key | `product_name` leaves `order_item` |
| 3NF | 2NF + no non-key column depending on another non-key column | `pincode → city` moves to its own table |
| BCNF | Every determinant is a super key | If each teacher teaches one subject, split `(student, subject, teacher)` |

There are also 4NF and 5NF, used less often.

**Pros:** less duplication, safer updates. **Cons:** more joins, so heavy reports can get slower. For OLTP I aim for 3NF or BCNF.

## 7. Physical layer: making it real

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    name        VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    order_id     BIGINT PRIMARY KEY,
    customer_id  BIGINT NOT NULL REFERENCES customer(customer_id),
    total_amount DECIMAL(10,2) CHECK (total_amount >= 0),
    order_date   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_orders_customer ON orders(customer_id);
```

**Constraints:** PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, DEFAULT.

**Indexes:** faster reads, but slower writes and extra storage.

## 8. Analytics side: Bronze, Silver, Gold

This is the **Medallion Architecture**, a way of organising data for analytics.

| Layer | What it holds | Example |
|---|---|---|
| Bronze | Raw data as received | Duplicate orders, mixed date formats |
| Silver | Cleaned, deduplicated, standardised | One correct row per order |
| Gold | Business-ready tables | Daily sales by city |

## 9. Facts and dimensions

- **Fact table:** measurable events. `fact_sales(date_key, customer_key, product_key, quantity, amount)`
- **Dimension table:** context (who, what, when, where). `dim_customer`, `dim_product`, `dim_date`

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_SALES : who
    DIM_PRODUCT ||--o{ FACT_SALES : what
    DIM_DATE ||--o{ FACT_SALES : when
```

- **Grain:** what one fact row means (one product in one order). Decide this first.
- **Star schema:** dimensions join directly to the fact. Simple and fast to query.
- **Snowflake schema:** dimensions are normalized further. Less duplication, more joins.

## 10. Slowly Changing Dimensions (SCD)

Dimension data changes now and then. SCD decides **what happens to the old value**. Say Ravi moves from Pune to Mumbai.

| Type | What happens | Use when |
|---|---|---|
| 0 | Never changes | Original signup date |
| 1 | Overwrite; history is lost | Fixing a spelling mistake |
| 2 | Add a new row; full history | Past sales must stay with the old city |
| 3 | Add a "previous value" column; limited history | Only the last change matters |
| 4 | Keep history in a separate table | The attribute changes often |
| 6 | Mix of 1, 2 and 3 | Need both current and historical views |

**Type 2 example** (the one I see as most important):

| customer_key | customer_id | city | start_date | end_date | is_current |
|---|---|---|---|---|---|
| 101 | C1 | Pune | 2025-01-01 | 2026-06-30 | false |
| 102 | C1 | Mumbai | 2026-07-01 | NULL | true |

- `customer_key` is a **surrogate key**, so each version gets its own ID. `customer_id` is the business key and stays the same.
- Old sales point to key 101 and new sales to 102, so past reports don't change.
- **Trade-off:** the table grows, and loading it needs more care.

## Quick checklist before I design anything

1. Understand the business questions first.
2. Is this OLTP or OLAP?
3. Every table has a primary key.
4. Normalize first, denormalize only for a clear reason.
5. Pick correct data types, especially for money and time.
6. Index what I actually search and join on.
7. Fix the grain before building a fact table.

---
 