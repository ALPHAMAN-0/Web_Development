# 7. Deployment view

Nothing in the repository deploys itself. Each project runs on the developer's machine with Node.js and npm. The VPS project is meant for a VPS host, but the repository does not describe that host.

## Run commands

| Project | Folder to run from | Build | Run (development) | Run (production) | Port |
|---------|--------------------|-------|-------------------|------------------|------|
| LogIn Page | `LogIn Page` | Not applicable: no build step | `node backend/server.js` | Same command | 3001, fixed in code |
| Foodio | `Restaurant Website/foodio` | `npm run build` (runs `next build`) | `npm run dev` (runs `next dev`) | `npm start` (runs `next start`) | 3000 by default (`Restaurant Website/foodio/.claude/launch.json` also uses 3000) |
| VPS Production Server | `VPS Production/Server` | Not applicable: no build step | `npm start` (runs `node index.js`) | `npm start` | Value of the `PORT` variable |

Install dependencies first with `npm install` in each project folder. The lock files are `LogIn Page/package-lock.json`, `Restaurant Website/foodio/package-lock.json` and `VPS Production/Server/package-lock.json`.

## Environment variables

| Name | Used by | Notes |
|------|---------|-------|
| `PORT` | `VPS Production/Server/index.js` | Read with `process.env.PORT`. The code does not set a default. |

No other environment variable is read in the code. The root `README.md` and `ARCHITECTURE.md` mention a dotenv-style file for the VPS server, but no loader is installed (see R5 in [section 11](11-risks-and-technical-debt.md)). The root `.gitignore` and `VPS Production/.gitignore` both exclude env files.

## Deployment diagram

```mermaid
flowchart TD
  Dev["Developer machine"]
  Install["npm install in project folder"]
  Foodio["Foodio build and start"]
  Login["LogIn server node backend/server.js"]
  Vps["VPS server node index.js with PORT set"]

  Dev --> Install
  Install --> Foodio
  Install --> Login
  Install --> Vps
```

## Not applicable items

- Container image: Not applicable: no `Dockerfile` in the repository.
- CI pipeline: Not applicable: no CI workflow folder in the repository.
- Hosting configuration: Not applicable: no `vercel.json` or other hosting file exists. The Foodio app is not published from this repository.
- Database migrations: Not applicable: no database is used.
