# 🛒 NK FOODS
## Premium Grocery E-commerce Platform


**📌 Document:** Software Requirements Specification (SRS)  
**🏷️ Version:** 1.0  
**📅 Status:** Planning  
**🎯 Project Type:** Full-Stack E-commerce Application

---

## 📖 1. Project Overview

NK FOODS is a professional full-stack online grocery e-commerce platform where customers can browse grocery products, search for items, add products to their shopping cart, place orders, make online payments and track deliveries.

The platform aims to provide a modern, convenient and user-friendly shopping experience inspired by leading e-commerce platforms like Flipkart.

### 🖥️ Main Interfaces
- 🛍️ Customer Shopping Website
- ⚙️ Admin Management Dashboard

## 🎯 2. Project Objectives

1. Build a professional online grocery shopping platform.
2. Allow customers to purchase grocery products online.
3. Provide secure user registration and login.
4. Support online payments and Cash on Delivery (COD), subject to business configuration.
5. Manage products, categories, inventory and orders.
6. Provide order tracking and notifications.
7. Build a responsive website for desktop and mobile users.
8. Develop a secure, scalable and maintainable application.

## 🧰 3. Technology Stack

| Layer | Technology |
|---|---|
| 🎨 Frontend | React.js |
| 💅 Styling | Tailwind CSS |
| 🐍 Backend Language | Python |
| 🚀 Backend Framework | Django |
| 🔌 API Framework | Django REST Framework |
| 🗄️ Database | MySQL |
| 🔗 API Communication | REST API |
| 🔐 Authentication | JWT |
| 📚 API Documentation | Swagger / OpenAPI |
| 🧪 Testing | Pytest, Postman |
| 🌿 Version Control | Git and GitHub |
| 🐳 Containerization | Docker |
| ⚙️ CI/CD | Azure DevOps Pipelines |
| ☁️ Cloud | Microsoft Azure |

## 👥 4. User Roles

### 🛍️ 4.1 Customer

Customers can:

- 📝 Register and log in.
- 🛒 Browse grocery products.
- 🔎 Search and filter products.
- 📦 View product details.
- ➕ Add products to cart.
- ❤️ Manage wishlist.
- 💳 Place orders and make payments.
- 📍 Manage delivery addresses.
- 🚚 Track orders.
- 📜 View order history.
- ⭐ Submit product ratings and reviews.
- 🔄 Request cancellations, returns or refunds according to business policies.

### 👨‍💼 4.2 Administrator

Administrators can:

- 🔐 Log in to the admin dashboard.
- 👤 Manage customer accounts.
- 📦 Add, update and delete products.
- 🗂️ Manage product categories.
- 📊 Manage product prices and stock.
- 📋 View and process orders.
- 🎟️ Manage discounts and coupons.
- 💰 Monitor payments and refunds.
- 📈 View sales reports and analytics.
- ⚙️ Manage website content and settings.

## ⚙️ 5. Functional Requirements

### 🔐 5.1 User Authentication

- Customer registration.
- Customer login and logout.
- Secure password hashing and storage.
- Forgot password and password reset.
- JWT-based authentication.
- Role-based authorization.

### 🛍️ 5.2 Product Management

- Display all available products.
- Display products by category.
- Product name, description and images.
- Product price and discounted price.
- Product quantity and stock availability.
- Product search.
- Product filtering and sorting.
- Product details page.

### 🛒 5.3 Shopping Cart

- Add products to cart.
- Remove products from cart.
- Increase or decrease product quantity.
- Calculate subtotal.
- Calculate applicable discounts.
- Calculate delivery charges.
- Display final payable amount.

### ❤️ 5.4 Wishlist

- Add products to wishlist.
- Remove products from wishlist.
- Move wishlist products to cart.

### 🧾 5.5 Checkout and Orders

- Select delivery address.
- Review cart items.
- Apply coupons.
- Calculate order total.
- Select payment method.
- Place an order.
- Generate a unique order number.
- Display order confirmation.

### 💳 5.6 Payment Management

The system should support integration with a payment gateway.

**Supported payment methods may include:**

- 📱 UPI.
- 💳 Debit and credit cards.
- 🏦 Net banking.
- 👛 Supported wallets.
- 💵 Cash on Delivery, if enabled.

**Payment requirements:**

- Secure payment gateway integration.
- Backend payment verification.
- Successful and failed payment handling.
- Payment transaction records.
- Refund processing.
- Protection against duplicate payment processing.

🔒 The platform must not store raw card details.

### 🚚 5.7 Order Management

Customers can:

- View previous orders.
- View order details.
- Track order status.
- Request cancellation when permitted.
- Request returns or refunds according to policy.

**📍 Order Status Workflow**

1. Pending
2. Confirmed
3. Processing
4. Packed
5. Shipped
6. Out for Delivery
7. Delivered
8. Cancelled
9. Return Requested
10. Refunded

### 📊 5.8 Admin Dashboard

The dashboard should provide:

- 👥 Total customers.
- 📦 Total products.
- 🛒 Total orders.
- 💰 Total revenue.
- ⏳ Pending orders.
- ⚠️ Low-stock products.
- 📋 Recent orders.
- 📈 Sales analytics.

### 📦 5.9 Inventory Management

- Maintain product stock quantities.
- Update stock after confirmed orders.
- Prevent orders exceeding available stock.
- Notify administrators about low stock.
- Maintain stock adjustment records.

### 🔔 5.10 Notifications

- Registration confirmation.
- Order confirmation.
- Payment status updates.
- Order status updates.
- Delivery notifications.
- Cancellation and refund updates.

## 🛡️ 6. Non-Functional Requirements

### 🔒 6.1 Security

- Secure password hashing.
- HTTPS in production.
- JWT authentication.
- Role-based access control.
- Input validation.
- Protection against common web attacks.
- Secure handling of API keys and secrets.
- Server-side payment verification.

### ⚡ 6.2 Performance

- Fast page loading.
- Efficient database queries.
- Optimized product images.
- Pagination for product listings.
- Efficient API responses.

### 📈 6.3 Scalability

The application architecture should support future growth in:

- Customers.
- Products.
- Orders.
- Traffic.
- Business locations.

### 🧩 6.4 Reliability

- Proper error handling.
- Database backups.
- Transaction-safe order processing.
- Logging and monitoring.
- Recovery from application failures.

### 📱 6.5 Usability

- Simple navigation.
- Responsive design.
- Clear product information.
- Easy checkout process.
- Accessible user interface.

## 🗄️ 7. Database Requirements

The database should support the following entities:

1. Users
2. Customer Profiles
3. Addresses
4. Categories
5. Products
6. Product Images
7. Inventory
8. Shopping Carts
9. Cart Items
10. Wishlists
11. Wishlist Items
12. Orders
13. Order Items
14. Payments
15. Coupons
16. Reviews
17. Notifications
18. Refunds

## 🔗 8. External Integrations

The platform may integrate with:

- 💳 Payment gateway.
- 📧 Email service.
- 📲 SMS or notification provider.
- 🚚 Delivery and shipment provider.
- ☁️ Cloud image storage.
- 📊 Analytics and monitoring services.

## 🧪 9. Testing Requirements

The application must include:

- Unit testing.
- API testing.
- Integration testing.
- Authentication testing.
- Payment workflow testing.
- Cart and checkout testing.
- End-to-end testing.
- Security testing.
- Performance testing.

## 🚀 10. Deployment Requirements

The platform should support:

- Docker-based development.
- Separate development and production environments.
- Automated CI/CD pipelines.
- Cloud deployment on Microsoft Azure.
- Environment-based configuration.
- Database backup and recovery.
- Application monitoring and logging.

## 📌 11. Project Scope

### ✅ Included in the Initial Project

- Customer website.
- Customer authentication.
- Product catalogue.
- Search and filtering.
- Shopping cart.
- Wishlist.
- Checkout.
- Payment gateway test integration.
- Order management.
- Admin dashboard.
- Inventory management.
- Testing and deployment.

### 🔮 Future Enhancements

- Android and iOS applications.
- Multiple sellers.
- Multiple warehouse management.
- Advanced recommendation engine.
- AI-powered product recommendations.
- Loyalty and reward points.
- Advanced delivery partner integration.

## 🏆 12. Project Success Criteria

The project will be considered functionally complete when:

1. Customers can register and log in.
2. Customers can browse and search products.
3. Customers can add products to their cart.
4. Customers can place orders.
5. Payment gateway test transactions work correctly.
6. Customers can view order history and status.
7. Administrators can manage products and orders.
8. Inventory updates correctly.
9. All critical workflows pass testing.
10. The application can be deployed successfully.

---

## 🎉 End of Document

**NK FOODS – Making Grocery Shopping Simple, Secure & Convenient.**

*Document Owner: NK FOODS Development Team*  
*Document Type: Software Requirements Specification (SRS)*