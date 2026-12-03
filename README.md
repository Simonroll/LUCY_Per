# Shopee E-Commerce Simulation (LAB211 - Group 6)

A full-stack e-commerce web platform simulation inspired by Shopee, built with Java Servlet/JSP, SQL Server, and Python simulation/stress-testing tools.

### Documentation Links
- **Project Proposal:** `docs/analysis/proposal.md`
- **Database Schema & ERD:** `docs/analysis/erd_schema.md`
- **Class Diagram & Flowcharts:** `docs/analysis/class_diagram.md`, `docs/analysis/flowcharts.md`

---

## 1. Tech Stack & Project Structure

- **Backend:** Java (Servlet, JSP, JDBC, Jakarta Mail)
- **Frontend:** HTML5, CSS3, JavaScript, JSP
- **Database:** Microsoft SQL Server
- **Data & Simulation Tools:** Python (`ProjectB_Simulator`), Java CSV-to-SQL migration utilities

```text
├── data/                         # Sample CSV datasets and scraper scripts
├── docs/                         # System analysis, ERD, flowcharts, and development logs
├── src/
│   ├── core_app/shopee/
│   │   ├── src/main/java/
│   │   │   ├── controller/       # Servlets & filters (Auth, Home, Cart, Checkout, Admin, Seller)
│   │   │   ├── dal/              # DAO classes & DBContext / DBInit
│   │   │   ├── model/            # Domain models & DTOs
│   │   │   ├── service/          # Bulk data generation & CSV migration services
│   │   │   ├── util/             # EmailService, PasswordService, QR/Image helpers
│   │   │   └── listener/         # AppStartupListener
│   │   ├── src/main/webapp/      # JSP pages, CSS, JS, and static assets
│   │   └── ProjectB_Simulator/   # Python simulator & stress-testing scripts
│   └── simulator/                # Java Simulator module
└── README.md
```

---

## 2. Core Features Overview

### Storefront & Product Discovery
- Homepage catalog browsing, category filtering, keyword search, shop storefront, and flash sale views (`HomeServlet`, `SearchServlet`, `ProductDetailServlet`, `ShopServlet`, `FlashSaleServlet`).

### Authentication & User Management
- Standard registration/login with email verification, OTP verification, QR login, and OAuth callbacks (`LoginServlet`, `RegisterServlet`, `VerifyOtpServlet`, `QrLoginServlet`, `GoogleLoginServlet`, `FacebookLoginServlet`).
- User profile, address book, password updates, vouchers, coins, wishlist, and purchase history (`UserProfileServlet`, `UserAddressServlet`, `UserPurchaseServlet`, `WishlistServlet`).

### Cart, Checkout & Order Flow
- Shopping cart management, direct buy-now flow, checkout processing, order confirmation, and product reviews (`CartServlet`, `AddToCartServlet`, `BuyNowServlet`, `CheckoutServlet`, `ConfirmReceivedServlet`, `SubmitReviewServlet`).

### Seller & Admin Operations
- Seller onboarding and product management (`SellerOnboardingServlet`, `ProductManageServlet`).
- Admin dashboard for managing users, shops, products, categories, orders, reviews, roles, audit logs, anomaly detection, and bulk CSV import/generation (`AdminServlet`, `AdminProductServlet`, `AdminOrderServlet`, `AdminImportServlet`, `AdminBulkGenerateServlet`, `AdminAuditLogServlet`).

---

## 3. Implementation Details & Key Modules

### 1. Product Category System (End-to-End)
- **Database Design:** Structured the `Categories` table (`id`, `name`) with seeded marketplace categories and linked `category_id` as a foreign key on `Products` in SQL Server.
- **Model & Data Access Layer:** Implemented `Category.java`, extended `Product.java` with `categoryId`, and built category query/filtering methods in `ProductDAO.java` (`getAllCategories`, `getProductsByCategory`, `insertProduct`).
- **Controller & UI Integration:** Connected category filtering in `HomeServlet.java` (`cid` query parameter) to `shopee_home.jsp`, and integrated category selection into product management (`ProductManageServlet.java`) and admin CSV import (`AdminImportServlet.java` / `admin_import.jsp`).

### 2. Synthetic Data Generation & CSV-to-SQL Migration Pipeline
- **Dataset Generator (`DataGenerator.java`):** Built the CSV generator producing `categories.csv`, `products.csv`, `product_variants.csv`, `users.csv`, `shops.csv`, `orders.csv`, `order_items.csv`, and `vouchers.csv`, using category-matched naming pools (`PROD_TYPES_BY_CAT`) and MD5-hashed credentials so seeded accounts can log in directly.
- **Database Migration (`MigrationService.java`):** Implemented bulk CSV-to-SQL Server imports (`importUsers`, `importProducts`, `cleanDatabase`), handling foreign-key constraint ordering across `Categories`, `Products`, and `ProductVariants` alongside `DBContext.java` configuration.
- **Simulator Integration:** Connected order/item timestamp and revenue generation logic with the `Simulator` module while keeping packages cleanly separated.

### 3. User Authentication & Email Verification
- **Auth Flow (`RegisterServlet.java`, `LoginServlet.java`, `UserDAO.java`):** Handled registration validation, consistent MD5 password hashing across registration/login/seeding, and `is_verified` account checks during login.
- **Email Verification (`EmailService.java`):** Migrated mail handling from `javax.mail` to `jakarta.mail` for Tomcat 10+ / Jakarta EE compatibility, offloaded SMTP dispatch to a background thread to avoid blocking requests, and configured token-based verification links.

### 4. Build, Deployment & Concurrency Handling
- Configured and troubleshot NetBeans/Tomcat redeployment flows, inspected `StressTestServlet.java` / `StressDAO.java` concurrency behavior under simulated load, and maintained clean repository/build-artifact boundaries.

---

## 4. Team Members

- Nguyễn Hoàng Hưng
- Đinh Thành Trung
- Lê Trần Quốc Dũng
- Lê Đỗ Hoàng Phúc
