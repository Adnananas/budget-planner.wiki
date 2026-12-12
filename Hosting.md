# Hosting

The released Docker images are hosted on Render (free plan).

| Part | Service | Source |
|---|---|---|
| Backend | Render web service | ghcr.io/<owner>/budget-backend:<tag> |
| Frontend | Render web service (nginx) | ghcr.io/<owner>/budget-frontend:<tag> |

- A published GitHub release builds both images and triggers the deploy hooks (see CI/CD Pipeline).
- Rollback: Actions, workflow "Rollback", enter an earlier tag.
- Version check: <backend URL>/api/version
- Free plan: the services sleep after 15 minutes without requests, the first call can take up to a minute, data is in memory and is lost on restart.

## Settings and secrets

| Name | Where | Purpose |
|---|---|---|
| PROD_API_URL | GitHub variable | backend URL baked into the frontend image |
| RENDER_BACKEND_HOOK, RENDER_FRONTEND_HOOK | GitHub secrets | Render deploy hooks |
| SONAR_TOKEN | GitHub secret | SonarCloud analysis |
| CORS_ALLOWED_ORIGINS, PORT | Render environment | allowed frontend origin, port 80 |
