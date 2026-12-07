# Author: Tshegofatso

Section 1: Data Modeling Theory

 1. ER Components

**entity** is something the system stores information about. In an online bookstore, a Customer is an entity because the bookstore keeps records about its customers.

**attribute** is a detail that describes an entity. For example, a Customer can have a customer ID, name, and email address.

**relationship** describes how entities are connected. For example, a Customer places an Order.

2. Data Model Levels

**Conceptual Data Model** shows the main entities and how they relate. Business users, analysts, and data modelers can work together to create it. Its focus is explaining the data requirements clearly without database implementation details.

**Physical Data Model** describes how the database will store the data. Database designers and developers create it. Its focus is tables, columns, data types, primary keys, foreign keys, and other implementation details.

Section 2: ER-to-Relational Model

1. Customer and Order Structure

**Customer** attributes: customer_id, full_name, email
**Order** attributes: order_id, order_date, total_amount
**Relationship:** One customer can place many orders. Each order belongs to one customer.

The `customer_id` primary key in the Customer table is referenced by the `customer_id` foreign key in the Orders table.


**psql work**

CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date DATE NOT NULL DEFAULT CURRENT_DATE,
    total_amount NUMERIC(10,2) NOT NULL CHECK (total_amount >= 0),
    customer_id INTEGER NOT NULL REFERENCES customers(customer_id)
);

