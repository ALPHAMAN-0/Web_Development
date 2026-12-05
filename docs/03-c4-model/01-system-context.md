# C4 Level 1: System Context, Web Development Collection

This diagram shows the repository as one system, its users and the external systems it touches. It is for everyone. The repository holds four runnable projects, described on [Level 2](02-container.md).

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Browses the Foodio menu, cart and orders, and opens the login page"])
    admin(["<b>Admin</b><br/>[Person]<br/>Edits sample menu items, categories and order statuses in Foodio"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Installs, runs and changes the projects"])
    system["<b>Web Development Collection</b><br/>[Software System]<br/>Four small web projects for learning HTML, Express, Next.js and VPS hosting"]
    npm["<b>npm Registry</b><br/>[External System]<br/>Hosts the packages listed in each package-lock.json"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Supplies the Playfair Display and Inter fonts at build time"]

    visitor -->|"Browses pages and adds to cart using<br/>[HTTP]"| system
    admin -->|"Opens admin pages using<br/>[HTTP]"| system
    maintainer -->|"Runs npm install with<br/>[HTTPS]"| npm
    system -->|"Downloads font files during the Foodio build using<br/>[HTTPS, next/font/google]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,admin,maintainer c4person
    class system c4system
    class npm,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Web browser | Browses the Foodio menu, cart and orders, and opens the LogIn Page |
| Admin | Person | Web browser | Edits sample menu items, categories and order statuses. Changes stay in memory |
| Maintainer | Person | Local shell | Installs packages, starts each project and edits the code |
| Web Development Collection | Software System | Four projects in one repository | The learning collection described on Level 2 |
| npm Registry | External System | npm | Supplies the packages in each project's `package.json` and lock file |
| Google Fonts | External System | `next/font/google` | Supplies the two Foodio fonts when the Foodio app is built (inferred from how `next/font` works) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Web Development Collection | Browses pages, adds items to the cart | HTTP (port 3000 for Foodio, port 3001 for the LogIn Server) |
| Admin | Web Development Collection | Opens the admin pages | HTTP (port 3000) |
| Maintainer | npm Registry | Installs dependencies with `npm install` | HTTPS |
| Web Development Collection | Google Fonts | Fetches fonts during the Foodio build | HTTPS via `next/font/google` |

The Admin pages have no access check, so the Admin arrow reaches them without signing in. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R1.

**Evidence:** `Restaurant Website/foodio/app/layout.tsx` (fonts), `Restaurant Website/foodio/app/admin/layout.tsx`, `LogIn Page/backend/server.js` (port 3001), `README.md` ("How to Use"), `LogIn Page/package-lock.json`, `Restaurant Website/foodio/package-lock.json`, `VPS Production/Server/package-lock.json`.
