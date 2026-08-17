# SQL<div align="center">

# 🗄️ Ultimate SQL Cheat Sheet

**DDL · DML · DQL · Joins · Aggregations · Indexes**  
_Every essential SQL command at your fingertips_

[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://dev.mysql.com/doc/)

</div>

---

## 🧱 1. Data Definition Language (DDL) – স্ট্রাকচার

<div align="center">

| Command | Description |
|---------|-------------|
| `CREATE DATABASE dbname;` | নতুন ডাটাবেজ তৈরি |
| `DROP DATABASE dbname;` | ডাটাবেজ মুছে ফেলা |
| `CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));` | টেবিল তৈরি |
| `DROP TABLE users;` | টেবিল মুছে ফেলা |
| `ALTER TABLE users ADD email VARCHAR(100);` | নতুন কলাম যোগ |
| `ALTER TABLE users DROP COLUMN email;` | কলাম বাদ |
| `ALTER TABLE users MODIFY COLUMN name VARCHAR(100);` | কলাম পরিবর্তন |
| `TRUNCATE TABLE users;` | সব ডাটা দ্রুত মুছে ফেলা (স্ট্রাকচার রাখে) |

</div>

---

## ✍️ 2. Data Manipulation Language (DML) – ডাটা

<div align="center">

| Command | Description |
|---------|-------------|
| `INSERT INTO users (name, age) VALUES ('Rahim', 25);` | নতুন রেকর্ড যোগ |
| `UPDATE users SET age = 26 WHERE id = 1;` | আপডেট |
| `DELETE FROM users WHERE id = 1;` | রেকর্ড মুছা |
| `INSERT INTO users (name, age) VALUES ('Karim', 30), ('Mina', 22);` | একাধিক রেকর্ড একসাথে |

</div>

---

## 🔍 3. Data Query Language (DQL) – সিলেক্ট

<div align="center">

| Command | Description |
|---------|-------------|
| `SELECT * FROM users;` | সব কলাম ও রেকর্ড |
| `SELECT name, age FROM users;` | নির্দিষ্ট কলাম |
| `SELECT DISTINCT city FROM users;` | ডুপ্লিকেট বাদ |
| `SELECT * FROM users WHERE age > 25;` | শর্ত |
| `SELECT * FROM users ORDER BY age DESC;` | সাজানো (ASC/DESC) |
| `SELECT * FROM users LIMIT 5;` | নির্দিষ্ট সংখ্যা (MySQL/PostgreSQL) |
| `SELECT TOP 5 * FROM users;` | (SQL Server) |

</div>

---

## 🧮 4. Aggregate Functions (এগ্রিগেশন)

<div align="center">

| Function | Description |
|----------|-------------|
| `COUNT(*)` | রেকর্ড সংখ্যা |
| `SUM(salary)` | যোগফল |
| `AVG(age)` | গড় |
| `MIN(price)` | সর্বনিম্ন |
| `MAX(price)` | সর্বোচ্চ |
| `SELECT city, COUNT(*) FROM users GROUP BY city;` | গ্রুপিং |
| `SELECT city, COUNT(*) FROM users GROUP BY city HAVING COUNT(*) > 3;` | গ্রুপিং + ফিল্টার |

</div>

---

## 🔗 5. Joins (জয়েন)

<div align="center">

| Join Type | Description |
|-----------|-------------|
| `INNER JOIN orders ON users.id = orders.user_id` | উভয় টেবিলে মিল থাকা রেকর্ড |
| `LEFT JOIN orders ON users.id = orders.user_id` | বাম টেবিলের সব + ডানের মিল |
| `RIGHT JOIN orders ON users.id = orders.user_id` | ডান টেবিলের সব + বামের মিল |
| `FULL OUTER JOIN orders ON users.id = orders.user_id` | উভয়ের সব (MySQL সরাসরি সাপোর্ট করে না, UNION ব্যবহার) |
| `CROSS JOIN` | কার্টেসিয়ান প্রোডাক্ট |

</div>

---

## 🧩 6. Advanced Select & Subqueries

<div align="center">

| Command | Description |
|---------|-------------|
| `SELECT * FROM users WHERE age BETWEEN 20 AND 30;` | রেঞ্জ |
| `SELECT * FROM users WHERE name LIKE 'A%';` | প্যাটার্ন (`%` যেকোনো, `_` এক অক্ষর) |
| `SELECT * FROM users WHERE id IN (1,2,3);` | নির্দিষ্ট মান |
| `SELECT * FROM users WHERE city IS NULL;` | নাল চেক |
| `SELECT name, (SELECT AVG(age) FROM users) AS avg_age FROM users;` | স্কেলার সাবকোয়েরি |
| `SELECT * FROM users WHERE id = (SELECT MAX(id) FROM users);` | সাবকোয়েরি |
| `UNION` / `UNION ALL` | দুটি সিলেক্ট জোড়া (ALL ডুপ্লিকেট রাখে) |

</div>

---

## 🏗️ 7. Constraints & Indexes

<div align="center">

| Command | Description |
|---------|-------------|
| `PRIMARY KEY` | ইউনিক আইডি |
| `FOREIGN KEY (user_id) REFERENCES users(id)` | রিলেশন |
| `UNIQUE` | ডুপ্লিকেট নিষেধ |
| `NOT NULL` | খালি না |
| `CHECK (age >= 18)` | শর্ত |
| `CREATE INDEX idx_name ON users(name);` | ইনডেক্স তৈরি |
| `DROP INDEX idx_name;` | ইনডেক্স মুছা |

</div>

---

## 🔐 8. Transaction Control (ট্রানজ্যাকশন)

<div align="center">

| Command | Description |
|---------|-------------|
| `START TRANSACTION;` / `BEGIN;` | ট্রানজ্যাকশন শুরু |
| `COMMIT;` | সব পরিবর্তন স্থায়ী |
| `ROLLBACK;` | পূর্বাবস্থায় ফেরা |

</div>

---

## 🎯 9. Essential Functions (String/Date)

<div align="center">

| Function | Description |
|----------|-------------|
| `CONCAT('Hello', ' ', 'World')` | জোড়া |
| `UPPER(name)` / `LOWER(name)` | বড়/ছোট হাতের |
| `LENGTH(name)` | দৈর্ঘ্য |
| `NOW()` | বর্তমান সময় |
| `DATE_FORMAT(date, '%Y-%m-%d')` | তারিখ ফরম্যাট |
| `DATEDIFF(end_date, start_date)` | দিনের পার্থক্য |

</div>

---

<div align="center">

### 🗄️ From zero to query hero – bookmark this SQL cheat sheet!  
**Happy Querying!**

[![Profile Views](https://komarev.com/ghpvc/?username=your-username&color=336791&style=flat-square)](https://github.com/your-username)

</div>

---

## Installation

### Prerequisites
- [Git](https://git-scm.com/)
- The appropriate runtime/toolchain for this project

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/SQL.git
   cd SQL
   ```
2. Follow the project-specific setup (dependencies, environment variables, database, etc.).
3. Build and run the project using its standard commands.
