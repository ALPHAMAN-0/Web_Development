# 3. Context and scope

The repository is a learning portfolio. It has no paying users and no business process. The Foodio site imitates a restaurant ordering flow with sample data, and the LogIn Page imitates a login screen. The VPS server is a starting point for hosting exercises.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Visitor (browser) | Page requests for Foodio, cart actions, and requests to the LogIn Page and the VPS server | Foodio pages, the cart, sample orders, and plain-text responses from the servers |
| Admin (browser) | Edits to sample menu items, categories and order statuses in the Foodio admin pages | The edited sample data, for the current page session only |
| Maintainer (local machine) | Edits to the code, `npm install` and start commands | The running projects on local ports |

Scope is inside the repository. Nothing outside it is run or tracked, except the npm packages and Google Fonts that the builds download.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Foodio pages | HTTP, port 3000 (`npm run dev` and `npm start`) | Browser to Next.js |
| LogIn Page | A file opened from disk (the README says to open `index.html` in the browser) | Browser, no server |
| LogIn Server | HTTP, port 3001. Only `GET /` exists | Browser to Express (not called by the page) |
| VPS Production Server | HTTP on the port in `PORT`. `GET /` and `GET /login` exist | Browser to Express |
| Google Fonts | HTTPS, through `next/font/google` | Build time, Next.js to Google |
| npm registry | HTTPS, through `npm install` | Maintainer to npm |

The allowed image host `images.unsplash.com` is configured in `Restaurant Website/foodio/next.config.ts`, but no data file uses it. It is not an interface yet.

## Diagram

The context diagram is on [C4 Level 1: System Context](../03-c4-model/01-system-context.md). The LogIn Page does not send requests to the LogIn Server, and this is drawn as a dotted line on [C4 Level 2](../03-c4-model/02-container.md).

## Scope

- **Inside:** the four projects in the repository, their source files, their run commands, and the docs.
- **Outside:** a real restaurant, payments, email, a user database, a production host for the VPS project, and any CI or hosting service. None of these exist in the repository.

**Evidence:** `README.md`, `LogIn Page/index.html`, `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`, `Restaurant Website/foodio/app/layout.tsx`, `Restaurant Website/foodio/next.config.ts`.
