# YourPOS - Modern Point of Sale System

YourPOS is a comprehensive, full-stack Point of Sale (POS) and inventory management web application built with modern web technologies. This project is designed to handle daily store operations including sales processing, inventory tracking, repair management, and analytics.

---

## 🚀 Tech Stack & Architecture

This project is built using the **MERN-like** stack, but optimized for the modern web with Next.js:

- **Frontend / Framework:** [Next.js 14](https://nextjs.org/) (App Router)
- **UI Library:** [React 18](https://react.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) for utility-first, responsive design
- **Icons:** [Lucide React](https://lucide.dev/)
- **Database:** [MongoDB](https://www.mongodb.com/) (accessed via [Mongoose](https://mongoosejs.com/) ORM)
- **Authentication:** [NextAuth.js](https://next-auth.js.org/) (v4) for secure session management
- **PDF Generation:** `jspdf` and `jspdf-autotable` for generating receipts

### Architecture Overview

The application follows the **Next.js App Router** paradigm, where both the frontend UI and backend API routes are co-located in the `app/` directory:

1. **`app/api/` (Backend):** Contains Serverless API routes that act as the backend. These routes securely connect to MongoDB using Mongoose, verify authentication sessions using NextAuth, and handle all CRUD operations (Create, Read, Update, Delete) for sales, products, repairs, and settings.
2. **`app/` (Frontend):** Contains React Server Components and Client Components (`'use client'`) that render the UI.
3. **`models/`:** Defines the Mongoose schemas representing the database structure (e.g., `Product`, `Sale`, `StoreSettings`).
4. **`lib/`:** Contains utility files such as database connection logic (`mongodb.js`) and NextAuth configuration (`auth.js`).

---

## ✨ Core Features

### 1. Authentication & Security
- Secure login and session handling using **NextAuth**.
- API routes are protected by checking `getServerSession(authOptions)` to ensure only authenticated users can access or modify store data.

### 2. Point of Sale (POS)
- **Sales Processing:** Cashiers can add products to a cart, apply discounts, calculate taxes, and checkout.
- **Stock Management:** Completing a sale automatically deducts the sold quantity from the inventory (`Product.stock`).
- **Receipts:** Auto-generates incremental receipt numbers and allows printing PDF receipts using `jspdf`.

### 3. Inventory & Products
- Full CRUD operations for products.
- Tracks product names, SKUs, pricing (cost & retail), and stock levels.

### 4. Repair Management
- Dedicated system for stores that also offer repair services.
- Manages **Repair Categories** and individual **Repair Tickets** for customers.

### 5. Settings & Customization
- Store owners can customize global settings like Store Name, Address, Contact Info, Default Currency, and Tax Rates.

---

## 🧠 How the Code Works (For Teaching)

When teaching this codebase, here is the basic flow of data you can explain:

1. **Database Connection:** When a request hits an API route (e.g., `/api/sales`), the server first calls `connectDB()` from `lib/mongodb.js`. Mongoose establishes a cached connection to the MongoDB cluster.
2. **Authorization Check:** The API route calls `getServerSession(authOptions)`. If there is no valid session cookie, it immediately returns a `401 Unauthorized` error.
3. **Data Processing:**
   - **GET Requests:** The server uses Mongoose to query the database (e.g., `Sale.find({ userId })`) and returns JSON to the frontend.
   - **POST Requests:** The server extracts the body (e.g., cart items), validates stock levels, creates a new Mongoose document (`new Sale({...})`), updates related documents (reducing `Product.stock`), and saves them using `.save()`.
4. **Frontend Rendering:** The React frontend fetches this JSON data using hooks or Server Components and dynamically updates the Tailwind-styled UI.

---

## 🛠️ Getting Started Locally

### Prerequisites
- Node.js (v18 or higher)
- MongoDB connection string (Local or MongoDB Atlas)

### Setup Instructions

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Environment Variables:**
   Create a `.env.local` file in the root directory and add the following keys:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   NEXTAUTH_SECRET=a_random_secure_string_for_encryption
   NEXTAUTH_URL=http://localhost:3000
   ```

3. **Run the Development Server:**
   ```bash
   npm run dev
   ```
   *The app will be available at [http://localhost:3000](http://localhost:3000)*

4. **Build for Production:**
   ```bash
   npm run build
   npm start
   ```

---

## 🚀 Deployment

This project is optimized for deployment on **Vercel**. 
1. Connect your GitHub repository to Vercel.
2. Add your `.env.local` keys to the Vercel Environment Variables dashboard.
3. Vercel will automatically build (`npm run build`) and deploy your serverless application.
