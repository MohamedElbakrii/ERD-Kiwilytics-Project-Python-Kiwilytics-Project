# Retail Database ERD

This repository contains the Entity Relationship Diagram (ERD) for a retail database system.  
The diagram was designed to represent the logical relationships between different entities in a typical retail business.

---

## 🧩 Database Structure

The database consists of the following main tables:

- *Categories*: Contains information about product categories.  
  *Primary Key:* category_id

- *Products*: Contains details about products.  
  *Primary Key:* product_id  
  *Foreign Keys:* supplier_id, category_id

- *Suppliers*: Contains information about product suppliers.  
  *Primary Key:* supplier_id

- *Customers*: Contains information about customers.  
  *Primary Key:* customer_id

- *Employees*: Contains details about employees handling the orders.  
  *Primary Key:* employee_id

- *Shippers*: Contains information about shipping companies.  
  *Primary Key:* shipper_id

- *Orders*: Contains information about customer orders.  
  *Primary Key:* order_id  
  *Foreign Keys:* employee_id, customer_id, shipper_id

- *Order_Details*: A junction table linking Orders and Products.  
  *Composite Primary Key:* (order_id, product_id)

---

## 🔗 Relationships

- Each *product* belongs to one *category* and one *supplier*.  
- Each *order* is placed by a *customer, processed by an **employee, and shipped by a **shipper*.  
- Each *order* can include multiple *products, represented in the **order_details* table.

---

## 📊 ER Diagram

Below is the ER diagram illustrating all relationships in the database:

![Retail Database ERD](assi.drawio.png)
