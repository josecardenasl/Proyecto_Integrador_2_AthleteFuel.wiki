# MVP Development V1 – Sprint 1

## Sprint Goal

Implement the system’s foundational capabilities: user authentication (registration, login, logout, profile) and the first dashboard features (workout and supplement management).

---

## Technology Stack

| Layer | Technology |
|------|------------|
| Frontend | React 18 + Vite + Tailwind CSS |
| Backend | Node.js + Serverless Framework (AWS Lambda) |
| Database | DynamoDB (local development using DynamoDB Local) |
| Authentication | JWT (JSON Web Tokens) + bcryptjs |
| Local Infrastructure | serverless-offline + DynamoDB Local |

---

## Implemented Features

### Backend — Lambdas

| Lambda | Method | Endpoint | Description |
|--------|--------|----------|-------------|
| `register.js` | POST | `/auth/register` | Registration with validation, unique email, bcrypt hashing |
| `login.js` | POST | `/auth/login` | Authentication and JWT generation |
| `profile.js` | GET | `/auth/profile` | Retrieve user data from JWT token |
| `updateProfile.js` | PUT | `/auth/profile` | Update training goals |
| `createWorkout.js` | POST | `/workouts/create` | Create workout plan associated with the user |
| `getWorkouts.js` | GET | `/workouts/list` | Retrieve workouts for authenticated user |
| `createSupplement.js` | POST | `/supplements/create` | Register supplement with dosage and timing |
| `getSupplements.js` | GET | `/supplements/list` | Retrieve supplements for authenticated user |

---

### Frontend — Pages and Components

| File | Description |
|------|-------------|
| `Login.jsx` | Login form with error handling |
| `Register.jsx` | Registration form with required field validation |
| `Dashboard.jsx` | Main view with profile, stats, workouts, and supplements |
| `Navbar.jsx` | Navigation bar with username and logout |
| `WorkoutForm.jsx` | Modal to create workouts (name, type, duration, notes) |
| `SupplementForm.jsx` | Modal to register supplements (name, dosage, timing, notes) |
| `ProfileForm.jsx` | Modal to configure user training goals |
| `api.js` | Centralized service handling all backend calls + JWT headers |

---

## Sprint Technical Debt

| User Story | Reason |
|------------|--------|
| US-04 – Password Recovery | Requires integration with an external email service (SendGrid/SMTP), which is out of scope for the initial MVP |