# 🛒 E-Commerce Database Project

## 📌 Project Overview

This project is a complete E-Commerce Database Management System developed using MySQL. It demonstrates database design, normalization, table relationships, constraints, and data management operations used in a real-world online shopping platform.

The database manages customers, products, categories, suppliers, inventory, shopping carts, orders, payments, shipping, reviews, wishlists, and coupons.

---

## 🚀 Features

### Customer Management
- Store customer information
- Manage customer addresses
- Track customer activities

### Product Management
- Product catalog
- Product categories
- Supplier information
- Inventory tracking

### Shopping Cart System
- Create shopping carts
- Add and manage cart items

### Order Management
- Place orders
- Manage order items
- Track order status

### Payment Processing
- Store payment details
- Track payment status

### Shipping Management
- Manage shipping information
- Track delivery status

### Additional Features
- Product reviews and ratings
- Customer wishlists
- Discount coupons

---

## 🗄️ Database Schema

The project contains the following tables:

| Table Name |
|------------|
| Customers |
| Addresses |
| Categories |
| Suppliers |
| Products |
| Inventory |
| Cart |
| Cart_Items |
| Orders |
| Order_Items |
| Payments |
| Shipping |
| Reviews |
| Wishlist |
| Coupons |

---

## 🔗 Relationships

- One Customer can have multiple Addresses.
- One Customer can place multiple Orders.
- One Order can contain multiple Order Items.
- One Product belongs to one Category.
- One Supplier can supply multiple Products.
- One Customer can have multiple Reviews.
- One Customer can maintain a Wishlist.
- Products are managed through Inventory.

---

## 🛠️ Technologies Used

- MySQL
- SQL
- Relational Database Design

---

## 📚 SQL Concepts Implemented

### DDL (Data Definition Language)
- CREATE DATABASE
- CREATE TABLE
- ALTER TABLE
- DROP TABLE

### DML (Data Manipulation Language)
- INSERT
- UPDATE
- DELETE

### Constraints
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT

### Database Design Concepts
- Normalization
- Referential Integrity
- Entity Relationships

---

## ▶️ How to Run

1. Open MySQL Workbench.
2. Create a new database.
3. Import or execute the SQL file:
   ```sql
   ecommerce_sql_practice.sql
   ```
4. Run the script.
5. Explore the tables and execute SQL queries.

---

## 🎯 Learning Outcomes

Through this project, I practiced:

- Relational Database Design
- Database Normalization
- Primary and Foreign Keys
- Data Integrity Constraints
- Real-world E-Commerce Data Modeling
- SQL Data Management Operations

---

## 📂 Repository Structure

```
Ecommerce-Database-Project/
│
├── ecommerce_sql_practice.sql
└── README.md
```

---

## 👨‍💻 Author

Naveendharan 

Aspiring Software Developer | SQL Enthusiast | Java Learner |Full stack Developer -->java, python

GitHub: https://github.com/naveendharan

---

## ⭐ Project Status

Completed and available for learning, practice, and portfolio demonstration.
