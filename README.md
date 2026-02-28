# My Saloon — MERN Stack Booking App

A full-stack salon booking application built with **MongoDB, Express.js, React (Vite), and Node.js**.

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB running locally (`mongodb://localhost:27017`)

### Start the Backend
```bash
cd server
npm start
# Runs on http://localhost:5000
```

### Start the Frontend
```bash
cd client
npm run dev
# Runs on http://localhost:5173
```

## 📱 App Flow
1. **Phone Auth** → Enter mobile, receive & verify OTP
2. **Registration** → Enter Name, Age, Gender
3. **Home Screen** → Select category (Men/Women/Child) + sub-category (Hair/Body care)
4. **Stylist Selection** → Browse stylists sorted by rating, view certifications & gallery
5. **Cart** → Select appointment date & time, confirm booking
6. **Salon Selection** → View matched salons, accept request, proceed to pay
7. **Payment** → Pay Now or Pay Advance
8. **Profile** → Edit details, view order history
9. **Rating & Review** → Rate stylist with stars + written review

## 🗂️ Project Structure
```
saloon/
├── server/           ← Express + MongoDB backend
│   ├── models/       ← Mongoose schemas
│   ├── routes/       ← REST API routes
│   ├── middleware/   ← JWT auth middleware
│   ├── index.js      ← Server entry point
│   └── .env          ← MongoDB URI, JWT secret, Port
└── client/           ← React + Vite frontend
    └── src/
        ├── pages/    ← 9 screen components
        ├── components/ ← Navbar
        └── services/   ← Axios API service
```

## 🔑 Environment Variables

**server/.env**
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/mysaloon
JWT_SECRET=mysaloon_jwt_secret_key_2024
```

**client/.env**
```
VITE_API_URL=http://localhost:5000/api
```

## 📡 API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/send-otp` | Send OTP to mobile |
| POST | `/api/auth/verify-otp` | Verify OTP, get token |
| POST | `/api/customers/register` | Register customer details |
| GET/PUT | `/api/customers/:id` | Fetch/update profile |
| GET | `/api/stylists` | List all stylists |
| GET | `/api/stylists/:id` | Stylist detail |
| POST | `/api/appointments` | Create appointment |
| PUT | `/api/appointments/:id/*` | Update booking flow |
| POST | `/api/reviews` | Submit rating & review |
