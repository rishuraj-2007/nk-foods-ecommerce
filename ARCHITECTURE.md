# 🏗️ NK FOODS – System Architecture Document

**Project:** NK FOODS – Premium Grocery E-commerce Platform  
**Version:** 1.0  
**Status:** Planning  
**Architecture Style:** Three-Tier Architecture + REST API

---

## 1. 🎯 Architecture Overview

NK FOODS will be a full-stack grocery e-commerce platform where customers can browse products, manage carts, place orders, make online payments and track deliveries.

The application will use a React frontend, Python Django REST Framework backend and MySQL relational database.

## 2. 🧰 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Styling | Tailwind CSS |
| Backend | Python, Django |
| API | Django REST Framework |
| Database | MySQL 8.4 |
| Authentication | JWT |
| API Communication | Axios, REST |
| API Documentation | OpenAPI / Swagger |
| Testing | Pytest, Postman |
| Version Control | Git, GitHub |
| Containerization | Docker, Docker Compose |
| CI/CD | Azure DevOps Pipelines |
| Cloud | Microsoft Azure |

## 3. 🏛️ High-Level Architecture

```text
             👤 CUSTOMER / ADMIN
                     |
                     v
             ⚛️ REACT FRONTEND
                     |
                HTTPS / REST
                     |
                     v
          🐍 DJANGO REST API
                     |
          +----------+----------+
          |          |          |
          v          v          v
       👤 USERS   🛒 ORDERS   📦 PRODUCTS
          |          |          |
          +----------+----------+
                     |
                     v
               🗄️ MYSQL DB
                     |
          +----------+----------+
          |                     |
          v                     v
     💳 PAYMENT GATEWAY     📧 NOTIFICATIONS
```

## 4. ⚛️ Frontend Architecture

The frontend will be developed using React.js and Tailwind CSS.

Main modules:

- Homepage
- Product Catalogue
- Product Details
- Search and Filters
- Shopping Cart
- Wishlist
- Login and Registration
- Customer Profile
- Checkout
- Order History
- Order Tracking
- Admin Dashboard

## 5. 🐍 Backend Architecture

The backend will use Django and Django REST Framework.

Main applications:

- Accounts
- Products
- Categories
- Inventory
- Cart
- Wishlist
- Orders
- Payments
- Reviews
- Coupons
- Notifications

## 6. 🗄️ Database Architecture

MySQL will store structured application data.

Main entities:

- Users
- Addresses
- Categories
- Products
- Product Images
- Inventory
- Carts
- Cart Items
- Wishlists
- Orders
- Order Items
- Payments
- Coupons
- Reviews

Database relationships and constraints will be finalized in the ER diagram.

## 7. 🔐 Authentication and Security

- JWT-based authentication.
- Password hashing.
- Role-based access control.
- Customer and Admin permissions.
- Input validation.
- HTTPS in production.
- Environment variables for secrets.
- Secure payment verification.

## 8. 🛒 Order Processing Flow

1. Customer browses products.
2. Customer adds products to cart.
3. Customer selects delivery address.
4. Backend validates product availability.
5. Customer confirms checkout.
6. Backend creates a pending order.
7. Payment is initiated.
8. Payment gateway confirms the transaction.
9. Backend verifies payment securely.
10. Order status is updated.
11. Customer can track the order.

## 9. 💳 Payment Architecture

Payment gateway integration will initially use test or sandbox mode.

The backend will:

- Create payment requests.
- Verify payment signatures or webhook events.
- Prevent duplicate payment processing.
- Store transaction references.
- Update order payment status.

Card details will not be stored in our database.

## 10. 🐳 Deployment Architecture

Development:
- React frontend on local machine.
- Django backend on local machine.
- MySQL in Docker.

Production:
- Frontend deployment.
- Backend deployment.
- Managed or hosted MySQL database.
- HTTPS.
- Secure environment configuration.
- Monitoring and logging.

Azure services and deployment design will be finalized before cloud deployment.

## 11. 🧪 Testing Architecture

- Backend unit testing.
- API testing using Postman.
- Frontend component testing.
- Integration testing.
- End-to-end checkout testing.
- Payment sandbox testing.
- Security and permission testing.

## 12. 🚀 Future Scalability

The architecture will be designed to support:

- More customers and products.
- Product recommendations.
- Advanced search.
- Multiple delivery locations.
- Promotional campaigns.
- Analytics and reporting.
- Improved caching and performance.

---

**Document Status:** Initial Architecture Planning  
**Next Step:** Database ER Diagram and Architecture Review.