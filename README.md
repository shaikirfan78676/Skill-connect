# SkillSync — Collaboration MVP

A skill-first collaboration platform where members create profiles, publish projects, discover opportunities, request to join projects, and accept or decline incoming requests.

## Implemented
- Email/password registration and login
- JWT-protected account and profile editing
- Professional headline, bio and skills
- Public project discovery and authenticated project creation
- Collaboration requests with owner accept/decline workflow
- MongoDB persistence, bcrypt password hashing, Helmet, API rate limiting and request size limits
- Responsive React interface

## Stack
React 18 + Vite, Node.js + Express, MongoDB + Mongoose, JWT + bcryptjs.

## Run locally
Requirements: Node.js 20+ and MongoDB (local or Atlas).
1. Copy .env.example to .env.
2. Set MONGODB_URI and a long random JWT_SECRET.
3. Run npm install.
4. Run npm run dev.
5. Open http://localhost:5173. The API runs at http://localhost:5000.

For a production build, run npm run build. Deploy the dist folder to a static host and the API to a Node host, set CLIENT_ORIGIN to the exact frontend origin, and configure secrets in the host environment. The API server does not currently serve the frontend build.

## API
- POST /api/auth/register, POST /api/auth/login
- GET /api/health, GET /api/projects
- GET/PATCH /api/me, GET /api/users
- POST /api/projects, POST /api/projects/:id/requests
- GET /api/requests/incoming, PATCH /api/requests/:id

## Not implemented yet
Real-time chat/notifications, file uploads, password reset/email verification, OAuth, moderation/reporting, automated tests, CI, production deployment and privacy/legal review. This repository is not hosted as a live service until infrastructure is configured and deployed.

Never commit .env or production credentials. Use HTTPS, a restricted MongoDB user, a strong unique JWT secret, exact CORS origins, and review privacy, data retention, abuse reporting and account deletion before inviting public users.