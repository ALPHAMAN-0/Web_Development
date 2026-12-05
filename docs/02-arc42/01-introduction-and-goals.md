# 1. Introduction and goals

The repository is a learning collection for a "100 Days of Web Development" plan. It holds four runnable projects and is not a product. It shows practice work in HTML and CSS, Express, Next.js and deployment.

## Requirements overview

The full list is in the [requirements traceability matrix](../05-rtm/README.md). The main features, as built:

| Project | Key features (as built) |
|---------|-------------------------|
| LogIn Page | A static login form (`LogIn Page/index.html`, `LogIn Page/style.css`). The form has no submit handler. |
| LogIn Server | An Express server on port 3001 with one root route (`LogIn Page/backend/server.js`). |
| Foodio Web App | Home page with hero and categories, food menu with category filter and name search, cart with quantities, order history with a status stepper, sign-in and register forms (UI only), and admin pages for menu items, categories and orders (in memory). |
| VPS Production Server | An Express server with a root route and a `/login` placeholder route (`VPS Production/Server/index.js`). The port comes from the `PORT` environment variable. |

Requirements that matter most: NFR-02 (typed Foodio code, [RTM](../05-rtm/README.md#non-functional-requirements)), NFR-01 (responsive layout), FR-02 (menu browse and search), FR-04 and FR-05 (cart), FR-10 (order status changes). Most requirements are `Partial` or `Not implemented`. See the status summary in the RTM.

## Quality goals

| Priority | Quality goal | Motivation and evidence |
|----------|--------------|-------------------------|
| 1 | Runnability (usability of the repository): each project runs with a few commands | The stated aim of the repository. `README.md` "How to Use"; one `package.json` per project. NFR-03 covers the port setting. |
| 2 | Maintainability: typed, consistent Foodio code | `Restaurant Website/foodio/tsconfig.json` sets `strict` and the `@/*` alias. NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)). (inferred from configuration) |
| 3 | Usability: works on phones and desktops | Tailwind breakpoints (`md:`, `lg:`) in `Restaurant Website/foodio/components/Navbar.tsx` and `Restaurant Website/foodio/components/FoodMenuSection.tsx`. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)). (inferred from styling code) |
| 4 | Clear learning path | The phase table and folder descriptions in `README.md`. |

Goal 1 and goal 4 are stated in `README.md`. Goals 2 and 3 are inferred from the configuration and styling code. The security target (admin pages need a signed-in admin, NFR-05) is not a goal in the README, so it is not in this list. See [section 10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer (the repository owner, a learner) | Builds, runs and extends the projects |
| Reader of the repository (reviewer, classmate or visitor to the repo) | Understands what each project does and how to run it |
| Visitor (browser user of Foodio or the LogIn Page) | Browses the menu and cart. No real visitors are known (inferred) |
| Admin (browser user of the Foodio admin pages) | Edits sample menu items, categories and order statuses. Changes stay in memory |

**Evidence:** `README.md`, `Restaurant Website/foodio/tsconfig.json`, `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx`, `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`.
