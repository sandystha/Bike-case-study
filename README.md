# 🚲 Bike Rental SQL Case Study

## 📖 Introduction
Emily is the owner of a **bike rental shop** who wants to grow her business using data.  
She has hired you as an **SQL specialist** to answer key business questions such as:
- How many bikes does the shop own by category?  
- What was the total rental revenue for each month?  
- Which customers have the highest number of memberships?  

All the answers are hidden in the database — your job is to extract them using SQL queries.

📚 **Case Study Source:**  
This case study is taken from **LearnSQL.com**, part of the *November 2023 SQL Challenge* course.  
🔗 [Case Study URL](https://learnsql.com/course/2023-advanced-sql-practice-challenges/november-challenge/introduction/introduction/)

---

## 🗄️ Understanding the Database

The database consists of **five tables**:

### 🧍‍♀️ `customer`
| Column | Description |
|---------|-------------|
| `id` | Unique ID of each customer |
| `name` | Customer name |
| `email` | Customer email address |

### 🚴 `bike`
| Column | Description |
|---------|-------------|
| `id` | Unique ID of the bike |
| `model` | Model of the bike |
| `category` | Type of bike (e.g., mountain, road, hybrid, electric) |
| `price_per_hour` | Rental price per hour |
| `price_per_day` | Rental price per day |
| `status` | Status of the bike (available, rented, out of service) |

### 📅 `rental`
| Column | Description |
|---------|-------------|
| `id` | Unique ID of the rental record |
| `customer_id` | ID of the renting customer |
| `bike_id` | ID of the rented bike |
| `start_timestamp` | Rental start date and time |
| `duration` | Duration of the rental (in minutes) |
| `total_paid` | Total payment for the rental |

### 💳 `membership_type`
| Column | Description |
|---------|-------------|
| `id` | Unique ID of membership type |
| `name` | Membership type name |
| `description` | Description of the type |
| `price` | Membership price |

### 🧾 `membership`
| Column | Description |
|---------|-------------|
| `id` | Unique ID of the membership |
| `membership_type_id` | ID of the membership type |
| `customer_id` | ID of the customer |
| `start_date` | Membership start date |
| `end_date` | Membership end date |
| `total_paid` | Total paid for the membership |

> 🗂️ You can find the SQL script to create the dataset in  
> **`DATASET-Bike_Rental_Case_Study.txt`**

---

## 🧩 Problem Statements & SQL Tasks

### 1️⃣ Number of Bikes by Category
Display category name and total bikes owned in each category (`number_of_bikes`).  
Only show categories with more than 2 bikes.

---

### 2️⃣ Memberships Purchased by Each Customer
Display customer name and total number of memberships purchased (`membership_count`), including 0 if none.  
Sort results by highest number of memberships.

---

### 3️⃣ New Rental Prices for Winter Offer
Calculate new discounted prices:
- Electric bikes → 10% off hourly, 20% off daily  
- Mountain bikes → 20% off hourly, 50% off daily  
- Other bikes → 50% off hourly and daily  

Display:
`bike_id`, `category`, `old_price_per_hour`, `new_price_per_hour`, `old_price_per_day`, `new_price_per_day`  
Round new prices to 2 decimal places.

---

### 4️⃣ Available vs. Rented Bikes by Category
Display category-wise count of:
- `available_bikes_count`
- `rented_bikes_count`

---

### 5️⃣ Rental Revenue by Month, Year, and Total
Calculate total rental revenue (excluding memberships):
- Monthly total  
- Yearly total  
- All-time total  

Columns: `year`, `month`, `revenue`  
Sort chronologically with subtotals and grand total.

---

### 6️⃣ Membership Revenue by Year, Month, and Type
Display `year`, `month`, `membership_type_name`, and `total_revenue` for each combination.  
Sort by year → month → membership type.

---

### 7️⃣ Membership Revenue in 2023 (with Subtotals)
Display membership revenue for 2023 by `membership_type_name` and `month`, including:
- Subtotals per membership type  
- Grand total for all types  

---

### 8️⃣ Customer Segmentation by Rental Count
Segment customers based on number of rentals:
| Segment | Definition |
|----------|-------------|
| `more than 10` | Customers with > 10 rentals |
| `between 5 and 10` | Customers with 5–10 rentals |
| `fewer than 5` | Customers with < 5 rentals |

Display: `rental_count_category` and `number_of_customers`.

---

## 🧮 Tools Used
- **SQL** (MySQL / PostgreSQL / SQLite)
- **LearnSQL.com Dataset**

---

## 📊 Key Insights
- Identified bike availability and rental patterns  
- Analyzed revenue trends over time  
- Created pricing discount models  
- Segmented customers for targeted marketing  

---


