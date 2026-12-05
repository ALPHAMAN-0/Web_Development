# Requirements traceability matrix

**Date of this review**: 2026-12-05

## 1. Where the requirements come from

- `README.md` (root): the project purposes, the Foodio feature list and the LogIn "user authentication flow".
- `Restaurant Website/CLAUDE.md`: notes on what Foodio does and what is not built yet.
- Sign-in page text (`Restaurant Website/foodio/app/sign-in/page.tsx`): the admin hint.
- Inferred from code: where a feature is visible in the code but no document names it. These rows say "Inferred from code".

Status legend:

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. Checked by reading the code. |
| Partial | Some of it is in the code. Some behaviour is missing, or it is only held in memory. |
| Not implemented | Described in a document or in the UI, but missing in the code. |
| Unverified | Cannot be decided from reading the code alone (for example, how a layout looks on a real phone). |

Requirements with "automated tests" count only test files that run automatically. The repository has none, so every row says `None (no automated test)`.

## 2. Main table

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The home page shows a hero section and a category browser with food cards | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Restaurant Website/foodio/app/page.tsx`, `Restaurant Website/foodio/components/CategoriesSection.tsx`, `Restaurant Website/foodio/components/HeroSection.tsx` | None (no automated test) | Implemented |
| FR-02 | A visitor can browse the food menu by category and search items by name | `README.md` (food menu), inferred search | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` | None (no automated test) | Implemented |
| FR-03 | A visitor can sort the menu | `Restaurant Website/CLAUDE.md` (sort is listed as not functional) | [§11](../architecture/11-risks-and-technical-debt.md) (R11) | `Restaurant Website/foodio/components/FoodMenuSection.tsx` (button has no handler) | None (no automated test) | Not implemented |
| FR-04 | A visitor can add a menu item to the cart with a chosen quantity | Inferred from code | [§6](../architecture/06-runtime-view.md) (scenario 1), [ADR-0004](../adr/0004-cart-state-in-react-context.md) | `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx`, `Restaurant Website/foodio/components/CartContext.tsx` | None (no automated test) | Implemented |
| FR-05 | A visitor can change quantities, remove items and see the total in the cart | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-cart-state-in-react-context.md) | `Restaurant Website/foodio/components/CartModal.tsx`, `Restaurant Website/foodio/components/CartContext.tsx` | None (no automated test) | Implemented |
| FR-06 | A visitor can confirm an order from the cart and have it placed | `Restaurant Website/CLAUDE.md` (order placement not implemented) | [§6](../architecture/06-runtime-view.md) (scenario 2), [§11](../architecture/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/components/CartModal.tsx` (clears the cart only; nothing is stored or sent) | None (no automated test) | Partial |
| FR-07 | A visitor can view their order history with the status of each order | `README.md` (my orders page) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-static-data-in-typescript-modules.md) | `Restaurant Website/foodio/app/my-orders/page.tsx`, `Restaurant Website/foodio/components/MyOrdersSection.tsx`, `Restaurant Website/foodio/components/OrderCard.tsx`, `Restaurant Website/foodio/data/orders.ts` | None (no automated test) | Implemented |
| FR-08 | An admin can add, edit and delete menu items | `README.md` (admin panel); operations inferred from code | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) (R1, R7) | `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/components/admin/AddEditItemModal.tsx`, `Restaurant Website/foodio/components/admin/MenuItemsTable.tsx` | None (no automated test) | Partial |
| FR-09 | An admin can add, rename and delete menu categories | `README.md` (admin panel); operations inferred from code | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/components/admin/AddEditCategoryModal.tsx`, `Restaurant Website/foodio/components/admin/CategoriesTable.tsx` | None (no automated test) | Partial |
| FR-10 | An admin can change the status of an order (pending, preparing, ready, completed) | `README.md` (admin panel); statuses from `Restaurant Website/CLAUDE.md` | [§6](../architecture/06-runtime-view.md) (scenario 3), [§11](../architecture/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/app/admin/orders/page.tsx`, `Restaurant Website/foodio/components/admin/StatusDropdown.tsx`, `Restaurant Website/foodio/components/admin/OrdersTable.tsx` | None (no automated test) | Partial |
| FR-11 | A visitor can sign in or register on the Foodio sign-in page | `README.md` (sign-in page), `Restaurant Website/CLAUDE.md` (UI only) | [§8](../architecture/08-crosscutting-concepts.md) (authentication), [§11](../architecture/11-risks-and-technical-debt.md) (R3) | `Restaurant Website/foodio/app/sign-in/page.tsx` (form UI only; submit is blocked) | None (no automated test) | Partial |
| FR-12 | Admin pages are reached with the keyboard shortcut "A" from the sign-in page | Sign-in page text (`Restaurant Website/foodio/app/sign-in/page.tsx`) | [§11](../architecture/11-risks-and-technical-debt.md) (R12) | None found. No key handler exists in the repository. | None (no automated test) | Not implemented |
| FR-13 | A user can log in to the LogIn Page with a username and password | `README.md` ("User authentication flow") | [§6](../architecture/06-runtime-view.md) (scenario 4), [§11](../architecture/11-risks-and-technical-debt.md) (R2) | `LogIn Page/index.html` (form only), `LogIn Page/backend/server.js` (no login route) | None (no automated test) | Not implemented |
| FR-14 | The LogIn and VPS Express servers answer a root request with a plain-text health response | Inferred from code | [§5](../architecture/05-building-block-view.md), [§7](../architecture/07-deployment-view.md) | `LogIn Page/backend/server.js`, `VPS Production/Server/index.js` | None (no automated test) | Implemented |
| NFR-01 | The Foodio layout works on phones and desktops | `README.md` (responsive design) | [§10](../architecture/10-quality-requirements.md) (Q-01) | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` | Manual check only; None (no automated test) | Unverified |
| NFR-02 | Foodio code is typed with TypeScript in strict mode | `README.md` (TypeScript for type safety) | [§4](../architecture/04-solution-strategy.md), [ADR-0002](../adr/0002-nextjs-app-router-for-foodio.md) | `Restaurant Website/foodio/tsconfig.json` | None (no automated test) | Implemented |
| NFR-03 | The VPS server reads its port from an environment variable | Inferred from code; the root notes mention env files | [§7](../architecture/07-deployment-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R5) | `VPS Production/Server/index.js` (reads `PORT`; no env file loader) | None (no automated test) | Partial |
| NFR-04 | Remote images are allowed only from one host | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) (images) | `Restaurant Website/foodio/next.config.ts` | None (no automated test) | Implemented |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 14 |
| Non-functional requirements (NFR) | 4 |
| Total requirements | 18 |
| With automated tests | 0 |
| Implemented | 8 |
| Partial | 6 |
| Not implemented | 3 |
| Unverified | 1 |
| Partial or not implemented | 9 |

## 4. Gaps

### Requirements without automated tests

All 18 requirements have no automated test. The repository has no test files. The `test` scripts in `LogIn Page/package.json` and the Foodio project only print an error or are not defined.

### Documented or visible features missing from the code

- FR-03: menu sort does nothing (`Restaurant Website/foodio/components/FoodMenuSection.tsx`).
- FR-06: confirming an order does not place it (`Restaurant Website/foodio/components/CartModal.tsx`).
- FR-11: sign-in and register do not authenticate (`Restaurant Website/foodio/app/sign-in/page.tsx`).
- FR-12: the "A" shortcut is described on the sign-in page but not implemented.
- FR-13: the LogIn Page has no login route and its form sends nothing.
- Admin sign-out button has no handler (`Restaurant Website/foodio/components/admin/AdminSidebar.tsx`).
- `Restaurant Website/CLAUDE.md` names `components/AuthModal.tsx`, which is not in the repository.
- The LogIn sign-up link is `href="#"` (`LogIn Page/index.html`).
