# 🛒 MERN Commerce Store

<p align="center">
  <img src="./assets/banner.png" alt="MERN Commerce Store" width="100%">
</p>

<h3 align="center">
Modern Full-Stack E-Commerce Platform Built with MERN Stack
</h3>

<p align="center">
MongoDB • Express.js • React.js • Node.js
</p>

---

# 📖 Overview

MERN Commerce Store is a modern, scalable, and responsive e-commerce platform developed using the MERN Stack.

The platform allows customers to browse products, manage carts, place orders, make secure payments, and track purchases while providing administrators with complete control over products, users, orders, inventory, and analytics.

---

# 🚀 Tech Stack

## Frontend

- React.js
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS / Bootstrap
- React Query
- Context API

## Backend

- Node.js
- Express.js
- JWT Authentication
- Bcrypt Password Hashing
- Multer File Upload

## Database

- MongoDB
- Mongoose ODM

## Payment

- Stripe
- PayPal
- Cash On Delivery

## Deployment

- Vercel (Frontend)
- Render / Railway (Backend)
- MongoDB Atlas

---

# 🏗 Project Architecture

```text
┌────────────────────┐
│     Frontend       │
│      React.js      │
└─────────┬──────────┘
          │ REST API
          ▼
┌────────────────────┐
│      Express       │
│      Node.js       │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│      MongoDB       │
│     Database       │
└────────────────────┘
```

---

# 🎯 Main Features

## Customer Features

✅ User Registration

✅ Login & Logout

✅ JWT Authentication

✅ Product Search

✅ Product Filtering

✅ Product Categories

✅ Product Details

✅ Add To Cart

✅ Wishlist

✅ Checkout

✅ Payment Gateway

✅ Order Tracking

✅ Order History

✅ User Profile

✅ Product Reviews

---

## Admin Features

✅ Dashboard

✅ Product Management

✅ Category Management

✅ User Management

✅ Order Management

✅ Inventory Control

✅ Revenue Analytics

✅ Sales Reports

✅ Coupon Management

✅ Banner Management

---

# 📦 Modules

## Authentication Module

```text
Register
   ↓
Login
   ↓
JWT Token
   ↓
Protected Routes
```

Features:

- Sign Up
- Login
- Logout
- Forgot Password
- Reset Password
- Email Verification
- Role Based Access

---

## Product Module

```text
Products
   ├── Categories
   ├── Brands
   ├── Images
   ├── Reviews
   └── Ratings
```

Features:

- CRUD Operations
- Search Products
- Filter Products
- Sort Products
- Pagination

---

## Cart Module

```text
Product
   ↓
Add To Cart
   ↓
Update Quantity
   ↓
Checkout
```

Features:

- Add Product
- Remove Product
- Quantity Update
- Price Calculation
- Tax Calculation

---

## Wishlist Module

```text
Product
   ↓
Add Wishlist
   ↓
Save For Later
```

Features:

- Add Item
- Remove Item
- Move To Cart

---

## Order Module

```text
Cart
 ↓
Checkout
 ↓
Payment
 ↓
Order Created
 ↓
Order Tracking
```

Features:

- Place Order
- Cancel Order
- Track Order
- Order History

---

## Payment Module

Supported Payments:

- Stripe
- PayPal
- Razorpay
- COD

Flow:

```text
Checkout
   ↓
Payment Gateway
   ↓
Verification
   ↓
Success
```

---

## Review Module

```text
Customer
   ↓
Review Product
   ↓
Rating
   ↓
Feedback
```

Features:

- Ratings
- Reviews
- Product Feedback

---

## Notification Module

Features:

- Order Updates
- Payment Updates
- Promotional Notifications
- Email Notifications

---

# 🗄 Database Schema

## User

```js
{
  name,
  email,
  password,
  role,
  avatar,
  address
}
```

## Product

```js
{
  title,
  description,
  category,
  brand,
  price,
  stock,
  images,
  rating
}
```

## Order

```js
{
  user,
  products,
  paymentInfo,
  totalPrice,
  orderStatus
}
```

## Review

```js
{
  product,
  user,
  rating,
  comment
}
```

---

# 📁 Project Structure

```text
mern-commerce-store/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── redux/
│   │   └── utils/
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── uploads/
│
├── docs/
├── assets/
├── README.md
└── package.json
```

---

# 🔐 Security Features

- JWT Authentication
- Password Hashing (bcrypt)
- Protected Routes
- Role Authorization
- Input Validation
- Rate Limiting
- Helmet Security
- CORS Protection

---

# 📊 Future Roadmap

## Phase 1

- Authentication
- Products
- Categories
- Cart

## Phase 2

- Wishlist
- Reviews
- Orders
- Payments

## Phase 3

- Admin Dashboard
- Analytics
- Coupons
- Reports

## Phase 4

- AI Product Recommendations
- Chatbot Support
- Multi Vendor Marketplace
- Real-Time Notifications

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/mern-commerce-store.git
```

## Install Dependencies

### Frontend

```bash
cd client
npm install
```

### Backend

```bash
cd server
npm install
```

---

## Environment Variables

### Backend .env

```env
PORT=5000

MONGO_URI=

JWT_SECRET=

STRIPE_SECRET=

PAYPAL_CLIENT_ID=
```

---

## Run Application

### Backend

```bash
npm run dev
```

### Frontend

```bash
npm start
```

---

# 🖼 Planned Screens

### Customer

- Home Page
- Product Listing
- Product Details
- Cart
- Checkout
- Orders
- Profile

### Admin

- Dashboard
- Products
- Categories
- Orders
- Users
- Reports

---

# 👨‍💻 Author

Developed with ❤️ using MERN Stack

**Name:** Your Name

**GitHub:** https://github.com/yourusername

---

# ⭐ Support

If you like this project:

⭐ Star the repository

🍴 Fork the project

🚀 Contribute to the development

---

