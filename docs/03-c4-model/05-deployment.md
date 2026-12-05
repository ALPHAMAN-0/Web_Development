# C4 Deployment: where the projects run

The repository has no deployment target. It has no Dockerfile, no CI workflow and no hosting file such as `vercel.json`. The diagram shows how each project runs today. Production hosting is unknown: the VPS project is meant for a VPS host, but the repository does not describe that host.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: local Node.js and npm]"]
        loginI["<b>LogIn Server</b><br/>[Container: Express 5]<br/>node backend/server.js, port 3001"]
        foodioI["<b>Foodio Web App</b><br/>[Container: Next.js 16]<br/>npm run dev (port 3000), or npm run build then npm start"]
        vpsI["<b>VPS Production Server</b><br/>[Container: Express 5]<br/>npm start (node index.js), port from PORT"]
    end
    vps2["VPS host [Deployment node: not described in repository]"]
    npmreg["<b>npm Registry</b><br/>[External System]"]

    npmreg -->|"Supplies packages to<br/>[npm install]"| dev
    vpsI -. "Intended to run on a VPS, not configured here" .-> vps2

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class loginI,foodioI,vpsI c4container
    class npmreg c4external
    style dev fill:none,stroke:#444444
    style vps2 fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Node.js (version not pinned in the repository) and npm | Runs each project from its own folder |
| LogIn Server | Container instance | `node backend/server.js` from `LogIn Page/` | Port 3001, fixed in code. No build step |
| Foodio Web App | Container instance | `npm run dev` (port 3000), or `npm run build` then `npm start` from `Restaurant Website/foodio/` | Build output is written by `next build` and not tracked |
| VPS Production Server | Container instance | `npm start` (`node index.js`) from `VPS Production/Server/` | Port from the `PORT` environment variable. No default is set |
| VPS host | Deployment node | Not described in the repository | Unknown. The repository does not name a host |
| npm Registry | External System | npm | Supplies dependencies |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| npm Registry | Developer machine | Supplies packages for `npm install` | HTTPS |
| VPS Production Server | VPS host | Intended to run there (dotted line, not configured) | Not configured |

## Environment variables

| Name | Used by | Notes |
|------|---------|-------|
| `PORT` | `VPS Production/Server/index.js` | Read with `process.env.PORT`. No default. The root `README.md` and `ARCHITECTURE.md` mention an env file, but no loader is installed. See [arc42 section 7](../02-arc42/07-deployment-view.md) |

**Evidence:** `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`, `Restaurant Website/foodio/package.json` (scripts), `VPS Production/Server/package.json` (scripts), `README.md` ("How to Use"). The `.gitignore` files exclude `.env` in `VPS Production/` and `Restaurant Website/`, not at the root.
