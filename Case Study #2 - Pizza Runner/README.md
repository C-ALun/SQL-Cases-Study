# Data Cleaning & Transformation

## Table: customer_orders
- In the `exlcusions`column, there are missing/blank spaces values.
- In the `extras`column, there are missing/blank spaces values.

| order_id | customer_id | pizza_id | exclusions | extras | order_time          |
|----------|-------------|----------|------------|--------|---------------------|
| 1        | 101         | 1        |            |        | 2021-01-01 18:05:02 |
| 2        | 101         | 1        |            |        | 2021-01-01 19:00:52 |
| 3        | 102         | 1        |            |        | 2021-01-02 23:51:23 |
| 3        | 102         | 2        |            | NaN    | 2021-01-02 23:51:23 |
| 4        | 103         | 1        | 4          |        | 2021-01-04 13:23:46 |
| 4        | 103         | 1        | 4          |        | 2021-01-04 13:23:46 |
| 4        | 103         | 2        | 4          |        | 2021-01-04 13:23:46 |
| 5        | 104         | 1        | null       | 1      | 2021-01-08 21:00:29 |
| 6        | 101         | 2        | null       | null   | 2021-01-08 21:03:13 |
| 7        | 105         | 2        | null       | 1      | 2021-01-08 21:20:29 |
| 8        | 102         | 1        | null       | null   | 2021-01-09 23:54:33 |
| 9        | 103         | 1        | 4          | 1, 5   | 2021-01-10 11:22:59 |
| 10       | 104         | 1        | null       | null   | 2021-01-11 18:34:49 |
| 10       | 104         | 1        | 2, 6       | 1, 4   | 2021-01-11 18:34:49 |

**Schema (PostgreSQL v13)**

    CREATE SCHEMA pizza_runner;
    
    SET search_path = pizza_runner;
    
    
    -- =========================================
    -- TABLE 1: runners
    -- =========================================
    
    CREATE TABLE runners (
        runner_id INTEGER,
        registration_date DATE
    );
    
    INSERT INTO runners
        (runner_id, registration_date)
    VALUES
        ('1', '2021-01-01'),
        ('2', '2021-01-03'),
        ('3', '2021-01-08'),
        ('4', '2021-01-15');
    
    
    -- =========================================
    -- TABLE 2: customer_orders
    -- =========================================
    
    CREATE TABLE customer_orders (
        order_id INTEGER,
        customer_id INTEGER,
        pizza_id INTEGER,
        exclusions VARCHAR(4),
        extras VARCHAR(4),
        order_time TIMESTAMP
    );
    
    INSERT INTO customer_orders
        (order_id, customer_id, pizza_id, exclusions, extras, order_time)
    VALUES
        ('1', '101', '1', '', '', '2021-01-01 18:05:02'),
        ('2', '101', '1', '', '', '2021-01-01 19:00:52'),
        ('3', '102', '1', '', '', '2021-01-02 23:51:23'),
        ('3', '102', '2', '', 'NaN', '2021-01-02 23:51:23'),
        ('4', '103', '1', '4', '', '2021-01-04 13:23:46'),
        ('4', '103', '1', '4', '', '2021-01-04 13:23:46'),
        ('4', '103', '2', '4', '', '2021-01-04 13:23:46'),
        ('5', '104', '1', 'null', '1', '2021-01-08 21:00:29'),
        ('6', '101', '2', 'null', 'null', '2021-01-08 21:03:13'),
        ('7', '105', '2', 'null', '1', '2021-01-08 21:20:29'),
        ('8', '102', '1', 'null', 'null', '2021-01-09 23:54:33'),
        ('9', '103', '1', '4', '1, 5', '2021-01-10 11:22:59'),
        ('10', '104', '1', 'null', 'null', '2021-01-11 18:34:49'),
        ('10', '104', '1', '2, 6', '1, 4', '2021-01-11 18:34:49');
    
    CREATE TEMP TABLE customer_orders_temp AS
    SELECT order_id,
    		customer_id,
            pizza_id,
            CASE
            	WHEN exclusions IN ('', 'null', 'NaN', ' ') THEN NULL
                ELSE exclusions
            END AS exclusions,
                    CASE
            	WHEN extras IN ('', 'null', 'NaN', ' ') THEN NULL
                ELSE extras
            END AS extras,
            order_time
    FROM customer_orders;
    
    
    -- =========================================
    -- TABLE 3: runner_orders
    -- =========================================
    
    CREATE TABLE runner_orders (
        order_id INTEGER,
        runner_id INTEGER,
        pickup_time VARCHAR(19),
        distance VARCHAR(7),
        duration VARCHAR(10),
        cancellation VARCHAR(23)
    );
    
    INSERT INTO runner_orders
        (order_id, runner_id, pickup_time, distance, duration, cancellation)
    VALUES
        ('1', '1', '2021-01-01 18:15:34', '20km', '32 minutes', ''),
        ('2', '1', '2021-01-01 19:10:54', '20km', '27 minutes', ''),
        ('3', '1', '2021-01-03 00:12:37', '13.4km', '20 mins', 'NaN'),
        ('4', '2', '2021-01-04 13:53:03', '23.4', '40', 'NaN'),
        ('5', '3', '2021-01-08 21:10:57', '10', '15', 'NaN'),
        ('6', '3', 'null', 'null', 'null', 'Restaurant Cancellation'),
        ('7', '2', '2020-01-08 21:30:45', '25km', '25mins', 'null'),
        ('8', '2', '2020-01-10 00:15:02', '23.4 km', '15 minute', 'null'),
        ('9', '2', 'null', 'null', 'null', 'Customer Cancellation'),
        ('10', '1', '2020-01-11 18:50:20', '10km', '10minutes', 'null');
    
    CREATE TEMP TABLE runner_orders_temp AS
    SELECT order_id,
    		runner_id,
            CASE
                WHEN pickup_time IN ('null') THEN NULL
                ELSE pickup_time
        	END AS pickup_time,
            CASE
            	WHEN distance IN ('null') THEN NULL
            	WHEN distance LIKE '%km' THEN TRIM('km' from distance)
              	ELSE distance
            END AS distance,
            CASE
            	WHEN duration IN ('null') THEN NULL
            	WHEN duration LIKE '%minutes' THEN TRIM('minutes' from duration)
    			WHEN duration LIKE '%mins' THEN TRIM('mins' FROM duration)
                WHEN duration LIKE '%minute' THEN TRIM('minute' FROM duration)
                ELSE duration
            END AS duration,
            CASE
            	WHEN cancellation IN ('null', '', 'NaN') THEN NULL
                ELSE cancellation
            END AS cancellation
    FROM runner_orders;
    
    ALTER TABLE runner_orders_temp
    ALTER COLUMN pickup_time TYPE TIMESTAMP
    	USING pickup_time::TIMESTAMP,
    ALTER COLUMN distance TYPE FLOAT
    	USING distance::FLOAT,
    ALTER COLUMN duration TYPE INT
    	USING duration::INT;
    
    -- =========================================
    -- TABLE 4: pizza_names
    -- =========================================
    
    CREATE TABLE pizza_names (
        pizza_id INTEGER,
        pizza_name TEXT
    );
    
    INSERT INTO pizza_names
        (pizza_id, pizza_name)
    VALUES
        ('1', 'Meat Lovers'),
        ('2', 'Vegetarian');
    
    
    -- =========================================
    -- TABLE 5: pizza_recipes
    -- =========================================
    
    CREATE TABLE pizza_recipes (
        pizza_id INTEGER,
        toppings TEXT
    );
    
    INSERT INTO pizza_recipes
        (pizza_id, toppings)
    VALUES
        ('1', '1, 2, 3, 4, 5, 6, 8, 10'),
        ('2', '4, 6, 7, 9, 11, 12');
    
    
    -- =========================================
    -- TABLE 6: pizza_toppings
    -- =========================================
    
    CREATE TABLE pizza_toppings (
        topping_id INTEGER,
        topping_name TEXT
    );
    
    INSERT INTO pizza_toppings
        (topping_id, topping_name)
    VALUES
        ('1', 'Bacon'),
        ('2', 'BBQ Sauce'),
        ('3', 'Beef'),
        ('4', 'Cheese'),
        ('5', 'Chicken'),
        ('6', 'Mushrooms'),
        ('7', 'Onions'),
        ('8', 'Pepperoni'),
        ('9', 'Peppers'),
        ('10', 'Salami'),
        ('11', 'Tomatoes'),
        ('12', 'Tomato Sauce');

---

**Query #1**

    /* --------------------
       Case Study Questions
       --------------------*/
    
    -- How many pizzas were ordered?
    -- How many unique customer orders were made?
    -- How many successful orders were delivered by each runner?
    -- How many of each type of pizza was delivered?
    -- How many Vegetarian and Meatlovers were ordered by each customer?
    -- What was the maximum number of pizzas delivered in a single order?
    -- For each customer, how many delivered pizzas had at least 1 change and how many had no changes?
    -- How many pizzas were delivered that had both exclusions and extras?
    -- What was the total volume of pizzas ordered for each hour of the day?
    -- What was the volume of orders for each day of the week?
    -- Example Query:
    
    SELECT * FROM customer_orders_temp;

| order_id | customer_id | pizza_id | exclusions | extras | order_time          |
| -------- | ----------- | -------- | ---------- | ------ | ------------------- |
| 1        | 101         | 1        |            |        | 2021-01-01 18:05:02 |
| 2        | 101         | 1        |            |        | 2021-01-01 19:00:52 |
| 3        | 102         | 1        |            |        | 2021-01-02 23:51:23 |
| 3        | 102         | 2        |            |        | 2021-01-02 23:51:23 |
| 4        | 103         | 1        | 4          |        | 2021-01-04 13:23:46 |
| 4        | 103         | 1        | 4          |        | 2021-01-04 13:23:46 |
| 4        | 103         | 2        | 4          |        | 2021-01-04 13:23:46 |
| 5        | 104         | 1        |            | 1      | 2021-01-08 21:00:29 |
| 6        | 101         | 2        |            |        | 2021-01-08 21:03:13 |
| 7        | 105         | 2        |            | 1      | 2021-01-08 21:20:29 |
| 8        | 102         | 1        |            |        | 2021-01-09 23:54:33 |
| 9        | 103         | 1        | 4          | 1, 5   | 2021-01-10 11:22:59 |
| 10       | 104         | 1        |            |        | 2021-01-11 18:34:49 |
| 10       | 104         | 1        | 2, 6       | 1, 4   | 2021-01-11 18:34:49 |

1	101	1	null	null	2021-01-01 18:05:02
2	101	1	null	null	2021-01-01 19:00:52
3	102	1	null	null	2021-01-02 23:51:23
3	102	2	null	null	2021-01-02 23:51:23
4	103	1	4	null	2021-01-04 13:23:46
4	103	1	4	null	2021-01-04 13:23:46
4	103	2	4	null	2021-01-04 13:23:46
5	104	1	null	1	2021-01-08 21:00:29
6	101	2	null	null	2021-01-08 21:03:13
7	105	2	null	1	2021-01-08 21:20:29
8	102	1	null	null	2021-01-09 23:54:33
9	103	1	4	1, 5	2021-01-10 11:22:59
10	104	1	null	null	2021-01-11 18:34:49
10	104	1	2, 6	1, 4	2021-01-11 18:34:49

# runner_orders
order_id	runner_id	pickup_time	distance	duration	cancellation
1	1	2021-01-01 18:15:34	20km	32 minutes	
2	1	2021-01-01 19:10:54	20km	27 minutes	
3	1	2021-01-03 00:12:37	13.4km	20 mins	NaN
4	2	2021-01-04 13:53:03	23.4	40	NaN
5	3	2021-01-08 21:10:57	10	15	NaN
6	3	null	null	null	Restaurant Cancellation
7	2	2020-01-08 21:30:45	25km	25mins	null
8	2	2020-01-10 00:15:02	23.4 km	15 minute	null
9	2	null	null	null	Customer Cancellation
10	1	2020-01-11 18:50:20	10km	10minutes	null

order_id	runner_id	pickup_time	distance	duration	cancellation
1	1	2021-01-01 18:15:34	20	32	null
2	1	2021-01-01 19:10:54	20	27	null
3	1	2021-01-03 00:12:37	13.4	20	null
4	2	2021-01-04 13:53:03	23.4	40	null
5	3	2021-01-08 21:10:57	10	15	null
6	3	null	null	null	Restaurant Cancellation
7	2	2020-01-08 21:30:45	25	25	null
8	2	2020-01-10 00:15:02	23.4	15	null
9	2	null	null	null	Customer Cancellation
10	1	2020-01-11 18:50:20	10	10	null

# 1. How many pizzas were ordered?

```sql
SELECT COUNT(*) AS order_count
FROM customer_orders_temp;
```
# Answer 

order_count
14

# 2. How many unique customer orders were made?

```sql
SELECT COUNT(distinct order_id) AS unique_count
FROM customer_orders;
```
# Answer
unique_count
10

# 3. How many successful orders were delivered by each runner?

```sql
SELECT runner_id, COUNT(order_id) as successful_orders
FROM runner_orders_temp
WHERE pickup_time IS NOT NULL
GROUP BY runner_id
ORDER BY runner_id;
```
# Answer
runner_id	successful_orders
1	4
2	3
3	1

# 4. How many of each type of pizza was delivered?
```sql
SELECT p.pizza_name, COUNT(c.order_id)
FROM customer_orders_temp c
JOIN runner_orders_temp r
ON c.order_id = r.order_id
JOIN pizza_names p
ON p.pizza_id = c.pizza_id
WHERE r.pickup_time IS NOT NULL
GROUP BY pizza_name
ORDER BY pizza_name;
```

# Answer

pizza_name	count
Meat Lovers	9
Vegetarian	3

# 5. How many Vegetarian and Meatlovers were ordered by each customer?

```sql
SELECT c.customer_id, p.pizza_name , COUNT(c.order_id) as order_count
FROM customer_orders_temp c
JOIN pizza_names p
ON c.pizza_id = p.pizza_id
GROUP BY customer_id, pizza_name
ORDER BY customer_id;
```

# Answer
customer_id	pizza_name	order_count
101	Meat Lovers	2
101	Vegetarian	1
102	Meat Lovers	2
102	Vegetarian	1
103	Meat Lovers	3
103	Vegetarian	1
104	Meat Lovers	3
105	Vegetarian	1

# 6. What was the maximum number of pizzas delivered in a single order?

```sql
WITH pizza_count_cte AS (
  SELECT c.order_id,
          COUNT(c.pizza_id) as pizza_count
  FROM customer_orders_temp c
  JOIN runner_orders_temp r
  ON c.order_id = r.order_id
  WHERE r.pickup_time IS NOT NULL
  GROUP BY c.order_id
)
SELECT MAX(pizza_count) AS max_pizza_count
FROM pizza_count_cte;
```

# Answer
max_pizza_count
3

# 7. 
