# 🛒 GreenCart – Online Grocery Shopping Platform

GreenCart is a full-stack e-commerce web application designed to make online grocery shopping simple, convenient, and efficient. Users can browse grocery products, manage their shopping carts, create accounts, place orders, and make online payments through an intuitive interface.

## 🚀 Features

- **Product Browsing:** Explore and view available grocery products.
- **Shopping Cart:** Add, remove, and manage products in the cart.
- **User Authentication:** User registration and secure login.
- **Order Management:** Place and manage grocery orders.
- **Online Payments:** Integrated Stripe payment gateway.
- **Image Management:** Cloudinary integration for product images.
- **Responsive Interface:** User-friendly shopping experience.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token, bcryptjs |
| Payments | Stripe |
| Image Storage | Cloudinary |
| API Requests | Axios |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
greencart/
│
├── client/              # React frontend
│   ├── src/
│   └── package.json
│
├── server/              # Express backend
│   ├── configs/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB database
- Cloudinary account
- Stripe account
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ayaannn-ax/greencart.git
cd greencart
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

Open a new terminal at the project root:

```bash
cd server
npm install
```

### 4. Configure environment variables

Create a `.env` file inside both the `client` and `server` directories.

**Frontend (`client/.env`):**

```env
VITE_BACKEND_URL=http://localhost:4000
```

**Backend (`server/.env`):**

Configure the following environment variables using your own credentials:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
```

Keep all credentials private. Never commit `.env` files to GitHub.

### 5. Start the backend server

Open a terminal and navigate to the server directory:

```bash
cd server
npm run server
```

The backend server runs at:

```text
http://localhost:4000
```

### 6. Start the frontend application

Open another terminal and navigate to the client directory:

```bash
cd client
npm run dev
```

Open the local URL displayed in the terminal by Vite, usually:

```text
http://localhost:5173
```

Make sure both frontend and backend servers are running to use the application.

## 🔐 Security

- Environment variables for sensitive configuration.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Secure payment processing through Stripe.

## 👨‍💻 Maintainer

**Mohammed Ayaan**

- GitHub: https://github.com/ayaannn-ax

