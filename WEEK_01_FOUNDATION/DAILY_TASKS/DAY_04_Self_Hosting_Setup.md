# DAY 4: Self-Hosting Setup
**Week:** 1 — Foundation  |  **Time:** 2-3 hours  |  **Difficulty:** Beginner

## 🎯 What You'll Learn
- How to deploy n8n on Render's free tier using Docker
- Why free-tier services sleep after inactivity and how a cronjob keep-alive fixes it
- How to attach a persistent PostgreSQL database so workflows survive restarts
- How n8n's owner account protects a publicly reachable instance, and why you must create it straight after deploying

## 🎥 Watch First
- [How To Self-Host N8N For FREE (In 4 Minutes)](https://www.youtube.com/watch?v=kk0nkfdmg5s) — watch for the exact Dockerfile/render.yaml structure and the moment they configure `WEBHOOK_URL`, since a wrong webhook URL is the #1 cause of "my webhooks don't work in production."

## 🛠️ Build It: Step-by-Step
1. Create a free account at render.com (sign up with GitHub) and verify your email.
2. Create a new GitHub repository and add a `Dockerfile` based on `n8nio/n8n`, setting `WEBHOOK_URL=https://<your-app-name>.onrender.com`. You don't set a username or password here: n8n removed the old `N8N_BASIC_AUTH_*` variables and now uses its own user accounts instead.
3. Add a `render.yaml` declaring a `web` service of `env: docker`, `plan: free`, pointing at your Dockerfile, and push both files to GitHub.
4. In the Render dashboard, click **New +** → **Web Service**, connect your repo, and deploy. Wait for the build to go green, then open the Render-provided URL **straight away**. n8n shows a "Set up owner account" screen: enter your email and a strong password. Until you do this, anyone who finds the URL can claim the instance as theirs.
5. Create a Render **PostgreSQL** database (New + → PostgreSQL, free plan). Copy its host/port/database/user/password into your `render.yaml` env vars (`DB_TYPE=postgresdb`, `DB_POSTGRESDB_HOST`, etc.). In the same place, add `N8N_ENCRYPTION_KEY` with a long random value (run `openssl rand -hex 32` to make one) and keep a copy in your password manager. n8n uses it to lock your saved credentials; without a fixed one, a redeploy can make a new key and your credentials stop opening. Then redeploy.
6. Sign up for a free cron service (cron-job.org or UptimeRobot) and configure it to GET your Render URL every 10 minutes so the free instance doesn't sleep.
7. Log into your deployed n8n instance and confirm any workflow you create there is still present after triggering a manual redeploy (proves the database is actually persisting data, not the ephemeral filesystem).

**Stuck?** There's no EXAMPLES workflow for infrastructure setup — if the Docker deploy fails, check Render's build logs tab first; most failures are a missing/misnamed env var.

## 🔑 Credentials Needed
- Render account (free)
- GitHub account (free, for the repo Render deploys from)
- A cron/uptime service account (cron-job.org or UptimeRobot, free)

## ✅ Definition of Done
- [ ] Your n8n instance is reachable at a public `https://` URL and asks for your owner account's email and password
- [ ] A workflow you create survives a manual redeploy (confirms PostgreSQL is connected, not just the container filesystem)
- [ ] Your cron/uptime service shows at least one successful ping to your n8n URL in its logs
- [ ] You can locate your `WEBHOOK_URL` env var and explain why it must match your public domain exactly

## 🐛 Common Pitfalls
- **`WEBHOOK_URL` left as localhost:** Webhooks will silently fail in production if this still points at `localhost` instead of your Render URL — always double check it after deploy.
- **Forgetting the keep-alive:** Without a cron ping, Render's free tier sleeps after ~15 minutes idle, so the *next* incoming webhook gets a cold-start delay or drops entirely.
- **Database env vars typo'd:** A single wrong character in `DB_POSTGRESDB_HOST` silently falls back to n8n's local SQLite, so your data looks fine until the container restarts and wipes it — verify by checking Render's Postgres connection string exactly.

## 🏭 Industry Track Application
Name your Render service to reflect your chosen industry track's use case (e.g., `fintech-automation-prod`), and write two sentences in your notes on what production concern matters most for that industry — e.g., stricter access control for Fintech/HealthTech (use a password manager for your owner password and turn on two-factor authentication under Settings → Personal now, not later), or uptime guarantees for E-commerce.
