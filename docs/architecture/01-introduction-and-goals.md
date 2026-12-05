# 1. Introduction and goals

## Purpose

The repository is a learning collection for a "100 Days of Web Development" plan. It holds three small projects, each with its own dependencies (`README.md`). It is not a product. Its purpose is to show practice work in HTML and CSS, Express, Next.js and deployment.

## Projects and key features

| Project | Folder | Key features (as built) |
|---------|--------|-------------------------|
| LogIn Page | `LogIn Page` | Static login form (`LogIn Page/index.html`, `LogIn Page/style.css`). Express server on port 3001 with a root route (`LogIn Page/backend/server.js`). The form does not send anything yet. |
| Foodio | `Restaurant Website/foodio` | Home page with hero and categories, food menu with category filter and name search, cart with quantities, order history with a status stepper, sign-in and register forms (UI only), admin pages for menu items, categories and orders (in-memory). |
| VPS Production Server | `VPS Production/Server` | Express server with a root route and a `/login` placeholder route (`VPS Production/Server/index.js`). Port comes from the `PORT` environment variable. |

## Quality goals

| Priority | Goal | Evidence in the repository |
|----------|------|----------------------------|
| 1 | Each project runs on its own with a few commands | `README.md` "How to Use" section; one `package.json` per project |
| 2 | Typed, consistent Foodio code | `Restaurant Website/foodio/tsconfig.json` sets `strict` and the `@/*` path alias |
| 3 | Usable on phones and desktops | Tailwind breakpoints (`md:`, `lg:`) in `Restaurant Website/foodio/components/Navbar.tsx` and `Restaurant Website/foodio/components/FoodMenuSection.tsx` |
| 4 | Clear learning path | Phase table and folder descriptions in `README.md` |

Goal 1 and goal 4 are the stated aims of the repository (`README.md`). Goal 2 and goal 3 are inferred from the configuration and styling code.

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner (learner) | Builds, runs and extends the projects |
| Reviewers and readers of the repository | Understand what each project does and how to run it |
| Visitors of the Foodio pages (in a browser) | Browse the menu and cart. No real visitors are known (inferred). |
