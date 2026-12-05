# 3. Context and scope

## Business context

The repository is a learning portfolio. It has no paying users and no business process. The Foodio site imitates a restaurant ordering flow with sample data. The LogIn Page imitates a login screen. The VPS server is a starting point for hosting exercises.

| Partner | What is exchanged |
|---------|-------------------|
| Visitor (browser) | Opens Foodio pages and the LogIn page. Adds items to a cart, views sample orders. |
| Admin (browser) | Uses the Foodio admin pages to edit sample menu items, categories and order statuses. Changes stay in memory. |
| Developer (local machine) | Installs packages, runs the projects, edits files. |

## Technical context

| Interface | Direction | Technology | Notes |
|-----------|-----------|------------|-------|
| Foodio pages | Browser to Next.js dev or production server | HTTP on port 3000 (default for `npm run dev` and `npm start`) | All data comes from files in the repo |
| LogIn server | Browser to Express | HTTP on port 3001 | Only `GET /` exists |
| VPS server | Browser to Express | HTTP on the port in `PORT` | `GET /` and `GET /login` exist |
| Google Fonts | Build time, Next.js to Google | `next/font/google` | Fonts are fetched when the Foodio app is built (inferred from how `next/font` works) |
| npm registry | Developer to npm | `npm install` | Installs the dependencies listed in each `package.json` |

## Context diagram

```mermaid
flowchart LR
  Visitor["Visitor in browser"]
  Admin["Admin in browser"]
  Developer["Developer on local machine"]
  Foodio["Foodio site Next.js"]
  LoginUI["LogIn Page static form"]
  LoginAPI["LogIn server Express port 3001"]
  VPSAPI["VPS Production Server Express"]
  Npm["npm registry"]
  Fonts["Google Fonts"]

  Visitor --> Foodio
  Admin --> Foodio
  Visitor --> LoginUI
  LoginUI -. "no request is sent yet" .-> LoginAPI
  Visitor --> VPSAPI
  Developer --> Npm
  Foodio -. "build time" .-> Fonts
```

The dotted line from the login form to the login server shows a missing link. The form does not call the server.
