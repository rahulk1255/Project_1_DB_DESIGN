# 🛍️ Instagram Thrift & Handmade Store – ER Database Design (Simplified & Scalable)

## 📌 Overview

This project presents a **database design (ER model)** for an Instagram-based thrift and handmade store.

The system is designed to manage:

* Products (thrift + handmade)
* Inventory (for handmade items)
* Customers
* Orders and order items
* Payments
* Shipping & delivery

This version focuses on a **clean, normalized, and practical design** without introducing unnecessary complexity like product variants.

---

## 🎯 Objectives

The database supports:

* Managing thrift (unique) and handmade (multi-stock) products
* Tracking product availability
* Recording customer orders
* Handling payments and delivery
* Maintaining order history

---

## 🧠 Key Design Decisions

### 1. Product Specialization

A base `Product` entity is used for common attributes.

Two specialized entities:

* `ThriftProduct` → unique items (only 1 piece)
* `HandmadeProduct` → multiple units available

---

### 2. Inventory Management

* Inventory is maintained **only for handmade products**
* Thrift items do not require inventory (tracked via `is_sold`)

---

### 3. Order System

* One customer can place multiple orders
* One order can contain multiple products
* `OrderItems` is used to resolve many-to-many relationships

---

### 4. Address Handling

* Customers can store multiple addresses
* Orders reference a selected address
* Ensures flexibility in delivery

---

### 5. Payment Handling

* Each order has payment details
* Supports multiple methods (UPI, COD)

---

### 6. Shipping System

* Tracks delivery lifecycle
* Stores tracking and delivery status

---

## 🗂️ Entities

### 👤 Customer

Stores user details.

* customer_id (PK)
* first_name
* last_name
* email
* phone
* created_at
* updated_at

---

### 📍 Address

Stores multiple addresses per customer.

* address_id (PK)
* customer_id (FK)
* street, city, state, pincode
* address_type

---

### 📦 Product

Base entity for all products.

* product_id (PK)
* name
* description
* category
* price
* created_at
* updated_at

---

### 🧥 ThriftProduct

Represents unique thrift items.

* product_id (PK, FK)
* condition
* size
* color
* is_sold

---

### 🛠️ HandmadeProduct

Represents handmade items.

* product_id (PK, FK)
* size
* color
* is_customizable

---

### 📊 Inventory

Tracks stock for handmade products.

* inventory_id (PK)
* product_id (FK)
* quantity
* created_at
* updated_at

---

### 🛒 Orders

Stores order-level details.

* order_id (PK)
* customer_id (FK)
* address_id (FK)
* order_date
* total_amount
* status

---

### 📦 OrderItems

Junction table for orders and products.

* order_item_id (PK)
* order_id (FK)
* product_id (FK)
* quantity
* price_at_purchase

---

### 💳 Payments

Stores payment information.

* payment_id (PK)
* order_id (FK)
* amount
* payment_status
* payment_method
* payment_date
* transaction_id

---

### 🚚 Shipping

Tracks delivery status.

* shipping_id (PK)
* order_id (FK)
* shipping_status
* tracking_id
* shipped_date
* delivered_date

---

## 🔗 Relationships

* One Customer → Many Addresses
* One Customer → Many Orders
* One Order → Many OrderItems
* One Product → Many OrderItems
* One Product → One ThriftProduct / HandmadeProduct
* One Product → One Inventory (for handmade only)
* One Order → One Payment
* One Order → One Shipping

---

## ⚙️ Normalization

* Address separated from Customer
* OrderItems used for M:N relationship
* Product specialization avoids redundant fields
* Inventory separated from Product

---

## 🚀 Scalability

Even without variants, this design supports:

* Expanding product catalog
* Tracking stock efficiently
* Adding new product types later
* Integrating with frontend/backend easily

---

## 💡 Future Enhancements

* Product variants (if business grows)
* Discount system
* Reviews & ratings
* Wishlist/cart system
* Admin analytics dashboard

---

## 🏁 Conclusion

This ER design is:

* ✅ Clean and normalized
* ✅ Business-aware (thrift + handmade difference)
* ✅ Easy to implement
* ✅ Scalable for small-to-medium growth

---

## 📎 Submission Note

This README explains the structure and design decisions of the ER diagram.
Refer to the diagram file/image for visualization.

---
