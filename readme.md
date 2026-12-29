# Sports Facility Booking Platform — Backend API

REST API for booking sports facilities: users sign up and log in, browse facilities, check time-slot availability, and create bookings; admins manage facilities and see all bookings. Built with Express, TypeScript, and MongoDB (Mongoose), with JWT authentication, role-based authorization, and Zod request validation.

**Deployed API:** https://sports-facility-booking-platform-eight.vercel.app

## Features

- User signup with bcrypt-hashed passwords and JWT login
- Role-based access control (`admin` / `user`) enforced by an auth middleware
- Facility CRUD — create, update, and delete are admin-only; listing and details are public
- Booking creation for users, per-user booking lists, admin view of all bookings, and booking cancellation
- Availability checking for a facility on a given date (free time slots computed from existing bookings)
- Payment success/failure callback endpoints for the payment gateway flow
- Testimonial/review creation endpoint
- Centralised error handling (Zod, Mongoose validation/cast/duplicate errors mapped to consistent responses)
- Every request body validated with Zod schemas via a `validateRequest` middleware

## Tech Stack

- Node.js + Express 4 + TypeScript
- MongoDB with Mongoose 8
- JSON Web Tokens (`jsonwebtoken`) + `bcrypt`
- Zod for validation
- CORS, dotenv
- ESLint + Prettier; deployed on Vercel (`vercel.json`)

## API Overview

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/api/user/signup` | Public | Register a user |
| GET | `/api/user` | Public | List users |
| GET | `/api/user/:email` | Public | Get a user by email |
| POST | `/api/auth/login` | Public | Log in, receive JWT |
| POST | `/api/facility` | Admin | Create a facility |
| PUT | `/api/facility/:id` | Admin | Update a facility |
| DELETE | `/api/facility/:id` | Admin | Delete a facility |
| GET | `/api/facility` | Public | List facilities |
| GET | `/api/facility/:id` | Public | Facility details |
| POST | `/api/bookings` | User | Create a booking |
| GET | `/api/bookings` | Admin | List all bookings |
| GET | `/api/bookings/user/:id` | User | A user's bookings |
| DELETE | `/api/bookings/:id` | User | Cancel a booking |
| GET | `/api/check-availability` | Public | Available slots for a date |
| POST | `/api/payment/success` | Public | Payment success callback |
| POST | `/api/payment/failed` | Public | Payment failure callback |
| POST | `/api/testimonial-review/create` | Public | Create a testimonial review |

## Getting Started

```bash
git clone https://github.com/aliashraftamim/sports-facility-booking-platform.git
cd sports-facility-booking-platform
npm install
```

Create a `.env` file in the project root (see `.env.example`):

```bash
NODE_ENV=development
PORT=5000
DATABASE_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
BCRYPT_SALT=12
JWT_ACCESS_SECRET_KEY=your_jwt_secret
STORE_ID=your_payment_store_id
SIGNATURE_KEY=your_payment_signature_key
PAYMENT_URL=https://sandbox.example-payment-gateway.com/pay
```

Run in development:

```bash
npm run dev
```

Production: `npm run build` then `npm start`. Lint with `npm run lint`.

## Project Structure

```text
src/
├── app.ts                  # Express app and route mounting
├── server.ts               # DB connection + HTTP server bootstrap
└── app/
    ├── config/             # Environment configuration
    ├── middleware/         # auth, validateRequest, globalErrorHandler
    ├── error/              # Error handlers (Zod, cast, duplicate, validation)
    ├── interface/          # Shared error types
    ├── utils/              # catchAsync helper
    └── modules/
        ├── Auth/           # Login
        ├── User/           # Signup and user queries
        ├── Facility/       # Facility CRUD
        ├── Booking/        # Booking create/list/cancel
        ├── Availability/   # Free-slot calculation
        ├── Payment/        # Payment callbacks
        └── TestimonialReview/
```

Each module follows the same pattern: `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.model.ts`, `*.interface.ts`, and `*.validation.ts`.
