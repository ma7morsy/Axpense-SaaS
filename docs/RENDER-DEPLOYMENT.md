# Render deployment (preview)

This repository includes a Render Blueprint at `render.yaml` for a preview deployment:
- ASP.NET Core API as a Docker web service
- React/Vite frontend as a static site
- Render-managed PostgreSQL

## Deploy

1. Push/merge this configuration to `main`.
2. Create or sign in to a Render account and connect GitHub.
3. In Render, choose **New → Blueprint**, select `ma7morsy/Axpense-SaaS`, branch `main`, and apply `render.yaml`.
4. Wait for the database, API, and frontend services to finish deploying.
5. Confirm the API health endpoint at `https://axpense-api.onrender.com/ready`.
6. Open `https://axpense-web.onrender.com` and register a new organization.

The Blueprint generates a JWT signing key and configures the frontend origin for API CORS.

## Important free-tier limitations

This is a temporary preview environment, not production hosting:
- Free API services sleep after 15 minutes without traffic and can take about a minute to wake.
- Free Render PostgreSQL databases expire after 30 days, have 1 GB storage, and do not include backups.
- Free service filesystems are ephemeral. Uploaded driver documents, vehicle photos, inspection evidence, and company logos must be moved to durable object storage before real customer use.
- Render may restart free services at any time.

Before production, use a paid database with backups and configure persistent/object storage for uploaded files. Replace the public development JWT key currently present in the repository's appsettings file; the Render Blueprint generates a separate production key, but the committed development key should not be reused.

## CI

GitHub Actions builds the .NET solution and React/Vite frontend on pull requests and pushes to `main`. Render auto-deploys after changes reach `main`.
