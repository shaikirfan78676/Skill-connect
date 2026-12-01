# Deployment Notes — SkillSync

> **Status: not deployable as a full application in the current repository snapshot.**
>
> The current default branch does not contain the backend/ or frontend/ directories, package manifests, API routes, database models, or application entry points referenced by the older instructions. Do not follow these steps as if a working MERN application already exists.

This document is retained only as a planning reference for a future implementation. Before using any deployment provider, first commit and test the actual frontend and backend applications, document their real build/start commands, and verify environment variable names from source code.

## Proposed future hosting architecture

- Frontend: static hosting provider
- Backend: Node.js hosting provider
- Database: MongoDB Atlas
- File storage: Cloudinary, only if file uploads are implemented

These are proposed choices, not active integrations or deployed services.

## Security requirements before deployment

- Keep secrets in provider-side environment settings, never in Git.
- Use a strong, unique JWT secret if JWT authentication is implemented.
- Restrict database network access and use least-privilege database credentials.
- Configure CORS for the exact production frontend origin.
- Validate and limit file uploads if upload functionality is implemented.
- Add authentication, authorization, rate limiting, logging and automated tests before public launch.

## Required next steps

1. Implement the frontend and backend folders.
2. Add package manifests and verified scripts.
3. Implement and test API endpoints and database models.
4. Add automated tests and a health endpoint.
5. Update this guide with commands that match the committed code.
6. Deploy to staging, test the full workflow, then consider production.
