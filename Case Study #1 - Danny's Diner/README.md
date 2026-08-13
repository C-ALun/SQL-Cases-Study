## 1. What is the total amount each customer spent at the restaurant?

### SQL Query

```sql
SELECT s.customer_id,
       SUM(m.price) as total_sales
FROM sales s
JOIN menu m
  on s.product_id = m.product_id
GROUP BY customer_id
ORDER BY customer_id;
```

### Steps

- Use **JOIN** to merge the `sales` and `menu` tables
- Group the aggregated results by `customer_id`
- Use **SUM** to calcuate the total sales contributed by each customer

### Answer

| customer_id | total_sales |
| ------------ | -----------: |
| A            |          $76 |
| B            |          $74 |
| C            |          $36 |

- Customer A spent **$76**.
- Customer B spent **$74**.
- Customer C spent **$36**.

## 2. How many days has each customer visited the restaurant?

### SQL Query

```sql
SELECT customer_id,
       COUNT(distinct order_date) as visited_times
FROM sales
GROUP BY customer_id
ORDER BY customer_id;
```

### Steps

- Group the aggregated results by `customer_id`
- Use **COUNT** to calcuate the total times visited by each customer, with **DISTINCT** to remove dupliated records in a same day

### Answer

| customer_id | visited_times |
| ------------ | -------------: |
| A            |              4 |
| B            |              6 |
| C            |              2 |

- Customer A visited **4** times.
- Customer B visited **6** times.
- Customer C visited **2** times.

## 3. What was the first item from the menu purchased by each customer?

### SQL Query

```sql
With order_sales AS (
	SELECT s.customer_id,
  			s.product_id,
  			m.product_name,
  			DENSE_RANK() OVER(PARTITION BY s.customer_id ORDER BY s.order_date) as rank
  	FROM sales s
  	JOIN menu m
  		ON s.product_id = m.product_id
)
SELECT customer_id,
		product_name
FROM order_sales
WHERE rank = 1
GROUP BY customer_id, product_name;
```

### Steps
* Join the ```sales``` and ```menu``` tables to get each customer's full order records with the corresponding ```product_name```
* Use ```DENSE_RANK()``` partitioned by ```customer_id```and ordered by ```order_date``` to rank each customer's purchases from earliest to latest
* Filter the results where ```rank = 1``` to return the first item(s) purchased by each customer
* Group by ```customer_id``` and ```product_name``` to remove duplicate rows and keep each result unique

### Answer
|customer_id	| product_name|
| ------------ | -------------: |
|A	| curry|
|A	| sushi|
|B	| curry|
|C	| ramen|

- Customer A's first order are **curry** and **sushi**.
- Customer B's first order is **curry**.
- Customer C's first order is **ramen**.

## 4. What is the most purchased item on the menu and how many times was it purchased by all customers?

### SQL Query
```sql
SELECT m.product_name, 
	   COUNT(s.product_id) as most_purchased_item
FROM sales s
JOIN menu m
ON s.product_id = m.product_id
GROUP BY m.product_name
ORDER BY COUNT(s.product_id) desc
LIMIT 1;
```
### Steps
* Join the ```sales``` and ```menu``` tables to get the corresponding ```product_name``` for each purchase
* Group the results by ```product_name```
* Use ```COUNT()``` to calculate how many times each menu item was purchased
* Order the results by the purchase count in descending order
* Use ```LIMIT 1``` to return only the most purchased item

### Answer
|product_name	| most_purchased_item|
| ------------ | -------------: |
|ramen	| 8|

- Most purchased item is ramen which is 8 times.

## 5. Which item was the most popular for each customer?

### SQL Query
```sql
WITH most_popular AS (
  SELECT s.customer_id,
         m.product_name,
         COUNT(s.product_id) as order_count,
         DENSE_RANK() OVER(PARTITION BY s.customer_id ORDER BY COUNT(s.product_id) DESC) 			as rank
  FROM sales s
  JOIN menu m
  ON s.product_id = m.product_id
  GROUP BY customer_id, product_name
)
SELECT customer_id,
		 product_name,
         order_count
FROM most_popular
WHERE rank = 1;
```

### Steps
* Create a **CTE** named `most_popular` and group the results by `customer_id` and `product_name` to calculate how many times each customer purchased each item
* Use **DENSE_RANK()** to rank the items for each customer by `order_count` in descending order
* Filter the results where `rank = 1` to return the most popular item(s) for each customer

### Answer
|customer_id	| product_name| order_count|
| ------------ | ------------ |-------------: |
|A	| ramen| 3|
|B	| ramen| 2|
|B	| curry| 2|
|B	| sushi| 2|
|C	| ramen| 3|

- Customer A and C's favourite item is ramen
- Customer B likes all the items on the menu

## 6. Which item was purchased first by the customer after they became a member?

### SQL Query
```sql
WITH first_purchased_after_join AS (
    SELECT
        s.customer_id,
        s.product_id,
        DENSE_RANK() OVER (
            PARTITION BY s.customer_id
            ORDER BY s.order_date
        ) AS rank
    FROM sales s
    JOIN members ms
        ON s.customer_id = ms.customer_id
    WHERE s.order_date >= ms.join_date
)

SELECT DISTINCT
    f.customer_id,
    m.product_name
FROM first_purchased_after_join f
JOIN menu m
    ON f.product_id = m.product_id
WHERE f.rank = 1
ORDER BY f.customer_id;
```

### Steps
* Created **CTE** named ```first_purchased_after_join```, join the ```sales``` and ```members``` tables to get the purchase records for each member
* Filter the records where ```order_date >= join_date``` to keep only purchases made on or after the customer became a member
* Use **DENSE_RANK()** to rank each customer's purchases by ```order_date```, allowing multiple items purchased on the same earliest date to share ```rank = 1 ```
* Filter the results where ```rank = 1 ``` to return the first item(s) purchased by each customer after becoming a member
* Join with the ```menu``` table to retrieve the corresponding ```product_name```

### Answer
|customer_id	| product_name|
| ------------|-------------: |
|A	| curry|
|B	| sushi|

- Customer A bought a **curry** as a first item after became a member
- Customer B bought a **sushi** as a first item after became a member

## 7. Which item was purchased just before the customer became a member?

### SQL Query
```sql
WITH last_purchased_before_join AS (
    SELECT
        s.customer_id,
        s.product_id,
        DENSE_RANK() OVER (
            PARTITION BY s.customer_id
            ORDER BY s.order_date DESC
        ) AS rank
    FROM sales s
    JOIN members ms
        ON s.customer_id = ms.customer_id
    WHERE s.order_date < ms.join_date
)
SELECT l.customer_id, m.product_name
FROM last_purchased_before_join l
JOIN menu m
    ON l.product_id = m.product_id
WHERE l.rank = 1
ORDER BY customer_id;
```

### Steps
* Join the `sales` and `members` tables to get each member's purchase records
* Filter the records where `order_date < join_date` to keep only purchases made before the customer became a member
* Use **DENSE_RANK()** to rank each customer's purchases by `order_date` in descending order
* Filter the results where `rank = 1` to return the last item(s) purchased before becoming a member
* Join with the `menu` table to retrieve the corresponding `product_name`

### Answer
|customer_id	| product_name|
| ------------ |-------------: |
|A	| sushi|
|A	| curry|
|B	| sushi|

- Customer A purchased sushi and curry before becoming member
- Customer B purchased sushi before becoming member

## 8. What is the total items and amount spent for each member before they became a member?

### SQL Query
```sql
WITH sales_order_before_join AS (
  SELECT s.customer_id,
		s.product_id
FROM sales s
JOIN members m
ON s.customer_id = m.customer_id
WHERE s.order_date < m.join_date
)
SELECT s.customer_id, COUNT(s.product_id) as total_items, SUM(m.price) as total_sales
FROM sales_order_before_join s
JOIN menu m
ON s.product_id = m.product_id
GROUP BY customer_id
ORDER BY customer_id;
```

### Steps
* Join the `sales` and `members` tables to identify each member's purchase records
* Filter the records where `order_date < join_date` to keep only purchases made before becoming a member
* Join with the `menu` table to retrieve the price of each purchased item
* Group the results by `customer_id`
* Use **COUNT()** to calculate the total number of items purchased by each customer
* Use **SUM()** to calculate the total amount spent before becoming a member

### Answer
|customer_id	| total_items| total_sales|
| ------------ | ------------ |-------------: |
|A	| 2| 25|
|B	| 3| 40|

- Customer A spent $25 on 2 items
- Customer B spent $40 on 3 items

## 9. If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?

### SQL Query
```sql
WITH points_cte AS (
  SELECT product_id,
  CASE
  	WHEN product_id = 1 THEN price * 10 * 2
  	ELSE price * 10
  END AS points
  FROM menu
)
SELECT s.customer_id, SUM(p.points) as points
FROM sales s
JOIN points_cte p
ON s.product_id = p.product_id
GROUP BY customer_id
ORDER BY customer_id;
```

### Steps
* Create **CTE** named `points_cte` to calculate the points earned for each menu item
* Use a **CASE** expression to award **20 points per $1** for sushi (`product_id = 1`) and **10 points per $1** for all other items
* Join the `sales` table with `points_cte` using `product_id` to assign points to each purchase
* Group the results by `customer_id`
* Use `SUM()` to calculate the total points earned by each customer
* 
### Answer
|customer_id	| points|
| ------------ |-------------: |
|A	| 860|
|B	| 940|
|C	| 360|

- Customer A has 860 points
- Customer B has 940 points
- Customer C has 360 points

## 10. In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?

### SQL Query
```sql
WITH january_sale_points AS (
SELECT s.customer_id,
        s.product_id,
        CASE
  			WHEN s.product_id = 1 THEN m.price * 20
        	WHEN s.order_date BETWEEN ms.join_date AND ms.join_date + INTERVAL '6 days' THEN m.price * 20
            ELSE m.price * 10
         END AS points
FROM sales s
JOIN members ms
ON s.customer_id = ms.customer_id
JOIN menu m
ON m.product_id = s.product_id
WHERE s.order_date BETWEEN ms.join_date AND DATE '2021-01-31'
)
SELECT customer_id, SUM(points) as points
FROM january_sale_points
GROUP BY customer_id
ORDER BY customer_id;
```

### Steps
* Create a **CTE** named `january_sale_points` to calculate the points earned from each purchase
* Join the `sales`, `members`, and `menu` tables to get each customer's order date, membership date, and item price
* Filter the records to include only purchases made from the customer's `join_date` up to 31 January 2021
* Use a **CASE** expression to award **20 points per $1** for sushi and for all items purchased during the first 7 days of membership
* Award the normal **10 points per $1** for all other purchases
* Group and order the results by `customer_id`
* Use **SUM()** to calculate the total points earned by each customer

### Answer
|customer_id	| points|
| ------------ |-------------: |
|A	| 1020| 
|B	| 320| 

- Customer A earned 1020 points at the end of January
- Customer B earned 320 points at the end of January
