# C4 Level 2: Container, the four projects

This diagram zooms into the collection. Each project is a container: something that runs on its own. The projects do not call each other. They share no database, no queue and no API. The VPS Production Server is a starting point for hosting exercises and has no client in this repository.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    admin(["<b>Admin</b><br/>[Person]"])
    subgraph boundary ["Web Development Collection [Software System]"]
        login["<b>LogIn Page</b><br/>[Container: HTML and CSS]<br/>Static login form (index.html, style.css). Sends nothing yet"]
        loginsrv["<b>LogIn Server</b><br/>[Container: Express 5 on Node.js, CommonJS]<br/>Answers GET / on fixed port 3001"]
        foodio["<b>Foodio Web App</b><br/>[Container: Next.js 16, React 19, TypeScript]<br/>Renders the menu, cart, orders, sign-in and admin pages"]
        vps["<b>VPS Production Server</b><br/>[Container: Express 5 on Node.js, ES module]<br/>Answers GET / and GET /login on the port in PORT"]
    end

    visitor -->|"Opens index.html in the browser using<br/>[file, no server]"| login
    login -. "No request is sent yet" .-> loginsrv
    visitor -->|"Browses pages using<br/>[HTTP, port 3000]"| foodio
    admin -->|"Opens admin pages using<br/>[HTTP, port 3000]"| foodio
    visitor -->|"Requests the root and login routes using<br/>[HTTP, port from PORT]"| vps

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class visitor,admin c4person
    class login,loginsrv,foodio,vps c4container
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| LogIn Page | Container | HTML and CSS (`LogIn Page/index.html`, `LogIn Page/style.css`) | Shows a username and password form. The form has `required` fields, no method, no action and no script |
| LogIn Server | Container | Express 5 on Node.js, CommonJS (`LogIn Page/backend/server.js`) | Listens on port 3001 (fixed in code). Answers `GET /` with a plain-text message. Uses `cors()` and `express.json()` |
| Foodio Web App | Container | Next.js 16 App Router, React 19, TypeScript 5.9 strict, Tailwind CSS 4 (`Restaurant Website/foodio`) | The restaurant site: home, food menu, my orders, sign-in, admin. Its data is static |
| VPS Production Server | Container | Express 5 on Node.js, ES module (`VPS Production/Server/index.js`) | Answers `GET /` and `GET /login` with plain text. Listens on the port in the `PORT` environment variable |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | LogIn Page | Opens the form in the browser | File from disk (the README says to open `index.html` directly) |
| LogIn Page | LogIn Server | Would send the credentials. No request is sent today | Not implemented (dotted line) |
| Visitor | Foodio Web App | Browses pages, builds the cart | HTTP on port 3000 (`npm run dev`, `npm start`) |
| Admin | Foodio Web App | Edits sample data in the admin pages | HTTP on port 3000 |
| Visitor | VPS Production Server | Requests `/` and `/login` | HTTP on the port from `PORT` |

The LogIn Server and the VPS Production Server are separate processes. The LogIn Page does not use either server yet. The LogIn Server is not drawn as a user of the LogIn Page, so the dotted line marks the missing link.

**Evidence:** `LogIn Page/index.html`, `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`, `Restaurant Website/foodio/package.json`, `Restaurant Website/foodio/tsconfig.json`, `Restaurant Website/foodio/next.config.ts`, `README.md` ("How to Use").
