# QuickBite Delivery Co. — SQL + Power BI Project
### Real World Scenario | Database Design → SQL Analysis → Power BI Dashboard

---

## Company Brief

**QuickBite Delivery Co.** is a food delivery startup operating in three Pakistani cities: **Karachi, Lahore, and Islamabad**. They partner with local restaurants and assign riders to deliver orders.

The company came to you with this message:

> *"We launched 10 months ago and at first things were going well. But over the last few months, our revenue has been dropping, customers are leaving bad reviews, and our team has no idea where things are going wrong. We track orders, restaurants, riders, and payments — but all of it is in spreadsheets. We need someone to build a proper database, put our data in it, and tell us what is killing our business."*

**Your job:**
1. Design the database schema from their description
2. Populate it with their data
3. Run SQL queries to find the problems
4. Build a Power BI dashboard to present the full picture

---

## What Problems to Expect (Before You Start)

Read this before touching any code. This is what the data will reveal:

| Problem | What the data shows |
|---|---|
| High cancellation rate | ~33% of all orders are cancelled (industry average is under 8%) |
| One restaurant is catastrophic | FastBurger cancels 70% of its orders |
| Second bad restaurant | Spice Garden cancels 50% of its orders |
| One rider is very slow | Rider Ahmed Khan averages 60 min when the estimate is 30 min |
| Revenue is declining | November revenue is lower than October |
| Karachi has the most problems | Most cancellations come from Karachi |

By the end of this project, your dashboard should clearly expose all of these.

---

## Folder Structure

```
quickbite_project/
│
├── 01_schema.sql          ← create tables
├── 02_data.sql            ← insert sample data
├── 03_analysis.sql        ← SQL analysis queries
└── quickbite_dashboard.pbix  ← Power BI file (you build this)
```

---

## Part 1 — Database Schema (`01_schema.sql`)

```sql
-- ============================================================
-- QuickBite Delivery Co. — Database Schema
-- Run this file first to create all tables
-- ============================================================

-- Create and select the database
CREATE DATABASE IF NOT EXISTS quickbite_db;
USE quickbite_db;

-- -----------------------------------------------
-- TABLE 1: customers
-- Stores information about people who order food
-- -----------------------------------------------
CREATE TABLE customers (
    customer_id   INT AUTO_INCREMENT PRIMARY KEY,
    full_name     VARCHAR(100) NOT NULL,
    email         VARCHAR(100),
    city          VARCHAR(50),
    phone         VARCHAR(20),
    registered_on DATE
);

-- -----------------------------------------------
-- TABLE 2: restaurants
-- Stores partner restaurants on the platform
-- -----------------------------------------------
CREATE TABLE restaurants (
    restaurant_id   INT AUTO_INCREMENT PRIMARY KEY,
    restaurant_name VARCHAR(100) NOT NULL,
    city            VARCHAR(50),
    cuisine_type    VARCHAR(50),
    avg_rating      DECIMAL(3,1),
    joined_date     DATE,
    is_active       BOOLEAN DEFAULT TRUE
);

-- -----------------------------------------------
-- TABLE 3: riders
-- Stores delivery riders working for QuickBite
-- -----------------------------------------------
CREATE TABLE riders (
    rider_id     INT AUTO_INCREMENT PRIMARY KEY,
    full_name    VARCHAR(100) NOT NULL,
    city         VARCHAR(50),
    phone        VARCHAR(20),
    vehicle_type VARCHAR(20),
    joined_date  DATE,
    is_active    BOOLEAN DEFAULT TRUE
);

-- -----------------------------------------------
-- TABLE 4: orders
-- Central table — every order placed on the app
-- rider_id is NULL if no rider was ever assigned
-- -----------------------------------------------
CREATE TABLE orders (
    order_id              INT AUTO_INCREMENT PRIMARY KEY,
    customer_id           INT,
    restaurant_id         INT,
    rider_id              INT,           -- can be NULL (order cancelled before rider assigned)
    order_date            DATE,
    order_time            TIME,
    estimated_minutes     INT,           -- how long delivery was promised to take
    actual_minutes        INT,           -- how long it actually took (NULL if not delivered)
    order_status          ENUM('Delivered', 'Cancelled', 'Pending') NOT NULL,
    cancellation_reason   VARCHAR(200),  -- NULL if delivered
    FOREIGN KEY (customer_id)   REFERENCES customers(customer_id),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(restaurant_id),
    FOREIGN KEY (rider_id)      REFERENCES riders(rider_id)
);

-- -----------------------------------------------
-- TABLE 5: order_items
-- Each row is one item inside an order
-- One order can have many items
-- -----------------------------------------------
CREATE TABLE order_items (
    item_id    INT AUTO_INCREMENT PRIMARY KEY,
    order_id   INT,
    item_name  VARCHAR(100),
    quantity   INT,
    unit_price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

-- -----------------------------------------------
-- TABLE 6: payments
-- Payment record for each order
-- Only delivered orders have a "Paid" status
-- -----------------------------------------------
CREATE TABLE payments (
    payment_id     INT AUTO_INCREMENT PRIMARY KEY,
    order_id       INT,
    payment_method ENUM('Cash', 'Card', 'Online'),
    amount         DECIMAL(10,2),
    payment_status ENUM('Paid', 'Refunded', 'Pending'),
    payment_date   DATE,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

---

## Part 2 — Sample Data (`02_data.sql`)

```sql
-- ============================================================
-- QuickBite Delivery Co. — Sample Data
-- Run this AFTER 01_schema.sql
-- ============================================================

USE quickbite_db;

-- -----------------------------------------------
-- CUSTOMERS (10 records)
-- -----------------------------------------------
INSERT INTO customers (full_name, email, city, phone, registered_on) VALUES
('Ali Raza',        'ali.raza@email.com',     'Karachi',    '0300-1112233', '2024-01-15'),
('Sara Khan',       'sara.khan@email.com',    'Lahore',     '0301-2223344', '2024-02-20'),
('Usman Tariq',     'usman.t@email.com',      'Karachi',    '0302-3334455', '2024-03-10'),
('Fatima Malik',    'fatima.m@email.com',     'Islamabad',  '0303-4445566', '2024-03-25'),
('Hassan Ahmed',    'hassan.a@email.com',     'Lahore',     '0304-5556677', '2024-04-05'),
('Ayesha Siddiqui', 'ayesha.s@email.com',    'Karachi',    '0305-6667788', '2024-05-12'),
('Bilal Chaudhry',  'bilal.c@email.com',      'Lahore',     '0306-7778899', '2024-06-18'),
('Nadia Qureshi',   'nadia.q@email.com',      'Karachi',    '0307-8889900', '2024-07-22'),
('Imran Shah',      'imran.s@email.com',      'Islamabad',  '0308-9990011', '2024-08-30'),
('Zara Butt',       'zara.b@email.com',       'Lahore',     '0309-0001122', '2024-09-14');

-- -----------------------------------------------
-- RESTAURANTS (7 records)
-- Note: FastBurger and Spice Garden have low ratings
-- -----------------------------------------------
INSERT INTO restaurants (restaurant_name, city, cuisine_type, avg_rating, joined_date, is_active) VALUES
('FastBurger',    'Karachi',   'Fast Food', 3.2, '2024-01-10', TRUE),   -- restaurant_id = 1 (PROBLEM)
('Spice Garden',  'Lahore',    'Pakistani', 3.5, '2024-02-15', TRUE),   -- restaurant_id = 2 (PROBLEM)
('Pizza Palace',  'Karachi',   'Italian',   4.5, '2024-02-20', TRUE),   -- restaurant_id = 3 (GOOD)
('Chai Dhaba',    'Islamabad', 'Pakistani', 4.3, '2024-03-01', TRUE),   -- restaurant_id = 4 (EXCELLENT)
('Dragon Wok',    'Karachi',   'Chinese',   4.1, '2024-03-10', TRUE),   -- restaurant_id = 5 (GOOD)
('The Burger Co', 'Lahore',    'Fast Food', 4.4, '2024-04-20', TRUE),   -- restaurant_id = 6 (EXCELLENT)
('Desi Tadka',    'Lahore',    'Pakistani', 3.8, '2024-05-05', TRUE);   -- restaurant_id = 7 (AVERAGE)

-- -----------------------------------------------
-- RIDERS (6 records)
-- Note: Ahmed Khan (rider_id=1) is consistently late
-- -----------------------------------------------
INSERT INTO riders (full_name, city, phone, vehicle_type, joined_date, is_active) VALUES
('Ahmed Khan',     'Karachi',   '0311-1111111', 'Bike', '2024-01-20', TRUE),  -- rider_id = 1 (LATE DELIVERIES)
('Zubair Ali',     'Lahore',    '0311-2222222', 'Bike', '2024-02-15', TRUE),  -- rider_id = 2 (GOOD)
('Farhan Syed',    'Karachi',   '0311-3333333', 'Bike', '2024-03-10', TRUE),  -- rider_id = 3 (GOOD)
('Kamran Raza',    'Islamabad', '0311-4444444', 'Bike', '2024-04-05', TRUE),  -- rider_id = 4 (EXCELLENT)
('Salman Mirza',   'Lahore',    '0311-5555555', 'Bike', '2024-05-20', TRUE),  -- rider_id = 5 (GOOD)
('Tariq Mehmood',  'Karachi',   '0311-6666666', 'Bike', '2024-06-15', TRUE);  -- rider_id = 6 (GOOD)

-- -----------------------------------------------
-- ORDERS (42 records)
-- Columns: customer_id, restaurant_id, rider_id,
--          order_date, order_time,
--          estimated_minutes, actual_minutes,
--          order_status, cancellation_reason
-- -----------------------------------------------

INSERT INTO orders
(customer_id, restaurant_id, rider_id, order_date, order_time, estimated_minutes, actual_minutes, order_status, cancellation_reason)
VALUES
-- FastBurger orders (restaurant_id=1) — 10 orders, 7 cancelled = 70% cancellation
(1,  1, NULL, '2024-10-01', '12:30:00', 30, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 1
(3,  1, NULL, '2024-10-05', '13:00:00', 30, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 2
(6,  1,    1, '2024-10-08', '19:15:00', 30,   45, 'Delivered', NULL),                         -- order_id 3
(8,  1, NULL, '2024-10-12', '14:00:00', 30, NULL, 'Cancelled', 'Food quality complaint'),     -- order_id 4
(1,  1,    3, '2024-10-15', '18:30:00', 30,   38, 'Delivered', NULL),                         -- order_id 5
(3,  1, NULL, '2024-10-20', '12:00:00', 30, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 6
(6,  1, NULL, '2024-11-02', '20:00:00', 30, NULL, 'Cancelled', 'Restaurant unavailable'),     -- order_id 7
(8,  1,    1, '2024-11-05', '19:00:00', 30,   55, 'Delivered', NULL),                         -- order_id 8
(1,  1, NULL, '2024-11-10', '13:30:00', 30, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 9
(9,  1, NULL, '2024-11-18', '14:00:00', 30, NULL, 'Cancelled', 'Food quality complaint'),     -- order_id 10

-- Spice Garden orders (restaurant_id=2) — 8 orders, 4 cancelled = 50% cancellation
(2,  2,    2, '2024-10-03', '19:00:00', 40,   55, 'Delivered', NULL),                         -- order_id 11
(5,  2, NULL, '2024-10-07', '20:00:00', 40, NULL, 'Cancelled', 'Long wait time'),             -- order_id 12
(7,  2,    2, '2024-10-12', '13:00:00', 40,   50, 'Delivered', NULL),                         -- order_id 13
(10, 2, NULL, '2024-10-18', '14:00:00', 40, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 14
(2,  2,    5, '2024-11-01', '19:30:00', 40,   48, 'Delivered', NULL),                         -- order_id 15
(5,  2, NULL, '2024-11-08', '20:00:00', 40, NULL, 'Cancelled', 'Long wait time'),             -- order_id 16
(7,  2,    2, '2024-11-15', '13:30:00', 40,   45, 'Delivered', NULL),                         -- order_id 17
(10, 2, NULL, '2024-11-22', '14:00:00', 40, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 18

-- Pizza Palace orders (restaurant_id=3) — 7 orders, 1 cancelled = 14%
(1,  3,    3, '2024-10-04', '19:00:00', 30,   28, 'Delivered', NULL),                         -- order_id 19
(3,  3,    3, '2024-10-09', '20:00:00', 30,   32, 'Delivered', NULL),                         -- order_id 20
(6,  3,    1, '2024-10-14', '18:30:00', 30,   65, 'Delivered', NULL),                         -- order_id 21 (Ahmed Khan late!)
(8,  3,    3, '2024-10-19', '19:30:00', 30,   30, 'Delivered', NULL),                         -- order_id 22
(9,  3, NULL, '2024-11-03', '14:00:00', 30, NULL, 'Cancelled', 'Customer cancelled'),         -- order_id 23
(1,  3,    3, '2024-11-08', '20:00:00', 30,   27, 'Delivered', NULL),                         -- order_id 24
(6,  3,    3, '2024-11-14', '19:00:00', 30,   31, 'Delivered', NULL),                         -- order_id 25

-- Chai Dhaba orders (restaurant_id=4) — 5 orders, 0 cancelled = 0%
(4,  4,    4, '2024-10-06', '15:00:00', 25,   24, 'Delivered', NULL),                         -- order_id 26
(9,  4,    4, '2024-10-11', '16:00:00', 25,   22, 'Delivered', NULL),                         -- order_id 27
(4,  4,    4, '2024-10-16', '10:30:00', 25,   28, 'Delivered', NULL),                         -- order_id 28
(9,  4,    4, '2024-11-05', '15:30:00', 25,   24, 'Delivered', NULL),                         -- order_id 29
(4,  4,    4, '2024-11-12', '11:00:00', 25,   26, 'Delivered', NULL),                         -- order_id 30

-- Dragon Wok orders (restaurant_id=5) — 5 orders, 1 cancelled = 20%
(3,  5,    6, '2024-10-07', '19:00:00', 35,   35, 'Delivered', NULL),                         -- order_id 31
(6,  5,    1, '2024-10-13', '20:00:00', 35,   70, 'Delivered', NULL),                         -- order_id 32 (Ahmed Khan very late!)
(8,  5, NULL, '2024-10-21', '13:00:00', 35, NULL, 'Cancelled', 'Customer cancelled'),         -- order_id 33
(1,  5,    6, '2024-11-04', '19:30:00', 35,   38, 'Delivered', NULL),                         -- order_id 34
(3,  5,    6, '2024-11-11', '20:00:00', 35,   33, 'Delivered', NULL),                         -- order_id 35

-- The Burger Co orders (restaurant_id=6) — 3 orders, 0 cancelled = 0%
(2,  6,    2, '2024-10-10', '19:00:00', 30,   28, 'Delivered', NULL),                         -- order_id 36
(5,  6,    2, '2024-10-20', '20:00:00', 30,   32, 'Delivered', NULL),                         -- order_id 37
(7,  6,    5, '2024-11-08', '19:30:00', 30,   30, 'Delivered', NULL),                         -- order_id 38

-- Desi Tadka orders (restaurant_id=7) — 4 orders, 1 cancelled = 25%
(5,  7,    5, '2024-10-09', '20:00:00', 40,   40, 'Delivered', NULL),                         -- order_id 39
(7,  7, NULL, '2024-10-16', '13:00:00', 40, NULL, 'Cancelled', 'Restaurant not ready'),       -- order_id 40
(10, 7,    2, '2024-11-07', '20:30:00', 40,   38, 'Delivered', NULL),                         -- order_id 41
(2,  7,    5, '2024-11-19', '19:00:00', 40, NULL, 'Pending',   NULL);                         -- order_id 42

-- -----------------------------------------------
-- ORDER ITEMS
-- 2 items per order on average
-- -----------------------------------------------
INSERT INTO order_items (order_id, item_name, quantity, unit_price) VALUES
-- FastBurger items (orders 1-10)
(1,  'Zinger Burger', 1, 450.00), (1,  'Fries',         1, 150.00),
(2,  'Zinger Burger', 2, 450.00),
(3,  'Zinger Burger', 2, 450.00), (3,  'Fries',         2, 150.00), (3,  'Cold Drink', 2, 100.00),
(4,  'Zinger Burger', 1, 450.00), (4,  'Fries',         1, 150.00),
(5,  'Zinger Burger', 1, 450.00), (5,  'Cold Drink',    1, 100.00),
(6,  'Zinger Burger', 2, 450.00), (6,  'Fries',         1, 150.00),
(7,  'Zinger Burger', 1, 450.00),
(8,  'Zinger Burger', 2, 450.00), (8,  'Fries',         2, 150.00),
(9,  'Zinger Burger', 1, 450.00), (9,  'Cold Drink',    1, 100.00),
(10, 'Zinger Burger', 2, 450.00), (10, 'Fries',         1, 150.00),

-- Spice Garden items (orders 11-18)
(11, 'Biryani',   1, 600.00), (11, 'Raita',   1,  80.00),
(12, 'Biryani',   2, 600.00), (12, 'Naan',    2,  80.00),
(13, 'Biryani',   1, 600.00), (13, 'Seekh Kabab', 2, 300.00),
(14, 'Biryani',   1, 600.00),
(15, 'Karahi',    1, 900.00), (15, 'Naan',    3,  80.00),
(16, 'Biryani',   2, 600.00),
(17, 'Biryani',   1, 600.00), (17, 'Raita',   1,  80.00),
(18, 'Karahi',    1, 900.00), (18, 'Naan',    2,  80.00),

-- Pizza Palace items (orders 19-25)
(19, 'Margherita Pizza', 1, 950.00), (19, 'Garlic Bread', 1, 200.00),
(20, 'BBQ Chicken Pizza',1, 1100.00),(20, 'Soft Drink',   2, 150.00),
(21, 'Margherita Pizza', 2, 950.00),
(22, 'BBQ Chicken Pizza',1, 1100.00),(22, 'Garlic Bread', 1, 200.00),
(23, 'Margherita Pizza', 1, 950.00),
(24, 'BBQ Chicken Pizza',1, 1100.00),(24, 'Soft Drink',   1, 150.00),
(25, 'Margherita Pizza', 1, 950.00), (25, 'Garlic Bread', 1, 200.00),

-- Chai Dhaba items (orders 26-30)
(26, 'Chai',    2, 100.00), (26, 'Samosa',  4,  80.00),
(27, 'Chai',    2, 100.00), (27, 'Pakora',  2, 120.00),
(28, 'Chai',    3, 100.00), (28, 'Samosa',  3,  80.00),
(29, 'Chai',    2, 100.00), (29, 'Pakora',  3, 120.00),
(30, 'Chai',    2, 100.00), (30, 'Samosa',  2,  80.00),

-- Dragon Wok items (orders 31-35)
(31, 'Fried Rice', 1, 550.00), (31, 'Spring Rolls', 2, 300.00),
(32, 'Fried Rice', 2, 550.00), (32, 'Chicken Soup', 1, 280.00),
(33, 'Fried Rice', 1, 550.00),
(34, 'Fried Rice', 1, 550.00), (34, 'Spring Rolls', 2, 300.00),
(35, 'Chow Mein',  1, 600.00), (35, 'Spring Rolls', 1, 300.00),

-- The Burger Co items (orders 36-38)
(36, 'Classic Burger', 2, 580.00), (36, 'Fries',      2, 200.00),
(37, 'Classic Burger', 1, 580.00), (37, 'Milkshake',  1, 320.00),
(38, 'Classic Burger', 2, 580.00), (38, 'Fries',      1, 200.00),

-- Desi Tadka items (orders 39-42)
(39, 'Karahi',   1, 850.00), (39, 'Naan',  3, 80.00),
(40, 'Karahi',   1, 850.00),
(41, 'Biryani',  2, 600.00), (41, 'Raita', 1, 80.00),
(42, 'Karahi',   1, 850.00), (42, 'Naan',  2, 80.00);

-- -----------------------------------------------
-- PAYMENTS
-- Only delivered orders get a "Paid" status
-- Some online-paid cancelled orders are Refunded
-- -----------------------------------------------
INSERT INTO payments (order_id, payment_method, amount, payment_status, payment_date) VALUES
-- Delivered orders - Paid
(3,  'Cash',   1400.00, 'Paid',     '2024-10-08'),
(5,  'Online',  550.00, 'Paid',     '2024-10-15'),
(8,  'Card',   1200.00, 'Paid',     '2024-11-05'),
(11, 'Online',  680.00, 'Paid',     '2024-10-03'),
(13, 'Cash',   1200.00, 'Paid',     '2024-10-12'),
(15, 'Card',   1140.00, 'Paid',     '2024-11-01'),
(17, 'Online',  680.00, 'Paid',     '2024-11-15'),
(19, 'Card',   1150.00, 'Paid',     '2024-10-04'),
(20, 'Online', 1400.00, 'Paid',     '2024-10-09'),
(21, 'Cash',   1900.00, 'Paid',     '2024-10-14'),
(22, 'Card',   1300.00, 'Paid',     '2024-10-19'),
(24, 'Online', 1250.00, 'Paid',     '2024-11-08'),
(25, 'Card',   1150.00, 'Paid',     '2024-11-14'),
(26, 'Cash',    520.00, 'Paid',     '2024-10-06'),
(27, 'Cash',    440.00, 'Paid',     '2024-10-11'),
(28, 'Cash',    540.00, 'Paid',     '2024-10-16'),
(29, 'Cash',    560.00, 'Paid',     '2024-11-05'),
(30, 'Cash',    360.00, 'Paid',     '2024-11-12'),
(31, 'Online', 1150.00, 'Paid',     '2024-10-07'),
(32, 'Cash',   1380.00, 'Paid',     '2024-10-13'),
(34, 'Card',   1150.00, 'Paid',     '2024-11-04'),
(35, 'Online',  900.00, 'Paid',     '2024-11-11'),
(36, 'Card',   1560.00, 'Paid',     '2024-10-10'),
(37, 'Online',  900.00, 'Paid',     '2024-10-20'),
(38, 'Card',   1360.00, 'Paid',     '2024-11-08'),
(39, 'Cash',   1090.00, 'Paid',     '2024-10-09'),
(41, 'Online', 1280.00, 'Paid',     '2024-11-07'),

-- Cancelled orders where customer had already paid online - Refunded
(4,  'Online',  600.00, 'Refunded', '2024-10-12'),
(12, 'Online', 1280.00, 'Refunded', '2024-10-07'),
(16, 'Online', 1200.00, 'Refunded', '2024-11-08'),
(23, 'Online',  950.00, 'Refunded', '2024-11-03'),

-- Pending order
(42, 'Online',  1010.00, 'Pending', '2024-11-19');
```

---

## Part 3 — SQL Analysis Queries (`03_analysis.sql`)

```sql
-- ============================================================
-- QuickBite Delivery Co. — SQL Analysis
-- Run this AFTER both schema and data files
-- ============================================================

USE quickbite_db;

-- ============================================================
-- QUERY 1: Basic JOIN
-- See full order details with customer and restaurant names
-- ============================================================

SELECT
    o.order_id,
    c.full_name        AS customer_name,
    c.city             AS customer_city,
    r.restaurant_name,
    rd.full_name       AS rider_name,
    o.order_date,
    o.order_status,
    o.cancellation_reason
FROM orders o
JOIN customers    c  ON o.customer_id    = c.customer_id
JOIN restaurants  r  ON o.restaurant_id  = r.restaurant_id
LEFT JOIN riders  rd ON o.rider_id       = rd.rider_id
ORDER BY o.order_date;

-- ============================================================
-- QUERY 2: Total Orders and Revenue per Restaurant
-- Uses JOIN + GROUP BY + aggregate functions
-- ============================================================

SELECT
    r.restaurant_name,
    r.city,
    COUNT(o.order_id)                              AS total_orders,
    SUM(CASE WHEN o.order_status = 'Delivered'
             THEN 1 ELSE 0 END)                    AS delivered_orders,
    SUM(CASE WHEN o.order_status = 'Cancelled'
             THEN 1 ELSE 0 END)                    AS cancelled_orders,
    ROUND(SUM(p.amount), 2)                        AS total_revenue
FROM restaurants r
LEFT JOIN orders   o ON r.restaurant_id = o.restaurant_id
LEFT JOIN payments p ON o.order_id      = p.order_id
                     AND p.payment_status = 'Paid'
GROUP BY r.restaurant_id, r.restaurant_name, r.city
ORDER BY total_revenue DESC;

-- ============================================================
-- QUERY 3: Cancellation Rate per Restaurant (HAVING)
-- HAVING filters groups — here we find restaurants
-- where cancellation rate is above 30%
-- ============================================================

SELECT
    r.restaurant_name,
    COUNT(o.order_id)                              AS total_orders,
    SUM(CASE WHEN o.order_status = 'Cancelled'
             THEN 1 ELSE 0 END)                    AS cancelled_orders,
    ROUND(
        SUM(CASE WHEN o.order_status = 'Cancelled' THEN 1 ELSE 0 END)
        * 100.0 / COUNT(o.order_id), 1
    )                                              AS cancellation_rate_pct
FROM restaurants r
JOIN orders o ON r.restaurant_id = o.restaurant_id
GROUP BY r.restaurant_id, r.restaurant_name
HAVING cancellation_rate_pct > 30
ORDER BY cancellation_rate_pct DESC;

-- ============================================================
-- QUERY 4: Most Common Cancellation Reasons (Subquery)
-- Subquery: get total cancellations first,
-- then calculate each reason's percentage
-- ============================================================

SELECT
    cancellation_reason,
    COUNT(*)                                       AS total_occurrences,
    ROUND(
        COUNT(*) * 100.0 /
        (SELECT COUNT(*) FROM orders WHERE order_status = 'Cancelled'),
    1)                                             AS pct_of_all_cancellations
FROM orders
WHERE order_status = 'Cancelled'
  AND cancellation_reason IS NOT NULL
GROUP BY cancellation_reason
ORDER BY total_occurrences DESC;

-- ============================================================
-- QUERY 5: Rider Performance
-- Average delivery time vs estimate, and how many times late
-- A delivery is "late" if actual > estimated
-- ============================================================

SELECT
    rd.full_name                                   AS rider_name,
    rd.city,
    COUNT(o.order_id)                              AS total_deliveries,
    ROUND(AVG(o.actual_minutes), 1)                AS avg_actual_minutes,
    ROUND(AVG(o.estimated_minutes), 1)             AS avg_estimated_minutes,
    ROUND(AVG(o.actual_minutes)
          - AVG(o.estimated_minutes), 1)           AS avg_delay_minutes,
    SUM(CASE WHEN o.actual_minutes > o.estimated_minutes
             THEN 1 ELSE 0 END)                    AS late_deliveries
FROM riders rd
JOIN orders o ON rd.rider_id = o.rider_id
WHERE o.order_status = 'Delivered'
GROUP BY rd.rider_id, rd.full_name, rd.city
ORDER BY avg_delay_minutes DESC;

-- ============================================================
-- QUERY 6: Monthly Revenue Trend (CTE)
-- CTE = Common Table Expression — like a temporary table
-- we define it first, then query it
-- ============================================================

WITH monthly_revenue AS (
    SELECT
        YEAR(p.payment_date)                       AS payment_year,
        MONTH(p.payment_date)                      AS payment_month,
        MONTHNAME(p.payment_date)                  AS month_name,
        ROUND(SUM(p.amount), 2)                    AS total_revenue,
        COUNT(DISTINCT o.order_id)                 AS total_orders
    FROM payments p
    JOIN orders o ON p.order_id = o.order_id
    WHERE p.payment_status = 'Paid'
    GROUP BY YEAR(p.payment_date), MONTH(p.payment_date), MONTHNAME(p.payment_date)
)
SELECT
    payment_year,
    month_name,
    total_revenue,
    total_orders,
    ROUND(total_revenue / total_orders, 2)         AS avg_revenue_per_order
FROM monthly_revenue
ORDER BY payment_year, payment_month;

-- ============================================================
-- QUERY 7: Customer Order Summary (CTE + JOIN)
-- For each customer: total orders, cancellations,
-- total spent, and cancellation rate
-- ============================================================

WITH customer_stats AS (
    SELECT
        o.customer_id,
        COUNT(o.order_id)                          AS total_orders,
        SUM(CASE WHEN o.order_status = 'Cancelled'
                 THEN 1 ELSE 0 END)                AS total_cancelled,
        SUM(CASE WHEN o.order_status = 'Delivered'
                 THEN 1 ELSE 0 END)                AS total_delivered
    FROM orders o
    GROUP BY o.customer_id
),
customer_spend AS (
    SELECT
        o.customer_id,
        ROUND(SUM(p.amount), 2)                    AS total_spent
    FROM payments p
    JOIN orders o ON p.order_id = o.order_id
    WHERE p.payment_status = 'Paid'
    GROUP BY o.customer_id
)
SELECT
    c.full_name,
    c.city,
    cs.total_orders,
    cs.total_delivered,
    cs.total_cancelled,
    ROUND(cs.total_cancelled * 100.0 / cs.total_orders, 1) AS cancel_rate_pct,
    COALESCE(sp.total_spent, 0)                    AS total_spent_pkr
FROM customers c
JOIN customer_stats cs ON c.customer_id = cs.customer_id
LEFT JOIN customer_spend sp ON c.customer_id = sp.customer_id
ORDER BY total_spent_pkr DESC;

-- ============================================================
-- QUERY 8: Revenue by City
-- Which city is generating the most money?
-- ============================================================

SELECT
    r.city,
    COUNT(o.order_id)                              AS total_orders,
    SUM(CASE WHEN o.order_status = 'Cancelled'
             THEN 1 ELSE 0 END)                    AS cancellations,
    ROUND(SUM(p.amount), 2)                        AS total_revenue
FROM restaurants r
JOIN orders   o ON r.restaurant_id = o.restaurant_id
LEFT JOIN payments p ON o.order_id = p.order_id
                     AND p.payment_status = 'Paid'
GROUP BY r.city
ORDER BY total_revenue DESC;

-- ============================================================
-- QUERY 9: Items generating the most revenue (Subquery)
-- What products are people actually buying?
-- ============================================================

SELECT
    oi.item_name,
    SUM(oi.quantity)                               AS total_qty_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2)     AS total_revenue,
    COUNT(DISTINCT oi.order_id)                    AS appears_in_orders
FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_status = 'Delivered'
GROUP BY oi.item_name
ORDER BY total_revenue DESC
LIMIT 10;

-- ============================================================
-- QUERY 10: Full Business Summary (all in one)
-- Quick snapshot you can present to management
-- ============================================================

SELECT
    COUNT(order_id)                                AS total_orders,
    SUM(CASE WHEN order_status = 'Delivered'  THEN 1 ELSE 0 END) AS delivered,
    SUM(CASE WHEN order_status = 'Cancelled'  THEN 1 ELSE 0 END) AS cancelled,
    SUM(CASE WHEN order_status = 'Pending'    THEN 1 ELSE 0 END) AS pending,
    ROUND(
        SUM(CASE WHEN order_status = 'Cancelled' THEN 1 ELSE 0 END)
        * 100.0 / COUNT(order_id), 1
    )                                              AS cancellation_rate_pct
FROM orders;
```

---

## Part 4 — Findings at Each Milestone

### After Schema Creation
**What the student learned:**
- A relational database has multiple related tables
- Foreign keys connect tables together (e.g., `orders.customer_id` links to `customers.customer_id`)
- A single order touches 4 tables: customers, restaurants, riders, order_items

---

### After Data Insertion
**What the student should observe:**
- Run `SELECT COUNT(*) FROM orders;` → 42 orders
- Run `SELECT DISTINCT order_status FROM orders;` → three statuses
- Run `SELECT * FROM orders WHERE order_status = 'Cancelled';` → 14 cancelled orders visible

---

### After Query 1 (JOIN)
**Milestone answer:** Student can now see full readable order data instead of raw IDs. They see that many cancellations are connected to FastBurger and Spice Garden without even aggregating yet.

---

### After Query 3 (Cancellation Rate with HAVING)
**Milestone answers:**

| Restaurant | Cancellation Rate |
|---|---|
| FastBurger | **70%** |
| Spice Garden | **50%** |
| Desi Tadka | 25% |

Everything else is under 20%. Two restaurants are destroying the platform's reputation.

---

### After Query 5 (Rider Performance)
**Milestone answers:**

| Rider | Avg Actual Time | Avg Estimated | Delay |
|---|---|---|---|
| Ahmed Khan | ~60 min | 30-35 min | **+25-30 min** |
| Zubair Ali | ~37 min | 37 min | 0 min |
| Farhan Syed | ~30 min | 30 min | 0 min |
| Kamran Raza | ~25 min | 25 min | 0 min |

Ahmed Khan is the only problem rider. All others perform normally.

---

### After Query 6 (Monthly Revenue CTE)
**Milestone answer:** October revenue is higher than November. Revenue is declining month over month — this is the trend management was worried about.

---

### After Query 8 (Revenue by City)
**Milestone answer:** Karachi generates the most orders but also has the highest cancellations (FastBurger and Dragon Wok are Karachi-based). Islamabad, while smaller, has 0% cancellation rate.

---

## Part 5 — Connecting MySQL to Power BI

### Option A: Direct MySQL Connection
1. Install **MySQL ODBC Connector 8.0** from MySQL official site
2. Open Power BI Desktop → **Home → Get Data → MySQL Database**
3. Server: `localhost`  |  Database: `quickbite_db`
4. Select all 6 tables → Click **Load**

### Option B: Export to CSV (simpler for students)
Run this in MySQL Workbench for each table:

```sql
-- Right-click on query results in MySQL Workbench
-- and choose "Export as CSV"
-- OR use this approach in terminal:

SELECT * FROM orders;
SELECT * FROM customers;
SELECT * FROM restaurants;
SELECT * FROM riders;
SELECT * FROM order_items;
SELECT * FROM payments;
```

Import all 6 CSVs into Power BI via **Get Data → Text/CSV**.

---

## Power BI — Data Model Setup

After loading, go to **Model view** and create these relationships:

| From Table | Column | To Table | Column | Type |
|---|---|---|---|---|
| orders | customer_id | customers | customer_id | Many to One |
| orders | restaurant_id | restaurants | restaurant_id | Many to One |
| orders | rider_id | riders | rider_id | Many to One |
| order_items | order_id | orders | order_id | Many to One |
| payments | order_id | orders | order_id | Many to One |

---

## Power BI — DAX Measures

Create these in any table (create a separate `_Measures` table for cleanliness):

```
Total Orders = COUNTROWS(orders)

Delivered Orders = CALCULATE(COUNTROWS(orders), orders[order_status] = "Delivered")

Cancelled Orders = CALCULATE(COUNTROWS(orders), orders[order_status] = "Cancelled")

Cancellation Rate % = DIVIDE([Cancelled Orders], [Total Orders]) * 100

Total Revenue = CALCULATE(SUM(payments[amount]), payments[payment_status] = "Paid")

Avg Order Value = DIVIDE([Total Revenue], [Delivered Orders])

Total Refunds = CALCULATE(SUM(payments[amount]), payments[payment_status] = "Refunded")
```

---

## Power BI — Dashboard Pages

### Page 1: Business Health Overview

**Purpose:** First thing management sees — is the business healthy or not?

| Visual | Fields | Notes |
|---|---|---|
| KPI Card | Total Orders | Big number, center top |
| KPI Card | Cancellation Rate % | Color red if > 20% |
| KPI Card | Total Revenue | PKR |
| KPI Card | Avg Order Value | PKR |
| Line Chart | Revenue by Month (X = Month, Y = Total Revenue) | Shows the decline |
| Donut Chart | Order Status breakdown (Delivered/Cancelled/Pending) | Quick proportion view |
| Bar Chart | Orders by City | Karachi, Lahore, Islamabad |

**Slicer:** Order Date (Month), City

---

### Page 2: Restaurant Performance

**Purpose:** Identify which restaurants are causing cancellations.

| Visual | Fields | Notes |
|---|---|---|
| Bar Chart | Cancellation Rate % by Restaurant | Sort descending — FastBurger will be at top |
| Bar Chart | Revenue by Restaurant | Sort descending |
| Table | Restaurant Name, Total Orders, Delivered, Cancelled, Cancellation Rate | Full detail view |
| Bar Chart | Most common cancellation reasons (from orders table) | "Restaurant not ready" should dominate |
| Card | Worst Performing Restaurant | Use MAX measure on cancellation rate |

**Slicer:** City, Cuisine Type

**Insight to highlight:** FastBurger and Spice Garden together account for over 75% of all cancellations.

---

### Page 3: Rider & Operations Analysis

**Purpose:** Show rider performance and delivery time issues.

| Visual | Fields | Notes |
|---|---|---|
| Bar Chart | Avg Actual Minutes by Rider | Ahmed Khan will stand out |
| Bar Chart | Number of Late Deliveries by Rider | (actual > estimated) |
| Scatter Plot | X = Estimated Minutes, Y = Actual Minutes | Points above diagonal = late |
| Table | Rider Name, City, Total Deliveries, Avg Time, Late Count | Full rider breakdown |
| Card | Total Refunds Issued | Shows financial damage of cancellations |

**Slicer:** Rider City, Month

**Insight to highlight:** Ahmed Khan's average delivery time is 2x the estimate. One rider is damaging customer satisfaction across Karachi.

---

## Final Questions the Dashboard Must Answer

By the time the project is complete, your student should be able to answer all of these using their dashboard:

| # | Question | Expected Answer |
|---|---|---|
| 1 | What is the overall cancellation rate? | ~33% |
| 2 | Which restaurant has the highest cancellation rate? | FastBurger at 70% |
| 3 | What is the most common cancellation reason? | "Restaurant not ready" |
| 4 | Which rider has the worst delivery performance? | Ahmed Khan |
| 5 | Which city generates the most revenue? | Karachi |
| 6 | Which city has the highest cancellation rate? | Karachi |
| 7 | Is monthly revenue going up or down? | Down — October was better than November |
| 8 | Which restaurant should be removed from the platform? | FastBurger, then Spice Garden |
| 9 | Which rider needs retraining or reassignment? | Ahmed Khan |
| 10 | How much money was lost to refunds? | ~PKR 4,430 in this sample |

---

## Business Recommendations (Student Should State These)

1. **Suspend FastBurger** or put them on probation. 70% cancellation destroys user trust.
2. **Issue SLA warning to Spice Garden.** 50% is not acceptable.
3. **Investigate Ahmed Khan's route and workload.** His deliveries average double the estimate.
4. **Launch a Karachi-specific quality drive.** Most problems are city-specific, not platform-wide.
5. **Promote top performers.** Chai Dhaba and The Burger Co have 0% cancellation — feature them.

---

## SQL Concepts Covered in This Project

| Concept | Where it appears |
|---|---|
| `CREATE TABLE` | Schema file |
| `FOREIGN KEY` | All 4 dependent tables |
| `INSERT INTO` | Data file |
| `JOIN` | Queries 1, 2, 3, 5, 6, 7, 8, 9 |
| `LEFT JOIN` | Queries 1, 2 |
| `GROUP BY` | Queries 2, 3, 4, 5, 6, 7, 8, 9 |
| `HAVING` | Query 3 |
| `CASE WHEN` | Queries 2, 3, 5, 7, 10 |
| `Subquery` | Queries 4, 9 |
| `CTE (WITH)` | Queries 6, 7 |
| `ROUND`, `AVG`, `SUM`, `COUNT` | Throughout |
| `COALESCE` | Query 7 |
| `ORDER BY`, `LIMIT` | Throughout |
