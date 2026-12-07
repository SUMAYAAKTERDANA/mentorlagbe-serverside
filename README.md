# MentorLagbe - Server API

This is the backend server for the MentorLagbe platform, built with Node.js, Express, MongoDB, and Better Auth.

## 🛠️ Tech Stack
- Node.js & Express.js
- MongoDB (Mongoose)
- Better Auth (JWT & Session)
- Stripe Payment Gateway
- ImgBB API (Image Upload)

## 🔐 Environment Variables
To run this project locally, you need to add the following environment variables to your `.env` file:
- `PORT`
- `MONGODB_URI`
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`
- `IMGBB_API_KEY`
- `STRIPE_SECRET_KEY`
- `CLIENT_URL`

## 🚀 Setup Instructions
1. Clone the repository.
2. Install dependencies: `npm install`
3. Create a `.env` file and add the variables mentioned above.
4. Run the server: `node index.js`
5. (Optional) Seed initial data: `node seed.js`

## 📦 Key Features
- Role-based authentication (Student, Tutor, Admin)
- Tuition post management & Admin approval
- Student application tracking
- Stripe payment integration for Pro plans
- Image upload via ImgBB