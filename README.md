# 🌾 Agriculture E-Commerce Platform - Backend API

[![Node.js](https://img.shields.io/badge/Node.js-v18.x-green.svg)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v4.x-lightgrey.svg)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-green.svg)](https://www.mongodb.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📌 Overview
The **Agriculture E-Commerce Backend API** powers the digital marketplace connecting farmers directly with agricultural input suppliers, buyers, and consumers. Built with Node.js and Express, it handles product catalog management, order processing, user authentication, and inventory tracking.

## ✨ Key Features
- 🔑 **Authentication & Authorization**: JWT-based secure user authentication for Farmers, Buyers, and Admin roles.
- 📦 **Product Management**: Endpoints for listing agricultural seeds, fertilizers, equipment, and fresh farm produce.
- 🛒 **Shopping Cart & Checkout**: Real-time order creation, cart state management, and price calculations.
- 📈 **Order Tracking**: Order lifecycle updates (Pending, Processing, Shipped, Delivered).
- 🛡️ **RESTful API Architecture**: Standardized JSON responses, error handling middleware, and route validation.

## 🛠️ Tech Stack
| Category | Technology |
|---|---|
| **Runtime** | Node.js |
| **Framework** | Express.js |
| **Database** | MongoDB / Mongoose |
| **Authentication** | JSON Web Tokens (JWT) & bcryptjs |
| **Environment** | dotenv |

## 📁 Directory Structure
```
agri_ecommerce_backend/
├── config/             # Database connection & env configurations
├── controllers/        # Request handlers & business logic
├── middleware/         # Auth verification & error handling
├── models/             # Mongoose schemas (User, Product, Order)
├── routes/             # API endpoint routes
├── .env.example        # Environment variable template
├── package.json        # Dependencies & scripts
└── server.js           # Express server entry point
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16.0 or higher)
- MongoDB server running locally or MongoDB Atlas URI

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/sreenath1212/apas-agri-horty-backend.git
   cd apas-agri-horty-backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment variables:
   Create a `.env` file in the root directory:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/agri_db
   JWT_SECRET=your_super_secret_jwt_key
   ```
4. Start the server:
   ```bash
   # Development mode
   npm run dev

   # Production mode
   npm start
   ```

## 📄 License
Distributed under the MIT License.
