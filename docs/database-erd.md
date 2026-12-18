# 🗄️ NK FOODS – Database ER Diagram & Database Design

**Project:** NK FOODS – Premium Grocery E-commerce Platform  
**Database:** MySQL 8.4  
**ORM:** Django ORM  
**Version:** 1.0  
**Status:** Database Planning  
**Architecture:** Relational Database Design

---

# 1. 🎯 Database Overview

The NK FOODS database will manage all information required for a professional grocery e-commerce platform.

It will store customer accounts, addresses, products, categories, inventory, shopping carts, wishlists, orders, payments, coupons and product reviews.

The database will use MySQL 8.4 with Django ORM for database operations.

## Main Database Modules

1. 👤 User Management
2. 📍 Address Management
3. 🏷️ Category Management
4. 📦 Product Management
5. 📊 Inventory Management
6. 🛒 Shopping Cart
7. ❤️ Wishlist
8. 📋 Order Management
9. 💳 Payment Management
10. 🎟️ Coupon Management
11. ⭐ Review Management

---

# 2. 🔑 Database Keys

| Key | Full Form | Purpose |
|---|---|---|
| PK | Primary Key | Uniquely identifies each record |
| FK | Foreign Key | Connects two tables |
| UK | Unique Key | Prevents duplicate values |
| NN | NOT NULL | Requires a value |
| AI | Auto Increment | Automatically generates numeric IDs |

---

# 3. 👤 User Management Tables

## Table 1: users

Stores customer and administrator account information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| username | VARCHAR(150) | UK |
| email | VARCHAR(254) | UK |
| password | VARCHAR(128) | NN |
| first_name | VARCHAR(150) | |
| last_name | VARCHAR(150) | |
| phone | VARCHAR(20) | |
| role | VARCHAR(20) | NN |
| is_active | BOOLEAN | Default TRUE |
| date_joined | DATETIME | NN |
| created_at | DATETIME | |
| updated_at | DATETIME | |

**Purpose:** Stores registered customers and administrators.

**Important:** Passwords must be securely hashed. We will use Django's built-in user authentication system and a custom user model.

## Table 2: addresses

Stores customer delivery addresses.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| user_id | BIGINT | FK → users.id |
| full_name | VARCHAR(150) | NN |
| phone | VARCHAR(20) | NN |
| address_line_1 | VARCHAR(255) | NN |
| address_line_2 | VARCHAR(255) | |
| city | VARCHAR(100) | NN |
| state | VARCHAR(100) | NN |
| postal_code | VARCHAR(20) | NN |
| country | VARCHAR(100) | NN |
| address_type | VARCHAR(20) | |
| is_default | BOOLEAN | Default FALSE |
| created_at | DATETIME | |

**Relationship:** One user can have multiple addresses.

---

# 4. 🏷️ Category Management

## Table 3: categories

Stores grocery product categories.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| name | VARCHAR(100) | NN |
| slug | VARCHAR(120) | UK |
| description | TEXT | |
| image | VARCHAR(500) | |
| parent_id | BIGINT | FK → categories.id, Nullable |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | |

**Examples:**

- Fruits & Vegetables
- Dairy Products
- Snacks
- Beverages
- Rice & Pulses
- Personal Care
- Household Essentials

**Relationship:** A category can have multiple products and can have subcategories.

---

# 5. 📦 Product Management

## Table 4: products

Stores all grocery product information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| name | VARCHAR(255) | NN |
| slug | VARCHAR(280) | UK |
| sku | VARCHAR(100) | UK |
| description | TEXT | |
| brand | VARCHAR(150) | |
| price | DECIMAL(10,2) | NN |
| discount_price | DECIMAL(10,2) | Nullable |
| unit | VARCHAR(30) | NN |
| weight | DECIMAL(10,3) | Nullable |
| is_active | BOOLEAN | Default TRUE |
| is_featured | BOOLEAN | Default FALSE |
| created_at | DATETIME | |
| updated_at | DATETIME | |

**Examples:** Rice, Milk, Cooking Oil, Biscuits and Fruits.

## Table 5: product_categories

Connects products with categories.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| product_id | BIGINT | FK → products.id |
| category_id | BIGINT | FK → categories.id |

**Constraint:** Unique combination of product_id and category_id.

**Purpose:** Allows one product to belong to multiple categories.

## Table 6: product_images

Stores product image references.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| product_id | BIGINT | FK → products.id |
| image | VARCHAR(500) | NN |
| alt_text | VARCHAR(255) | |
| is_primary | BOOLEAN | Default FALSE |
| display_order | INT | Default 0 |

**Purpose:** A product can have multiple images.

---

# 6. 📊 Inventory Management

## Table 7: inventory

Tracks available product stock.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| product_id | BIGINT | FK → products.id, UK |
| quantity_available | INT | Default 0 |
| quantity_reserved | INT | Default 0 |
| low_stock_threshold | INT | Default 5 |
| updated_at | DATETIME | |

**Purpose:** Tracks available and reserved inventory.

**Important:** Stock must never become negative. Inventory updates will be handled using database transactions.

## Table 8: inventory_transactions

Tracks every stock movement.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| product_id | BIGINT | FK → products.id |
| transaction_type | VARCHAR(30) | NN |
| quantity | INT | NN |
| reference_type | VARCHAR(30) | |
| reference_id | BIGINT | Nullable |
| notes | TEXT | |
| created_at | DATETIME | |

**Examples:** Stock received, stock reserved, order fulfilled, stock returned and stock adjustment.

---

# 7. 🛒 Shopping Cart Management

## Table 9: carts

Stores customer shopping carts.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| user_id | BIGINT | FK → users.id, UK |
| created_at | DATETIME | |
| updated_at | DATETIME | |

## Table 10: cart_items

Stores products added to a shopping cart.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| cart_id | BIGINT | FK → carts.id |
| product_id | BIGINT | FK → products.id |
| quantity | INT | NN |
| added_at | DATETIME | |

**Constraint:** Unique combination of cart_id and product_id.

**Purpose:** One cart can contain multiple products.

---

# 8. ❤️ Wishlist Management

## Table 11: wishlists

Stores customer wishlist entries.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| user_id | BIGINT | FK → users.id |
| product_id | BIGINT | FK → products.id |
| created_at | DATETIME | |

**Constraint:** Unique combination of user_id and product_id.

**Purpose:** Customers can save products for future purchases.

---

# 9. 📋 Order Management

## Table 12: orders

Stores customer order information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| order_number | VARCHAR(50) | UK |
| user_id | BIGINT | FK → users.id |
| shipping_address_id | BIGINT | FK → addresses.id |
| subtotal | DECIMAL(12,2) | NN |
| discount_amount | DECIMAL(12,2) | Default 0 |
| delivery_charge | DECIMAL(10,2) | Default 0 |
| tax_amount | DECIMAL(10,2) | Default 0 |
| total_amount | DECIMAL(12,2) | NN |
| order_status | VARCHAR(30) | NN |
| payment_status | VARCHAR(30) | NN |
| customer_notes | TEXT | |
| created_at | DATETIME | |
| updated_at | DATETIME | |

**Order Status Examples:**

- Pending
- Confirmed
- Processing
- Shipped
- Out for Delivery
- Delivered
- Cancelled
- Returned

**Important:** Order address and item information must preserve historical snapshots so that later customer or product changes do not rewrite old orders.

## Table 13: order_items

Stores individual products inside an order.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| order_id | BIGINT | FK → orders.id |
| product_id | BIGINT | FK → products.id |
| product_name | VARCHAR(255) | NN |
| sku | VARCHAR(100) | |
| quantity | INT | NN |
| unit_price | DECIMAL(10,2) | NN |
| subtotal | DECIMAL(12,2) | NN |

**Purpose:** Preserves the product name and purchase price at the time of ordering.

---

# 10. 💳 Payment Management

## Table 14: payments

Stores payment transaction information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| order_id | BIGINT | FK → orders.id |
| payment_reference | VARCHAR(150) | UK |
| gateway | VARCHAR(50) | NN |
| payment_method | VARCHAR(50) | |
| amount | DECIMAL(12,2) | NN |
| currency | VARCHAR(10) | Default INR |
| status | VARCHAR(30) | NN |
| gateway_transaction_id | VARCHAR(150) | Nullable |
| paid_at | DATETIME | Nullable |
| created_at | DATETIME | |

**Payment Status Examples:**

- Pending
- Processing
- Successful
- Failed
- Refunded

**Security:** Never store card numbers, CVV or sensitive payment credentials in our database.

Payment verification will happen securely through the payment gateway.

---

# 11. 🎟️ Coupon Management

## Table 15: coupons

Stores discount coupons.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| code | VARCHAR(50) | UK |
| description | TEXT | |
| discount_type | VARCHAR(20) | NN |
| discount_value | DECIMAL(10,2) | NN |
| minimum_order_amount | DECIMAL(10,2) | Default 0 |
| maximum_discount | DECIMAL(10,2) | Nullable |
| usage_limit | INT | Nullable |
| used_count | INT | Default 0 |
| start_date | DATETIME | |
| expiry_date | DATETIME | |
| is_active | BOOLEAN | Default TRUE |

## Table 16: coupon_usages

Tracks coupon usage by customers.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| coupon_id | BIGINT | FK → coupons.id |
| user_id | BIGINT | FK → users.id |
| order_id | BIGINT | FK → orders.id |
| discount_amount | DECIMAL(10,2) | NN |
| used_at | DATETIME | |

**Purpose:** Tracks how often a customer uses a coupon.

---

# 12. ⭐ Product Review Management

## Table 17: reviews

Stores customer product ratings and reviews.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | PK, AI |
| user_id | BIGINT | FK → users.id |
| product_id | BIGINT | FK → products.id |
| order_item_id | BIGINT | FK → order_items.id, Nullable |
| rating | SMALLINT | NN |
| comment | TEXT | |
| is_verified_purchase | BOOLEAN | Default FALSE |
| created_at | DATETIME | |

**Validation:** Rating must be between 1 and 5.

**Constraint:** A customer should not submit duplicate reviews for the same purchased item.

---

# 13. 🔗 Database Relationships

| Parent Table | Child Table | Relationship |
|---|---|---|
| users | addresses | One-to-Many |
| users | carts | One-to-One |
| users | wishlists | One-to-Many |
| users | orders | One-to-Many |
| users | reviews | One-to-Many |
| categories | products | Many-to-Many |
| products | product_images | One-to-Many |
| products | inventory | One-to-One |
| products | cart_items | One-to-Many |
| products | order_items | One-to-Many |
| products | reviews | One-to-Many |
| carts | cart_items | One-to-Many |
| orders | order_items | One-to-Many |
| orders | payments | One-to-Many |
| coupons | coupon_usages | One-to-Many |
| users | coupon_usages | One-to-Many |

---

# 14. 🧩 ER Diagram

The following Mermaid diagram shows the main database relationships.

```mermaid
erDiagram
    USERS ||--o{ ADDRESSES : has
    USERS ||--o| CARTS : owns
    USERS ||--o{ WISHLISTS : saves
    USERS ||--o{ ORDERS : places
    USERS ||--o{ REVIEWS : writes

    CATEGORIES ||--o{ PRODUCT_CATEGORIES : maps
    PRODUCTS ||--o{ PRODUCT_CATEGORIES : belongs_to
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    PRODUCTS ||--|| INVENTORY : tracks
    PRODUCTS ||--o{ INVENTORY_TRANSACTIONS : records

    CARTS ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : added_to

    PRODUCTS ||--o{ WISHLISTS : saved_in

    ADDRESSES ||--o{ ORDERS : used_for
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : purchased_as
    ORDERS ||--o{ PAYMENTS : has

    COUPONS ||--o{ COUPON_USAGES : tracks
    USERS ||--o{ COUPON_USAGES : uses
    ORDERS ||--o| COUPON_USAGES : applies

    PRODUCTS ||--o{ REVIEWS : receives
    ORDER_ITEMS ||--o{ REVIEWS : verified_by
```

---

# 15. 🛡️ Database Security and Performance

## Security

- Use Django ORM for database queries.
- Never store plain-text passwords.
- Keep database credentials in environment variables.
- Apply role-based permissions.
- Validate all user inputs.
- Restrict access to sensitive customer information.
- Use secure database connections in production.

## Performance

- Add indexes to frequently searched columns.
- Use unique constraints where required.
- Use pagination for large product lists.
- Use database transactions for checkout and inventory updates.
- Avoid unnecessary database queries.
- Use appropriate foreign-key indexes.

## Data Integrity

- Use foreign-key constraints.
- Use decimal data types for monetary values.
- Validate product quantity and prices.
- Prevent negative stock.
- Preserve order history.
- Use transactions for payment and order operations.

---

# 16. 🐍 Django ORM Implementation Plan

We will implement the database using Django models instead of manually creating every table.

Planned Django applications:

| Django App | Main Models |
|---|---|
| accounts | User, Address |
| categories | Category |
| products | Product, ProductImage |
| inventory | Inventory, InventoryTransaction |
| cart | Cart, CartItem |
| wishlist | Wishlist |
| orders | Order, OrderItem |
| payments | Payment |
| coupons | Coupon, CouponUsage |
| reviews | Review |

Django will generate database tables through migrations.

---

# 17. ✅ Database Design Checklist

- [x] Identify main database modules.
- [x] Identify database entities.
- [x] Define primary and foreign keys.
- [x] Define important columns and data types.
- [x] Identify table relationships.
- [x] Prepare initial ER diagram.
- [x] Plan Django application mapping.
- [ ] Review database design.
- [ ] Finalize constraints and indexes.
- [ ] Implement Django models.
- [ ] Run database migrations.
- [ ] Test database relationships.

---

**Document Status:** Initial Database Design Completed  
**Next Phase:** Database Review and Environment Setup  
**Database Technology:** MySQL 8.4 + Django ORM