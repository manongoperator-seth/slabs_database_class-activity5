# Author: Tshegofatso

**Vertical vs. horizontal software:** vertical software is designed for a particular industry; horizontal software supports needs common to many industries.

**Real-time vs. batch processing:** real-time processing handles data as it arrives; batch processing handles a group of data together later.

**Redundancy and keys:** repeated data can become inconsistent. A primary key identifies a row; a foreign key points to a row in another table.

**Course platform ER example:** Student and Course can be entities. Their relationship is enrollment. A conceptual model shows the idea; a physical model shows the database details.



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

