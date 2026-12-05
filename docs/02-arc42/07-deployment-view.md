# 7. Deployment view

Nothing in the repository deploys itself. The repository has no `Dockerfile`, no CI workflow and no hosting file such as `vercel.json`. Each project runs on the developer's machine with Node.js and npm. The VPS project is meant for a VPS host, but the repository does not describe that host. The deployment diagram is on [C4 Deployment](../03-c4-model/05-deployment.md).

## Run commands

Install dependencies first with `npm install` in each project folder.

| Project | Folder to run from | Build | Run (development) | Run (start) | Port |
|---------|--------------------|-------|-------------------|-------------|------|
| LogIn Server | `LogIn Page` | Not applicable: no build step | `node backend/server.js` | Same command | 3001, fixed in code |
| Foodio Web App | `Restaurant Website/foodio` | `npm run build` (runs `next build`) | `npm run dev` (runs `next dev`) | `npm start` (runs `next start`) | 3000 by default (`Restaurant Website/foodio/.claude/launch.json` also uses 3000) |
| VPS Production Server | `VPS Production/Server` | Not applicable: no build step | `npm start` (runs `node index.js`) | `npm start` | Value of the `PORT` variable |

The lock files are `LogIn Page/package-lock.json`, `Restaurant Website/foodio/package-lock.json` and `VPS Production/Server/package-lock.json`. The LogIn Page is opened in the browser from `LogIn Page/index.html` after the server starts (see the README).

## Environments

Only the local environment is visible. No preview or production environment is configured in the repository.

## Environment variables

| Name | Purpose | Required |
|------|---------|----------|
| `PORT` | Port that the VPS Production Server listens on (`VPS Production/Server/index.js`, read with `process.env.PORT`) | Yes for that server. The code sets no default |

No other environment variable is read in the code. The root `README.md` and `ARCHITECTURE.md` mention a dotenv-style file for the VPS server, but no loader is installed (see R5 in [section 11](11-risks-and-technical-debt.md)).

The `.gitignore` files exclude `.env` in `VPS Production/` and in `Restaurant Website/` (including `.env.local` and `.env.*.local`). The root `.gitignore` excludes only `node_modules/`, `.DS_Store` and `*.log`, so it does not cover env files (see R16).

## Not applicable items

- Container image: no `Dockerfile` in the repository.
- CI pipeline: no workflow in `.github/`. (no CI workflow folder in the repository)
- Hosting configuration: no `vercel.json` or other hosting file. The Foodio app is not published from this repository.
- Database migrations: not applicable, no database is used.

**Evidence:** `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`, `Restaurant Website/foodio/package.json`, `VPS Production/Server/package.json`, `Restaurant Website/.claude/launch.json`, `Restaurant Website/foodio/.claude/launch.json`, `README.md`, `ARCHITECTURE.md`, `.gitignore`, `VPS Production/.gitignore`, `Restaurant Website/.gitignore`.
