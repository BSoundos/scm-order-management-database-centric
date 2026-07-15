# SCM Order Management System

A supply chain management (SCM) prototype that demonstrates database-centric business logic by comparing PL/SQL, SQL API, and ORM-based approaches for managing orders, inventory, and order status.

## Overview

This repository contains a complete SCM prototype designed to demonstrate how business rules can be implemented directly in the database layer rather than only in application code.
The project includes:

- A relational database schema for clients, products, commands, addresses, and order lines
- PL/SQL procedures, functions, and triggers for order processing and stock control
- A Python-based SQL API layer using cx_Oracle
- A Django ORM implementation for the same business workflow
- A React frontend for creating orders, listing orders, updating status, and monitoring stock

## Main Features

- Create new customer orders
- Update the status of an existing order
- List available products
- List all orders with their details
- Track stock levels and detect low-stock situations
- Compare different implementation styles: PL/SQL, SQL API, and ORM

## Project Structure

- [Code/SCM/back/pl_sql](Code/SCM/back/pl_sql) — PL/SQL implementation and scripts
- [Code/SCM/back/api_sql](Code/SCM/back/api_sql) — Python SQL API layer using cx_Oracle
- [Code/SCM/back/Orm_projet](Code/SCM/back/Orm_projet) — Django ORM backend
- [Code/SCM/front](Code/SCM/front) — React frontend
- [Code/Script_E1_SIL2.sql](Code/Script_E1_SIL2.sql) — SQL schema and initialization script

## Technologies Used

- Oracle Database
- PL/SQL
- Python
- Django ORM
- cx_Oracle
- React.js
- Node.js

## Setup and Run

### 1. Database

Import and run the SQL script located at [Code/Script_E1_SIL2.sql](Code/Script_E1_SIL2.sql) in an Oracle database environment.

### 2. Backend

Navigate to the backend directory and install the required dependencies:

```bash
cd Code/SCM/back/Orm_projet
pip install -r requirements.txt
```

Then run the Django server:

```bash
python manage.py runserver
```

### 3. Frontend

Install the frontend dependencies:

```bash
cd Code/SCM/front
npm install
```

Run the React app:

```bash
npm start
```

---

## Authors

Collaborative project developed by a team of four students during the 2023–2024 academic year.

- **Soundos Benni**
- **Bougrine Nermine** — [@nerminebgr](https://github.com/nerminebgr)
- **Mecherak Thanina** — [@thaninamck](https://github.com/thaninamck)
- **Mohand Ouali Manel** — [@mmaneel](https://github.com/mmaneel)

---

## Notes

The project was developed as an academic deliverable for the Advanced Database Systems module at the National Higher School of Computer Science (ESI Algiers, Algeria) and is intended to highlight the performance, maintainability, and consistency benefits of database-centered business logic.
