# Deployment checklist

This repository contains a React/Vite frontend and an Express/MongoDB API. It is an MVP, not a production-audited service.

## Before deployment
1. Provision MongoDB and create a least-privilege database user.
2. Deploy the Node API with PORT, MONGODB_URI, JWT_SECRET and CLIENT_ORIGIN environment variables.
3. Set CLIENT_ORIGIN to the exact deployed frontend origin.
4. Run npm install and npm run build; deploy the dist directory to a static host.
5. Configure the frontend API base URL or a same-origin reverse proxy. The current Vite /api proxy is for local development only.
6. Test registration, login, profile update, project creation, join request and owner decision on staging.
7. Enable HTTPS, backups, monitoring, database network restrictions and provider-side secret storage.

## Security and product work still required
Add email verification, password reset, account deletion, abuse reporting, moderation, privacy/retention policy, automated tests and a security review before public launch. Do not use real sensitive personal information during testing.

No production environment, MongoDB database, domain or deployment is configured by this repository.