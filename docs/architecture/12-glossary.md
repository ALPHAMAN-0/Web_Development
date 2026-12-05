# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture Decision Record. A short Markdown note on one decision. See [ADR folder](../adr/README.md). |
| App Router | The Next.js routing style where each folder under `app` with a `page.tsx` file is a route. |
| arc42 | A template for architecture documentation with 12 sections. |
| Build output | Files that `next build` writes. They are not tracked and not described here. |
| Client component | A React component that runs in the browser. It starts with the `"use client"` line. |
| Context | React's way to share a value down a component tree without passing props. Used for the cart. |
| CommonJS | The Node.js module style with `require`. Used by `LogIn Page/backend/server.js`. |
| CORS | Cross-Origin Resource Sharing. A browser rule about which web origins may call a server. |
| Cart | The list of menu items and quantities held in `CartContext`. It is not saved. |
| ES module | The module style with `import` and `export`. Used by `VPS Production/Server/index.js`. |
| Express | A Node.js web framework used by the LogIn and VPS servers. |
| Foodio | The name of the restaurant site in `Restaurant Website/foodio`. |
| Health route | A simple `GET /` route that answers that the server runs. |
| Mermaid | A text format for diagrams. GitHub renders it in Markdown. |
| Mini-project | One of the three independent projects in the repository. |
| Order status | One of `pending`, `preparing`, `ready` or `completed`. Defined in `Restaurant Website/foodio/data/orders.ts`. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| Server component | A component that runs on the server. The footer is one. |
| Tailwind CSS | A utility-class CSS framework. Version 4 is used. |
| Framer Motion | A React animation library used for entry and hover effects. |
| Lucide | An icon library used for the icons in the Foodio pages. |
| Path alias | The import prefix for Foodio files, set in `Restaurant Website/foodio/tsconfig.json`. It points to the Foodio project root. |
