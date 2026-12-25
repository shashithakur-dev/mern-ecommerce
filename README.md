# MERN E-Commerce

A full-stack E-Commerce web application built using the MERN stack (MongoDB, Express.js, React.js, and Node.js). It provides a complete online shopping experience with product management, user authentication, shopping cart, order processing, and payment integration.

## Features

### User Features
- User registration and login
- Secure authentication
- Browse and search products
- Product details and categories
- Shopping cart management
- Checkout and order placement
- Stripe payment integration
- User profile management
- Order history
- Forgot password and reset password

### Admin Features
- Admin authentication
- Product management
- Category management
- Brand management
- Order management
- User management
- Protected admin routes

## Tech Stack

| Frontend | Backend | Database & Services |
|---|---|---|
| React.js | Node.js | MongoDB |
| Redux Toolkit | Express.js | Mongoose |
| React Router | Passport.js | Stripe |
| Tailwind CSS | JWT | REST API |

## Project Structure

```text
mern-ecommerce/
│
├── backend/
│   ├── controller/
│   ├── model/
│   ├── routes/
│   ├── services/
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── features/
│   │   └── pages/
│   └── package.json
│
├── .gitignore
└── README.md
```

## Installation & Setup

### Prerequisites

Make sure you have installed:

- Node.js and npm
- MongoDB
- Git

### 1. Clone Repository

```bash
git clone https://github.com/shashithakur-dev/mern-ecommerce.git
cd mern-ecommerce
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=8080
MONGODB_URL=mongodb://127.0.0.1:27017/ecommerce
JWT_SECRET_KEY=your_jwt_secret
SESSION_KEY=your_session_secret
STRIPE_SERVER_KEY=your_stripe_secret_key
ENDPOINT_SECRET=your_stripe_webhook_secret
```

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install --legacy-peer-deps
npm start
```

## Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8080 |

## Environment Configuration

Configure your own MongoDB connection and Stripe credentials in the backend `.env` file.

**Security:** Never commit `.env` files, API keys, passwords, or database credentials to GitHub.

## Future Improvements

- Enhanced product search and filtering
- Improved responsive design
- Additional payment options
- Performance optimization
- Enhanced security

## Author

**Shashi Thakur**

- GitHub: [@shashithakur-dev](https://github.com/shashithakur-dev)
- Portfolio: [www.shashithakurdev.com](https://www.shashithakurdev.com/)

---

If you like this project, consider giving it a star!