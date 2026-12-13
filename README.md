# 🛒 E-Commerce Sales Database & SQL Analysis

A relational database project built with **MySQL** to manage and analyze e-commerce sales, customer demographics, and inventory levels.

## 🗂️ Database Schema
The database consists of three normalized tables linked via Foreign Keys:
* **`customers`**: Stores customer details (`customer_id`, `full_name`, `city`, `email`).
* **`products`**: Tracks product catalog, pricing, and stock (`product_id`, `product_name`, `category`, `price`, `stock`).
* **`orders`**: Records transactions connecting customers to products (`order_id`, `customer_id`, `product_id`, `quantity`, `order_date`).

## 📊 Key Analytical Queries Included
1. **Detailed Sales Report (`INNER JOIN`)**: Combines customer, product, and order data to calculate total revenue per transaction.
2. **Revenue by City (`GROUP BY` & `SUM`)**: Identifies top-performing cities ranked by total sales revenue.
3. **Low Stock Alert (`WHERE`)**: Filters products with fewer than 15 units remaining to assist with inventory restocking.

## 🛠️ Tools Used
* **MySQL / MariaDB**
* **phpMyAdmin (XAMPP)**
