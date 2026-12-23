# blinkit-ops
Blinkit Operations SQL Assignment
File 1: queries.sql
-- A4a
SELECT COUNT(*) AS orphan_orders_count
FROM orders o
LEFT JOIN dark_stores ds ON o.store_id = ds.store_id
WHERE ds.store_id IS NULL;

-- A4b
SELECT 
    ds.store_id, 
    ds.store_name, 
    COUNT(o.order_id) AS order_count
FROM dark_stores ds
LEFT JOIN orders o ON ds.store_id = o.store_id
GROUP BY ds.store_id, ds.store_name
ORDER BY order_count ASC, ds.store_id ASC;

-- A4c
SELECT 
    ds.store_id, 
    ds.store_name, 
    COUNT(*) AS row_count
FROM dark_stores ds
LEFT JOIN orders o ON ds.store_id = o.store_id
GROUP BY ds.store_id, ds.store_name
ORDER BY row_count ASC, ds.store_id ASC;

-- A5
START TRANSACTION;

SELECT COUNT(*) AS store_16_week_8_orders
FROM orders
WHERE store_id = 16 AND order_week = 8;

DELETE FROM orders
WHERE store_id = 16 AND order_week = 8;

SELECT COUNT(*) AS total_orders_after_delete
FROM orders;

ROLLBACK;

SELECT COUNT(*) AS total_orders_after_rollback
FROM orders;

-- C1
SELECT 
    c.city, 
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct,
    ROUND(AVG(o.delivery_minutes), 2) AS avg_delivery_minutes
FROM orders o
JOIN dark_stores ds ON o.store_id = ds.store_id
JOIN clusters c ON ds.cluster_id = c.cluster_id
GROUP BY c.city
ORDER BY c.city ASC;

-- C2
SELECT 
    o.order_hour, 
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct,
    ROUND(AVG(o.delivery_minutes), 2) AS avg_delivery_minutes
FROM orders o
GROUP BY o.order_hour
ORDER BY o.order_hour ASC;

-- C3
SELECT 
    c.cluster_name, 
    c.city, 
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct,
    ROUND(AVG(o.delivery_minutes), 2) AS avg_delivery_minutes
FROM orders o
JOIN dark_stores ds ON o.store_id = ds.store_id
JOIN clusters c ON ds.cluster_id = c.cluster_id
GROUP BY c.cluster_id, c.cluster_name, c.city
ORDER BY compliance_pct ASC, c.cluster_name ASC;

-- C4
SELECT 
    cat.category_name, 
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct,
    ROUND(AVG(o.delivery_minutes), 2) AS avg_delivery_minutes
FROM orders o
JOIN categories cat ON o.category_id = cat.category_id
GROUP BY cat.category_id, cat.category_name
ORDER BY compliance_pct ASC, cat.category_name ASC;

-- C5
WITH cell_stats AS (
    SELECT 
        c.cluster_name, 
        o.day_part, 
        COUNT(*) AS orders,
        ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct
    FROM orders o
    JOIN dark_stores ds ON o.store_id = ds.store_id
    JOIN clusters c ON ds.cluster_id = c.cluster_id
    GROUP BY c.cluster_name, o.day_part
    HAVING COUNT(*) >= 100
),
ranked_cells AS (
    SELECT 
        cluster_name, 
        day_part, 
        orders, 
        compliance_pct,
        RANK() OVER (ORDER BY compliance_pct ASC) AS rnk
    FROM cell_stats
)
SELECT 
    cluster_name, 
    day_part, 
    orders, 
    compliance_pct, 
    rnk
FROM ranked_cells
WHERE rnk <= 3
ORDER BY rnk ASC;

-- C6
WITH cluster_stats AS (
    SELECT 
        c.city, 
        c.cluster_name, 
        COUNT(*) AS orders,
        ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct,
        RANK() OVER (
            PARTITION BY c.city 
            ORDER BY ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) ASC
        ) AS rnk
    FROM orders o
    JOIN dark_stores ds ON o.store_id = ds.store_id
    JOIN clusters c ON ds.cluster_id = c.cluster_id
    GROUP BY c.city, c.cluster_id, c.cluster_name
)
SELECT 
    city, 
    cluster_name, 
    orders, 
    compliance_pct
FROM cluster_stats
WHERE rnk = 1
ORDER BY city ASC;

-- C7
WITH store_stats AS (
    SELECT 
        ds.store_id, 
        ds.store_name, 
        COUNT(*) AS orders,
        ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct
    FROM orders o
    JOIN dark_stores ds ON o.store_id = ds.store_id
    GROUP BY ds.store_id, ds.store_name
)
SELECT 
    store_id, 
    store_name, 
    orders, 
    compliance_pct
FROM store_stats
WHERE compliance_pct < (
    SELECT ROUND(100.0 * SUM(within_10_min) / COUNT(*), 1) - 20.0
    FROM orders
)
ORDER BY compliance_pct ASC;

-- C8
SELECT 
    c.city, 
    o.order_week, 
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct
FROM orders o
JOIN dark_stores ds ON o.store_id = ds.store_id
JOIN clusters c ON ds.cluster_id = c.cluster_id
GROUP BY c.city, o.order_week
ORDER BY c.city ASC, o.order_week ASC;

-- C9
SELECT 
    c.cluster_name, 
    o.day_part, 
    COUNT(*) AS late_orders,
    SUM(o.order_value_inr) AS late_order_value_inr
FROM orders o
JOIN dark_stores ds ON o.store_id = ds.store_id
JOIN clusters c ON ds.cluster_id = c.cluster_id
WHERE o.within_10_min = 0
GROUP BY c.cluster_name, o.day_part
ORDER BY late_orders DESC
LIMIT 3;

-- C9b
SELECT COUNT(*) AS total_late_orders
FROM orders
WHERE within_10_min = 0;

-- C10a
SELECT 
    COUNT(*) AS total_rows,
    COUNT(DISTINCT order_id) AS distinct_order_id,
    COUNT(DISTINCT store_id) AS distinct_store_id,
    COUNT(DISTINCT category_id) AS distinct_category_id,
    COUNT(DISTINCT order_hour) AS distinct_order_hour,
    COUNT(DISTINCT day_part) AS distinct_day_part
FROM orders;

-- C10b
CREATE INDEX idx_orders_store_hour ON orders (store_id, order_hour);
SHOW INDEX FROM orders;

-- D1-H2
SELECT 
    CASE 
        WHEN cat.category_name = 'Fresh Produce' THEN 'Fresh Produce'
        ELSE 'All other categories'
    END AS category_group,
    COUNT(*) AS orders,
    ROUND(100.0 * SUM(o.within_10_min) / COUNT(*), 1) AS compliance_pct
FROM orders o
JOIN dark_stores ds ON o.store_id = ds.store_id
JOIN clusters c ON ds.cluster_id = c.cluster_id
JOIN categories cat ON o.category_id = cat.category_id
WHERE NOT (c.cluster_name = 'Koramangala-HSR' AND o.day_part = 'Afternoon')
GROUP BY category_group
ORDER BY category_group DESC;


File 2: README.md


# Setup and reproduction

* **Python version:** Python 3.11.9
* **MySQL version:** MySQL 8.0.36
* **Execution order:**
  1. Run `python3 generate_data.py` to generate `load_data.sql` in the repository root.
  2. Execute `schema.sql` in MySQL to create the `blinkit_ops` database and the four tables (`clusters`, `dark_stores`, `categories`, `orders`).
  3. Execute `load_data.sql` in MySQL inside the `blinkit_ops` schema to populate all four tables.
  4. Run `python3 analysis.py` to execute the Part B Python segmentation and print all required statistics.
  5. Execute `queries.sql` in MySQL to run all Part A integrity checks, Part C diagnostic queries, and the Part D hypothesis query (`-- D1-H2`).
* **Self-check output:**
  * Printed table counts: `{'clusters': 8, 'dark_stores': 17, 'categories': 6, 'orders': 4947}`
  * `SUM(delivery_minutes)`: `45822`
  * `SUM(order_value_inr)`: `1826582`

---

# Part A

### Verification Counts & Sums

| Metric | Value |
| :--- | :--- |
| `clusters` row count | 8 |
| `dark_stores` row count | 17 |
| `categories` row count | 6 |
| `orders` row count | 4947 |
| `SUM(delivery_minutes)` | 45822 |
| `SUM(order_value_inr)` | 1826582 |

### `-- A4a` — Orphan Orders Check

| orphan_orders_count |
| :--- |
| 0 |

### `-- A4b` — Store Order Counts (`COUNT(orders.order_id)`)

| store_id | store_name | order_count |
| :--- | :--- | :--- |
| 17 | Thane East Pilot DS-17 | 0 |
| 16 | Bannerghatta DS-16 | 197 |
| 8 | Mulund DS-8 | 206 |
| 7 | Thane West DS-7 | 241 |
| 15 | Electronic City DS-15 | 242 |
| 6 | Nerul DS-6 | 267 |
| 3 | Colaba DS-3 | 284 |
| 14 | MG Road DS-14 | 308 |
| 12 | Marathahalli DS-12 | 309 |
| 5 | Vashi DS-5 | 322 |
| 4 | Worli DS-4 | 331 |
| 11 | Whitefield DS-11 | 337 |
| 1 | Andheri West DS-1 | 339 |
| 10 | HSR Layout DS-10 | 352 |
| 13 | Indiranagar DS-13 | 378 |
| 2 | Bandra West DS-2 | 413 |
| 9 | Koramangala DS-9 | 421 |

* **Store with zero orders:** `store_id = 17` (**Thane East Pilot DS-17**, `0` orders).

### `-- A4c` — `COUNT(*)` vs `COUNT(orders.order_id)` Explanation

| store_id | store_name | row_count |
| :--- | :--- | :--- |
| 17 | Thane East Pilot DS-17 | 1 |
| 16 | Bannerghatta DS-16 | 197 |
| 8 | Mulund DS-8 | 206 |
| 7 | Thane West DS-7 | 241 |
| 15 | Electronic City DS-15 | 242 |
| 6 | Nerul DS-6 | 267 |
| 3 | Colaba DS-3 | 284 |
| 14 | MG Road DS-14 | 308 |
| 12 | Marathahalli DS-12 | 309 |
| 5 | Vashi DS-5 | 322 |
| 4 | Worli DS-4 | 331 |
| 11 | Whitefield DS-11 | 337 |
| 1 | Andheri West DS-1 | 339 |
| 10 | HSR Layout DS-10 | 352 |
| 13 | Indiranagar DS-13 | 378 |
| 2 | Bandra West DS-2 | 413 |
| 9 | Koramangala DS-9 | 421 |

In a `LEFT JOIN`, a store with no matching orders still produces one joined row where all columns from the `orders` table (including `orders.order_id`) are filled with `NULL`. Because `COUNT(*)` counts every joined row regardless of `NULL` values, it reports `1` for the zero-order store (`Thane East Pilot DS-17`), whereas `COUNT(orders.order_id)` ignores `NULL` values and accurately returns `0` orders.

### `-- A5` — Transaction Demonstration

```sql
START TRANSACTION;
SELECT COUNT(*) AS store_16_week_8_orders FROM orders WHERE store_id = 16 AND order_week = 8;
DELETE FROM orders WHERE store_id = 16 AND order_week = 8;
SELECT COUNT(*) AS total_orders_after_delete FROM orders;
ROLLBACK;
SELECT COUNT(*) AS total_orders_after_rollback FROM orders;
```

* **Count of store 16 orders in week 8:** `33`
* **Total orders after DELETE:** `4914`
* **Total orders after ROLLBACK:** `4947`

---

# Part B output

```text
=== TASK 1: DAY PARTS ===
Hour 6: Morning
Hour 10: Morning
Hour 11: Afternoon
Hour 15: Afternoon
Hour 16: Evening
Hour 20: Evening
Hour 21: Late night
Hour 23: Late night
Stored day_part mismatches: 0

=== TASK 2: LOOK-UPS AND ZERO-ORDER STORE ===
Store with no orders: 17 ('Thane East Pilot DS-17', 'Thane-Mulund', 'Mumbai')
Total orders loaded: 4947

=== TASK 3: REUSABLE STATISTICS FUNCTION ===
All orders stats (n, compliance_pct, mean_delivery, std_dev, mode): (4947, 76.7, 9.26, 2.08, 9)
Flag disagreements with within_10_min: 0

=== TASK 4: SEGMENT TABLES ===

--- By Order Hour ---
Segment                        | Orders | Compliance % | Mean Delivery |  Std Dev |  Mode
-----------------------------------------------------------------------------------------
6                              |     61 |        77.0% |          8.95 |     1.79 |     9
7                              |    116 |        86.2% |          8.84 |     1.60 |    10
8                              |    291 |        77.0% |          9.27 |     2.02 |     9
9                              |    391 |        73.9% |          9.32 |     2.19 |     9
10                             |    222 |        76.6% |          9.35 |     2.04 |     9
11                             |    239 |        80.3% |          9.03 |     1.88 |     9
12                             |    320 |        79.7% |          9.09 |     1.91 |     8
13                             |    363 |        77.7% |          9.08 |     2.02 |     9
14                             |    226 |        84.1% |          9.05 |     1.88 |     9
15                             |    190 |        81.6% |          9.14 |     1.65 |     9
16                             |    255 |        75.3% |          9.45 |     2.37 |    10
17                             |    273 |        74.7% |          9.49 |     2.35 |     8
18                             |    428 |        72.9% |          9.41 |     2.23 |     9
19                             |    559 |        73.2% |          9.43 |     2.25 |     9
20                             |    446 |        74.7% |          9.39 |     2.22 |     8
21                             |    306 |        75.8% |          9.23 |     1.84 |     9
22                             |    170 |        82.9% |          8.99 |     1.77 |     9
23                             |     91 |        71.4% |          9.30 |     1.95 |     9
Qualifying hour (>= 100 orders) with LOWEST compliance: Hour 18 (72.9%)
Qualifying hour (>= 100 orders) with HIGHEST compliance: Hour 7 (86.2%)

--- By Cluster Name ---
Segment                        | Orders | Compliance % | Mean Delivery |  Std Dev |  Mode
-----------------------------------------------------------------------------------------
Andheri-Bandra West            |    752 |        52.5% |         10.63 |     2.62 |    10
South Mumbai                   |    615 |        92.0% |          8.27 |     1.62 |     8
Navi Mumbai                    |    589 |        82.9% |          9.01 |     1.60 |     9
Thane-Mulund                   |    447 |        75.2% |          9.32 |     1.90 |     9
Koramangala-HSR                |    773 |        78.3% |          9.13 |     2.01 |     8
Whitefield-Marathahalli        |    646 |        67.2% |          9.85 |     2.08 |     9
Indiranagar-CBD                |    686 |        89.9% |          8.46 |     1.64 |     9
Electronic City-Bannerghatta   |    439 |        80.0% |          9.21 |     1.59 |     9

--- By Category Name ---
Segment                        | Orders | Compliance % | Mean Delivery |  Std Dev |  Mode
-----------------------------------------------------------------------------------------
Fresh Produce                  |   1158 |        73.1% |          9.41 |     2.21 |     9
Dairy and Eggs                 |    923 |        77.4% |          9.24 |     2.03 |     9
Snacks and Beverages           |   1012 |        78.3% |          9.11 |     2.09 |     9
Staples and Grains             |    779 |        76.0% |          9.31 |     1.96 |     9
Personal Care                  |    523 |        80.7% |          9.10 |     2.01 |     9
Home and Cleaning              |    552 |        77.0% |          9.36 |     2.08 |     9

--- By Day Part ---
Segment                        | Orders | Compliance % | Mean Delivery |  Std Dev |  Mode
-----------------------------------------------------------------------------------------
Morning                        |   1081 |        76.8% |          9.24 |     2.04 |     9
Afternoon                      |   1338 |        80.3% |          9.08 |     1.90 |     9
Evening                        |   1961 |        73.9% |          9.43 |     2.27 |     9
Late night                     |    567 |        77.2% |          9.17 |     1.84 |     9

=== TASK 5: CELLS AND THREE BOTTLENECK PATTERNS ===
Cluster                        | Day Part   | Orders | Compliance % | Mean Delivery |  Std Dev |  Mode
------------------------------------------------------------------------------------------------------
Andheri-Bandra West            | Morning    |    166 |        78.9% |          9.00 |     1.77 |     9
Andheri-Bandra West            | Afternoon  |    205 |        82.0% |          9.12 |     1.68 |    10
Andheri-Bandra West            | Evening    |    294 |         9.2% |         13.04 |     1.83 |    13
Andheri-Bandra West            | Late night |     87 |        79.3% |          9.14 |     1.72 |     9
South Mumbai                   | Morning    |    125 |        88.8% |          8.46 |     1.71 |     9
South Mumbai                   | Afternoon  |    174 |        94.8% |          8.10 |     1.60 |     8
South Mumbai                   | Evening    |    260 |        91.9% |          8.26 |     1.59 |     8
South Mumbai                   | Late night |     56 |        91.1% |          8.45 |     1.55 |     9
Navi Mumbai                    | Morning    |    122 |        84.4% |          9.07 |     1.50 |     9
Navi Mumbai                    | Afternoon  |    158 |        80.4% |          9.17 |     1.61 |     8
Navi Mumbai                    | Evening    |    238 |        82.8% |          8.96 |     1.60 |     9
Navi Mumbai                    | Late night |     71 |        85.9% |          8.72 |     1.65 |     9


Thane-Mulund                   | Morning    |    110 |        80.0% |          9.11 |     1.60 |     9
Thane-Mulund                   | Afternoon  |    111 |        82.9% |          8.98 |     1.67 |     9
Thane-Mulund                   | Evening    |    177 |        85.3% |          8.90 |     1.61 |     9
Thane-Mulund                   | Late night |     49 |        10.2% |         12.08 |     1.64 |    11
Koramangala-HSR                | Morning    |    172 |        88.4% |          8.79 |     1.53 |     9
Koramangala-HSR                | Afternoon  |    214 |        59.8% |          9.99 |     2.58 |     8
Koramangala-HSR                | Evening    |    293 |        83.6% |          8.78 |     1.73 |     8
Koramangala-HSR                | Late night |     94 |        85.1% |          8.94 |     1.43 |     8
Whitefield-Marathahalli        | Morning    |    151 |        23.8% |         11.90 |     2.22 |    12
Whitefield-Marathahalli        | Afternoon  |    174 |        79.3% |          9.22 |     1.63 |     9
Whitefield-Marathahalli        | Evening    |    247 |        81.0% |          9.26 |     1.57 |    10
Whitefield-Marathahalli        | Late night |     74 |        81.1% |          9.09 |     1.47 |     9
Indiranagar-CBD                | Morning    |    156 |        92.3% |          8.29 |     1.54 |     8
Indiranagar-CBD                | Afternoon  |    177 |        91.0% |          8.55 |     1.62 |     9
Indiranagar-CBD                | Evening    |    271 |        89.7% |          8.45 |     1.66 |     8
Indiranagar-CBD                | Late night |     82 |        84.1% |          8.61 |     1.77 |     8
Electronic City-Bannerghatta   | Morning    |     79 |        82.3% |          9.22 |     1.65 |     9
Electronic City-Bannerghatta   | Afternoon  |    125 |        76.0% |          9.34 |     1.63 |     9
Electronic City-Bannerghatta   | Evening    |    181 |        81.8% |          9.10 |     1.58 |     9
Electronic City-Bannerghatta   | Late night |     54 |        79.6% |          9.24 |     1.43 |     9
Total qualifying cells (>= 100 orders): 23
Top 3 Bottleneck Patterns (Rank Order):
Rank 1: Andheri-Bandra West - Evening | Orders: 294 | Compliance: 9.2% | Late Orders: 267
Rank 2: Whitefield-Marathahalli - Morning | Orders: 151 | Compliance: 23.8% | Late Orders: 115
Rank 3: Koramangala-HSR - Afternoon | Orders: 214 | Compliance: 59.8% | Late Orders: 86
Lowest-compliance NON-qualifying cell (< 100 orders): Thane-Mulund - Late night | Orders: 49 | Compliance: 10.2%
=== TASK 7: STAGE AND CATEGORY DIAGNOSIS ===
Overall Mean Pick: 3.86 min | Overall Mean Ride: 5.40 min
--- Bottleneck Rank 1: Andheri-Bandra West (Evening) ---
Mean Pick: 7.59 (excess: +3.73) | Mean Ride: 5.45 (excess: +0.05) -> Stage: picking
Category: Fresh Produce          | Orders:  71 | Compliance:   9.9% | Gap:  -0.7 pp
Category: Dairy and Eggs         | Orders:  46 | Compliance:   6.5% | Gap:  +2.7 pp
Category: Snacks and Beverages   | Orders:  61 | Compliance:   6.6% | Gap:  +2.6 pp
Category: Staples and Grains     | Orders:  44 | Compliance:   9.1% | Gap:  +0.1 pp
Category: Personal Care          | Orders:  36 | Compliance:  11.1% | Gap:  -1.9 pp
Category: Home and Cleaning      | Orders:  36 | Compliance:  13.9% | Gap:  -4.7 pp
category-driven: no
--- Bottleneck Rank 2: Whitefield-Marathahalli (Morning) ---
Mean Pick: 3.58 (excess: -0.28) | Mean Ride: 8.32 (excess: +2.92) -> Stage: riding
Category: Fresh Produce          | Orders:  37 | Compliance:  29.7% | Gap:  -5.9 pp
Category: Dairy and Eggs         | Orders:  34 | Compliance:  20.6% | Gap:  +3.2 pp
Category: Snacks and Beverages   | Orders:  34 | Compliance:  20.6% | Gap:  +3.2 pp
category-driven: no
--- Bottleneck Rank 3: Koramangala-HSR (Afternoon) ---
Mean Pick: 4.83 (excess: +0.97) | Mean Ride: 5.16 (excess: -0.25) -> Stage: picking
Category: Fresh Produce          | Orders:  71 | Compliance:   8.5% | Gap: +51.3 pp
Category: Dairy and Eggs         | Orders:  32 | Compliance:  90.6% | Gap: -30.8 pp
Category: Snacks and Beverages   | Orders:  42 | Compliance:  88.1% | Gap: -28.3 pp
Category: Staples and Grains     | Orders:  24 | Compliance:  75.0% | Gap: -15.2 pp
Category: Personal Care          | Orders:  20 | Compliance:  95.0% | Gap: -35.2 pp
Category: Home and Cleaning      | Orders:  25 | Compliance:  76.0% | Gap: -16.2 pp
category-driven: yes
-> Fresh Produce mean pick_minutes: 7.52 vs other orders in cell: 3.49
=== TASK 8: CITY DECLINE (ALL VS OUTSIDE BOTTLENECKS) ===
City: Mumbai
All orders:               Weeks 1-2: n= 574, comp= 80.8% | Weeks 7-8: n= 639, comp= 66.7% | Fall: +14.1 pp
Outside 3 bottlenecks:    Weeks 1-2: n= 512, comp= 87.7% | Weeks 7-8: n= 547, comp= 77.5% | Fall: +10.2 pp
City: Bengaluru
All orders:               Weeks 1-2: n= 562, comp= 84.9% | Weeks 7-8: n= 698, comp= 72.6% | Fall: +12.3 pp
Outside 3 bottlenecks:    Weeks 1-2: n= 475, comp= 89.1% | Weeks 7-8: n= 590, comp= 78.0% | Fall: +11.1 pp
```

Task 6 — Python vs. SQL Reconciliation Table


cell	orders (Python)	orders (SQL)	compliance % (Python)	compliance % (SQL)	late orders (Python)	late orders (SQL)	match (yes/no)
Andheri-Bandra West – Evening	294	294	9.2%	9.2%	267	267	yes
Whitefield-Marathahalli – Morning	151	151	23.8%	23.8%	115	115	yes
Koramangala-HSR – Afternoon	214	214	59.8%	59.8%	86	86	yes

Task 6 — Python vs. SQL Reconciliation TableExport to Sheets

Part C


-- C1


city	orders	compliance_pct	avg_delivery_minutes
Bengaluru	2544	78.9	9.15
Mumbai	2403	74.3	9.39

-- C2


order_hour	orders	compliance_pct	avg_delivery_minutes
6	61	77.0	8.95
7	116	86.2	8.84
8	291	77.0	9.27
9	391	73.9	9.32
10	222	76.6	9.35
11	239	80.3	9.03
12	320	79.7	9.09
13	363	77.7	9.08
14	226	84.1	9.05
15	190	81.6	9.14
16	255	75.3	9.45
17	273	74.7	9.49
18	428	72.9	9.41
19	559	73.2	9.43
20	446	74.7	9.39
21	306	75.8	9.23
22	170	82.9	8.99
23	91	71.4	9.30

-- C3


cluster_name	city	orders	compliance_pct	avg_delivery_minutes
Andheri-Bandra West	Mumbai	752	52.5	10.63
Whitefield-Marathahalli	Bengaluru	646	67.2	9.85
Thane-Mulund	Mumbai	447	75.2	9.32
Koramangala-HSR	Bengaluru	773	78.3	9.13
Electronic City-Bannerghatta	Bengaluru	439	80.0	9.21
Navi Mumbai	Mumbai	589	82.9	9.01
Indiranagar-CBD	Bengaluru	686	89.9	8.46
South Mumbai	Mumbai	615	92.0	8.27

-- C4


category_name	orders	compliance_pct	avg_delivery_minutes
Fresh Produce	1158	73.1	9.41
Staples and Grains	779	76.0	9.31
Home and Cleaning	552	77.0	9.36
Dairy and Eggs	923	77.4	9.24
Snacks and Beverages	1012	78.3	9.11
Personal Care	523	80.7	9.10

-- C5


cluster_name	day_part	orders	compliance_pct	rnk
Andheri-Bandra West	Evening	294	9.2	1
Whitefield-Marathahalli	Morning	151	23.8	2
Koramangala-HSR	Afternoon	214	59.8	3

-- C6


city	cluster_name	orders	compliance_pct
Bengaluru	Whitefield-Marathahalli	646	67.2
Mumbai	Andheri-Bandra West	752	52.5

-- C7


store_id	store_name	orders	compliance_pct
1	Andheri West DS-1	339	52.2
2	Bandra West DS-2	413	52.2

-- C8


city	order_week	orders	compliance_pct
Bengaluru	1	273	85.0
Bengaluru	2	289	84.8
Bengaluru	3	296	83.1
Bengaluru	4	302	78.5
Bengaluru	5	339	80.2
Bengaluru	6	347	77.2
Bengaluru	7	343	72.6
Bengaluru	8	355	72.7
Mumbai	1	287	83.6
Mumbai	2	287	78.0
Mumbai	3	297	75.8
Mumbai	4	308	75.6
Mumbai	5	288	74.7
Mumbai	6	297	74.7
Mumbai	7	317	62.8
Mumbai	8	322	70.5

-- C9


cluster_name	day_part	late_orders	late_order_value_inr
Andheri-Bandra West	Evening	267	100062
Whitefield-Marathahalli	Morning	115	39178
Koramangala-HSR	Afternoon	86	28377

-- C9b


total_late_orders
1155

-- C10


(a) Distinct Counts & Selectivity


total_rows	distinct_order_id	distinct_store_id	distinct_category_id	distinct_order_hour	distinct_day_part
4947	4947	16	6	18	4

(a) Distinct Counts & SelectivityExport to Sheets

Column	Distinct Values	Total Rows	Selectivity (distinct ÷ total)
order_id	4947	4947	1.0000
store_id	16	4947	0.0032
category_id	6	4947	0.0012
order_hour	18	4947	0.0036
day_part	4	4947	0.0008

Table 13Export to Sheets
Among store_id, category_id, order_hour, and day_part, day_part has the lowest selectivity at 0.0008 (only 4 distinct values across 4,947 rows), making it the worst choice as a stand-alone index. A low-selectivity column is a poor stand-alone index because any filter matches a huge fraction of the table (roughly 25% of rows for day_part), so the optimizer skips the index and performs a full table scan rather than paying the overhead of random index-to-table lookups. Because store_id (0.0032) and order_hour (0.0036) also have low selectivity individually, creating the composite index in (b) is justified by narrowing rows through their combined pair in filters rather than either column alone.

(b) SHOW INDEX FROM orders (idx_orders_store_hour)


Key_name	Seq_in_index	Column_name
idx_orders_store_hour	1	store_id
idx_orders_store_hour	2	order_hour

(b) SHOW INDEX FROM orders (idx_orders_store_hour)Export to Sheets

(c) Filter Evaluation

• SELECT * FROM orders WHERE store_id = 5: Yes, idx_orders_store_hour can serve this filter efficiently because store_id is the leftmost leading column (Seq_in_index = 1) of the composite index.
• SELECT * FROM orders WHERE store_id = 5 AND order_hour = 19: Yes, idx_orders_store_hour serves this filter most efficiently because it matches both index columns in left-to-right order (store_id first, then order_hour).
• SELECT * FROM orders WHERE order_hour = 19: No, idx_orders_store_hour cannot serve this filter efficiently via an index lookup because MySQL B-tree composite indexes are ordered left-to-right and order_hour is the second column (Seq_in_index = 2) without a leading equality filter on store_id.

D1 — Diagnosis


Pattern Table


rank	cluster	city	day part	orders	compliance %	late orders	share of all late orders (%)	slow stage	category-driven
1	Andheri-Bandra West	Mumbai	Evening	294	9.2%	267	23.1%	picking	no
2	Whitefield-Marathahalli	Bengaluru	Morning	151	23.8%	115	10.0%	riding	no
3	Koramangala-HSR	Bengaluru	Afternoon	214	59.8%	86	7.4%	picking	yes

Pattern TableExport to Sheets

Hypothesis Tests


H1

• Hypothesis: In each of the three bottleneck patterns the delay comes from one stage only.
• Test: Part B Task 7 (analysis.py stage excess calculation against overall means of 3.86 min pick and 5.40 min ride).
• Numbers:
	• Rank 1 (Andheri-Bandra West – Evening): pick excess = +3.73 min (>= 0.5), ride excess = +0.05 min (< 0.5).
	• Rank 2 (Whitefield-Marathahalli – Morning): pick excess = -0.28 min (< 0.5), ride excess = +2.92 min (>= 0.5).
	• Rank 3 (Koramangala-HSR – Afternoon): pick excess = +0.97 min (>= 0.5), ride excess = -0.25 min (< 0.5).
• Verdict: Confirmed for all three patterns (Rank 1: Confirmed; Rank 2: Confirmed; Rank 3: Confirmed).
• Interpretation: Each bottleneck is driven by a single distinct operational stage—store picking in Andheri-Bandra West (Evening) and Koramangala-HSR (Afternoon), and last-mile riding in Whitefield-Marathahalli (Morning)—allowing targeted single-stage interventions.

H2

• Hypothesis: Fresh Produce orders are slow in every cluster, not in one place only.
• Test: -- D1-H2 in queries.sql (comparing Fresh Produce vs. all other categories outside the Koramangala-HSR – Afternoon cell).
• Pasted Query Output (-- D1-H2):

category_group	orders	compliance_pct
Fresh Produce	1087	77.4
All other categories	3646	77.4

H2Export to Sheets
• Numbers: Outside Koramangala-HSR – Afternoon, Fresh Produce compliance is 77.4% (1,087 orders) and all other categories combined are 77.4% (3,646 orders), a difference of 0.0 percentage points (under 2 points).
• Verdict: Rejected
• Interpretation: Fresh Produce performs identically to every other category across the rest of the network, proving that its severe slowdown is isolated strictly to Koramangala-HSR during Afternoon hours rather than being a system-wide handling issue.

H3

• Hypothesis: The three bottleneck patterns explain the fall in compliance between weeks 1–2 and weeks 7–8 in both cities.
• Test: Part B Task 8 (analysis.py comparing weeks 1–2 vs. weeks 7–8 compliance for all city orders vs. orders outside the three bottleneck patterns).
• Numbers:
	• Mumbai: All orders fell by 14.1 percentage points (80.8% in weeks 1–2 to 66.7% in weeks 7–8); outside the three patterns, compliance still fell by 10.2 percentage points (87.7% to 77.5%, removing 3.9 points of the fall).
	• Bengaluru: All orders fell by 12.3 percentage points (84.9% in weeks 1–2 to 72.6% in weeks 7–8); outside the three patterns, compliance still fell by 11.1 percentage points (89.1% to 78.0%, removing 1.2 points of the fall).
• Verdict: Rejected for both cities (Mumbai: Rejected; Bengaluru: Rejected; both residual falls are >= 5 percentage points).
• Interpretation: Removing the three bottleneck cells eliminates 3.9 percentage points of Mumbai's decline and 1.2 percentage points of Bengaluru's decline, leaving substantial network-wide drops (10.2 pp and 11.1 pp) driven by gradual store pick-time drift across all clusters that fixing only these three cells will not resolve.

Diagnosis Summary

Three cluster-day-part cells account for 13.3% of all network orders (659 of 4,947) but generate 40.5% of all late orders (468 of 1,155). The worst bottleneck is Andheri-Bandra West (Evening) at 9.2% compliance (267 late orders), caused entirely by slow in-store picking (+3.73 min excess) across all product categories. Second is Whitefield-Marathahalli (Morning) at 23.8% compliance (115 late orders), driven by slow rider transit (+2.92 min excess) across all categories. Third is Koramangala-HSR (Afternoon) at 59.8% compliance (86 late orders), caused by slow picking (+0.97 min excess) that is strictly category-driven by Fresh Produce (8.5% compliance and 7.52 min average pick time vs. 85.3% compliance and 3.49 min pick time for other categories in that cell). While fixing these three cells will recover over 40% of current late deliveries, network-wide compliance outside these cells also declined by 10.2 percentage points in Mumbai and 11.1 percentage points in Bengaluru between weeks 1–2 and 7–8, indicating broader baseline picking slowdowns that require ongoing capacity monitoring.

D2 — Dashboard specification


Dashboard Title: Regional Ops Review


Sheet 1: Weekly compliance by city

• Chart type: Line chart
• Fields & Roles:
	• order_week — Dimension
	• city — Dimension
	• compliance_pct — Measure
• Axis & Encoding Mapping: Horizontal axis = order_week (weeks 1 to 8); Vertical axis = compliance_pct (%); Colour = city (two distinct coloured lines: Bengaluru and Mumbai).
• Supplying Query: C8
• Displayed Values Table:

city	order_week	orders	compliance_pct
Bengaluru	1	273	85.0
Bengaluru	2	289	84.8
Bengaluru	3	296	83.1
Bengaluru	4	302	78.5
Bengaluru	5	339	80.2
Bengaluru	6	347	77.2
Bengaluru	7	343	72.6
Bengaluru	8	355	72.7
Mumbai	1	287	83.6
Mumbai	2	287	78.0
Mumbai	3	297	75.8
Mumbai	4	308	75.6
Mumbai	5	288	74.7
Mumbai	6	297	74.7
Mumbai	7	317	62.8
Mumbai	8	322	70.5

Sheet 1: Weekly compliance by cityExport to Sheets
• Ops Director Conclusion: Both cities exhibit a steady multi-week downward trend in 10-minute compliance—falling over 12 percentage points from Week 1 to Week 8—with Mumbai experiencing a sharp acute dip in Week 7 (62.8%).

Sheet 2: Compliance by hour

• Chart type: Bar chart
• Fields & Roles:
	• order_hour — Dimension
	• compliance_pct — Measure
• Axis & Encoding Mapping: Horizontal axis = order_hour (hours 6 through 23); Vertical axis = compliance_pct (%).
• Supplying Query: C2
• Displayed Values Table:

order_hour	orders	compliance_pct	avg_delivery_minutes
6	61	77.0	8.95
7	116	86.2	8.84
8	291	77.0	9.27
9	391	73.9	9.32
10	222	76.6	9.35
11	239	80.3	9.03
12	320	79.7	9.09
13	363	77.7	9.08
14	226	84.1	9.05
15	190	81.6	9.14
16	255	75.3	9.45
17	273	74.7	9.49
18	428	72.9	9.41
19	559	73.2	9.43
20	446	74.7	9.39
21	306	75.8	9.23
22	170	82.9	8.99
23	91	71.4	9.30

Sheet 2: Compliance by hourExport to Sheets
• Ops Director Conclusion: Compliance degrades noticeably during the morning commute peak (hours 8–10, dipping to 73.9% at 09:00) and throughout the high-volume evening rush (hours 16–20, bottoming out at 72.9% at 18:00), whereas early morning (07:00) and mid-afternoon (14:00) maintain strong performance above 84%.

Sheet 3: Cluster by day-part heat map

• Chart type: Heat map
• Fields & Roles:
	• cluster_name — Dimension
	• day_part — Dimension
	• compliance_pct — Measure
	• orders — Measure
	• low_volume_flag (orders < 100) — Dimension
• Axis & Encoding Mapping: Rows (Vertical axis) = cluster_name (8 clusters); Columns (Horizontal axis) = day_part (Morning, Afternoon, Evening, Late night); Colour intensity = compliance_pct (diverging/sequential scale from low red to high green); Text label inside each cell = compliance_pct and orders count, with an asterisk (*) marking non-qualifying cells where orders < 100.
• Supplying Data: All 32 cells from Part B Task 5 (analysis.py).
• Displayed Values Table (* marks cells with fewer than 100 orders):

Cluster	Morning	Afternoon	Evening	Late night
Andheri-Bandra West	78.9% (166)	82.0% (205)	9.2% (294)	79.3% (87)*
South Mumbai	88.8% (125)	94.8% (174)	91.9% (260)	91.1% (56)*
Navi Mumbai	84.4% (122)	80.4% (158)	82.8% (238)	85.9% (71)*
Thane-Mulund	80.0% (110)	82.9% (111)	85.3% (177)	10.2% (49)*
Koramangala-HSR	88.4% (172)	59.8% (214)	83.6% (293)	85.1% (94)*
Whitefield-Marathahalli	23.8% (151)	79.3% (174)	81.0% (247)	81.1% (74)*
Indiranagar-CBD	92.3% (156)	91.0% (177)	89.7% (271)	84.1% (82)*
Electronic City-Bannerghatta	82.3% (79)*	76.0% (125)	81.8% (181)	79.6% (54)*

Sheet 3: Cluster by day-part heat mapExport to Sheets
• Ops Director Conclusion: Severe service failures are highly localized to three high-volume cells—Andheri-Bandra West Evening (9.2%), Whitefield-Marathahalli Morning (23.8%), and Koramangala-HSR Afternoon (59.8%)—plus a low-volume Late-night rider bottleneck in Thane-Mulund (10.2%, 49 orders*), while the rest of the network operates reliably between 76% and 95%.

Sheet 4: Where the late orders come from

• Chart type: Pie chart
• Fields & Roles:
	• segment_group (3 bottleneck patterns + "All other cells") — Dimension
	• late_orders — Measure
	• share_of_late_orders_pct — Measure
• Axis & Encoding Mapping: Segments (slices) = 4 categories (Andheri-Bandra West – Evening, Whitefield-Marathahalli – Morning, Koramangala-HSR – Afternoon, and All other cells); Wedge size = late_orders; Data label = share_of_late_orders_pct (%) and late_orders count.
• Supplying Queries: C9 and C9b (All other cells late orders = 1155 - (267 + 115 + 86) = 687).
• Displayed Values Table:

Segment	late_orders	share_of_late_orders_pct
Andheri-Bandra West – Evening	267	23.1%
Whitefield-Marathahalli – Morning	115	10.0%
Koramangala-HSR – Afternoon	86	7.4%
All other cells (29 cells combined)	687	59.5%
Total	1155	100.0%

Sheet 4: Where the late orders come fromExport to Sheets
• Ops Director Conclusion: Just three cluster-day-part cells out of 32 generate 40.5% (468 of 1,155) of all late deliveries across the network, led by Andheri-Bandra West Evening alone at 23.1%.

D3 — Prioritised fixes


Derivation of Baseline Target (B)

• Orders outside the three bottleneck patterns: 4947 - (294 + 151 + 214) = 4288 orders.
• Compliant orders outside the three bottleneck patterns: 3792 - (27 + 36 + 128) = 3601 orders.
• Baseline compliance (B): ROUND(100.0 * 3601 / 4288, 1) = 84.0%.

Prioritised Action Plan


priority	target cell	evidence	concrete action	target and expected gain	effort	side-effect or risk	how success will be verified
1	Andheri-Bandra West – Evening (Mumbai)	Picking-driven (+3.73 min pick excess: 7.59 min vs. 3.86 min network mean; ride excess +0.05 min). Not category-driven (all 6 categories have 6.5%–13.9% compliance, max gap +2.7 pp). Current compliance: 9.2% (294 orders, 267 late).	Add 3 dedicated evening-shift pickers (16:00–21:00) split across Andheri West DS-1 (currently 4 pickers) and Bandra West DS-2 (currently 5 pickers) and pre-stage top-moving evening SKUs near packing stations.	Target: 84.0% compliance. Expected gain: 294 × (84.0 - 9.2) ÷ 100 = 219.91 -> 220 late orders recovered.	Medium — Hiring or shifting part-time evening store staff across two dark stores takes 1–2 weeks of roster adjustment without requiring physical warehouse expansion.	Over-staffing during slower late-evening tail hours (20:00–21:00) could raise unit labour cost per order if evening demand fluctuates.	Re-run SQL C5 (and Part B Task 7); verify Andheri-Bandra West – Evening compliance rises to >= 84.0% and pick excess drops below +0.5 min.
2	Whitefield-Marathahalli – Morning (Bengaluru)	Riding-driven (+2.92 min ride excess: 8.32 min vs. 5.40 min network mean; pick excess -0.28 min). Not category-driven (Fresh Produce 29.7%, Dairy 20.6%, Snacks 20.6%; max gap +3.2 pp). Current compliance: 23.8% (151 orders, 115 late).	Increase morning peak rider fleet allocation (08:00–10:30) at Whitefield DS-11 and Marathahalli DS-12 via surge incentives and temporarily tighten the morning delivery polygon radius around IT-corridor traffic bottlenecks.	Target: 84.0% compliance. Expected gain: 151 × (84.0 - 23.8) ÷ 100 = 90.90 -> 91 late orders recovered.	High — Onboarding peak-hour riders in congested Bengaluru tech corridors and redrawing live geofenced delivery polygons requires ongoing incentive spend and ops-routing coordination.	Tightening the morning delivery radius may reduce total morning order volume from fringe apartment complexes, while surge incentives compress unit margins.	Re-run SQL C5 (and Part B Task 7); verify Whitefield-Marathahalli – Morning compliance reaches >= 84.0% and ride excess drops below +0.5 min.
3	Koramangala-HSR – Afternoon (Bengaluru)	Picking-driven & Category-driven (+0.97 min pick excess: 4.83 min vs. 3.86 min mean; ride excess -0.25 min). Fresh Produce compliance is 8.5% (71 orders, gap +51.3 pp, pick time 7.52 min vs. 3.49 min for other categories). Current compliance: 59.8% (214 orders, 86 late).	Assign a dedicated Fresh Produce picker and pre-weigh/pre-pack top produce SKUs prior to 11:00 at Koramangala DS-9 and HSR Layout DS-10 during the 11:00–15:00 lunch-prep rush.	Target: 84.0% compliance. Expected gain: 214 × (84.0 - 59.8) ÷ 100 = 51.79 -> 52 late orders recovered.	Low — Reassigning one existing afternoon picker to a dedicated produce station and pre-bagging produce before 11:00 uses current headcount and can be implemented immediately.	Pre-packing Fresh Produce too early in the morning risks minor quality/freshness complaints or shrinkage if afternoon demand underperforms forecasts.	Re-run Part B Task 7 (and SQL C5); verify Fresh Produce pick time in Koramangala-HSR – Afternoon drops from 7.52 min toward ~3.5 min and cell compliance reaches >= 84.0%.



