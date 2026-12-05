# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short Markdown note on one decision. See the [ADR folder](../04-adr/README.md) |
| Admin | A role (a person using the Foodio admin pages). Admin pages have no sign-in yet |
| App Router | The Next.js routing style where each folder under `app` with a `page.tsx` file is a route |
| arc42 | A template for architecture documentation with 12 sections |
| Build output | Files that `next build` writes. They are not tracked and not described here |
| Cart | The list of menu items and quantities held in `CartContext`. It is not saved |
| C4 model | A way to draw architecture as four zoom levels (system, container, component, code), plus deployment. See the [C4 model](../03-c4-model/README.md) |
| Client component | A React component that runs in the browser. It starts with the `"use client"` line |
| Container (C4) | A separately running part of the system, such as a web app or a server. Not the same as a Docker container |
| Context | React's way to share a value down a component tree without passing props. Used for the cart |
| CommonJS | The Node.js module style with `require`. Used by `LogIn Page/backend/server.js` |
| CORS | Cross-Origin Resource Sharing. A browser rule about which web origins may call a server |
| ES module | The module style with `import` and `export`. Used by `VPS Production/Server/index.js` |
| Express | A Node.js web framework used by the LogIn Server and the VPS Production Server |
| Foodio | The name of the restaurant site in `Restaurant Website/foodio` |
| Framer Motion | A React animation library used for entry and hover effects |
| Lucide | An icon library used for the icons in the Foodio pages |
| MADR | Markdown Architectural Decision Records, the ADR format used here. See https://adr.github.io/madr/ |
| Mermaid | A text format for diagrams. GitHub renders it in Markdown |
| Mini-project | One of the independent projects in the repository |
| Order status | One of `pending`, `preparing`, `ready` or `completed`. Defined in `Restaurant Website/foodio/data/orders.ts` |
| Path alias | The import prefix `@/` for Foodio files, set in `Restaurant Website/foodio/tsconfig.json` |
| RTM | Requirements traceability matrix. See the [matrix](../05-rtm/README.md) |
| Server component | A component that runs on the server. The footer is one |
| Tailwind CSS | A utility-class CSS framework. Version 4 is used |
| Visitor | A role (a person browsing the sites in a browser) |
