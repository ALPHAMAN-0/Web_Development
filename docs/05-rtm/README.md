# Requirements Traceability Matrix

The requirements come from `README.md` (project purposes, the Foodio feature list, the sign-in page and the LogIn "user authentication flow"), from the notes in `Restaurant Website/CLAUDE.md`, from the admin hint on the sign-in page, and from behaviour the code clearly implements (marked `Inferred from code`). They were traced against the code at commit `df7f473` on 2026-12-06. Each row was checked by reading the files it names. No test was run.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The home page shows a hero section and a category browser with food cards | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `Restaurant Website/foodio/app/page.tsx`, `Restaurant Website/foodio/components/CategoriesSection.tsx`, `Restaurant Website/foodio/components/HeroSection.tsx` | None (no automated test) | Implemented |
| FR-02 | A visitor can browse the food menu by category and search items by name | `README.md` (food menu); search inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` | None (no automated test) | Implemented |
| FR-03 | A visitor can sort the menu | `Restaurant Website/CLAUDE.md` (sort is listed as not functional) | [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R11) | `Restaurant Website/foodio/components/FoodMenuSection.tsx` (the Sort button has no handler) | None (no automated test) | Not implemented |
| FR-04 | A visitor can add a menu item to the cart with a chosen quantity | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md) (scenario 1), [ADR-0004](../04-adr/0004-cart-state-in-react-context.md) | `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx`, `Restaurant Website/foodio/components/CartContext.tsx` | None (no automated test) | Implemented |
| FR-05 | A visitor can change quantities, remove items and see the total in the cart | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-cart-state-in-react-context.md) | `Restaurant Website/foodio/components/CartModal.tsx`, `Restaurant Website/foodio/components/CartContext.tsx` | None (no automated test) | Implemented |
| FR-06 | A visitor can confirm an order from the cart and have it placed | `Restaurant Website/CLAUDE.md` (order placement not implemented) | [arc42 §6](../02-arc42/06-runtime-view.md) (scenario 2), [§11](../02-arc42/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/components/CartModal.tsx` (clears the cart only; nothing is stored or sent) | None (no automated test) | Partial |
| FR-07 | A visitor can view their order history with the status of each order | `README.md` (my orders page) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-static-data-in-typescript-modules.md) | `Restaurant Website/foodio/app/my-orders/page.tsx`, `Restaurant Website/foodio/components/MyOrdersSection.tsx`, `Restaurant Website/foodio/components/OrderCard.tsx`, `Restaurant Website/foodio/data/orders.ts` | None (no automated test) | Implemented |
| FR-08 | An admin can add, edit and delete menu items | `README.md` (admin panel); operations inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R1, R7) | `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/components/admin/AddEditItemModal.tsx`, `Restaurant Website/foodio/components/admin/MenuItemsTable.tsx` | None (no automated test) | Partial |
| FR-09 | An admin can add, rename and delete menu categories | `README.md` (admin panel); operations inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/components/admin/AddEditCategoryModal.tsx`, `Restaurant Website/foodio/components/admin/CategoriesTable.tsx` | None (no automated test) | Partial |
| FR-10 | An admin can change the status of an order (pending, preparing, ready, completed) | `README.md` (admin panel); statuses from `Restaurant Website/foodio/data/orders.ts` | [arc42 §6](../02-arc42/06-runtime-view.md) (scenario 3), [§11](../02-arc42/11-risks-and-technical-debt.md) (R7) | `Restaurant Website/foodio/app/admin/orders/page.tsx`, `Restaurant Website/foodio/components/admin/StatusDropdown.tsx`, `Restaurant Website/foodio/components/admin/OrdersTable.tsx` | None (no automated test) | Partial |
| FR-11 | A visitor can sign in or register on the Foodio sign-in page | `README.md` (sign-in page), `Restaurant Website/CLAUDE.md` (UI only) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) (authentication), [§11](../02-arc42/11-risks-and-technical-debt.md) (R3) | `Restaurant Website/foodio/app/sign-in/page.tsx` (form UI only; submit is blocked) | None (no automated test) | Partial |
| FR-12 | Admin pages are reached with the keyboard shortcut "A" from the sign-in page | Sign-in page text (`Restaurant Website/foodio/app/sign-in/page.tsx`) | [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R12) | None found. No key handler exists in the repository | None (no automated test) | Not implemented |
| FR-13 | A user can log in to the LogIn Page with a username and password | `README.md` ("User authentication flow") | [arc42 §6](../02-arc42/06-runtime-view.md) (scenario 4), [§11](../02-arc42/11-risks-and-technical-debt.md) (R2) | `LogIn Page/index.html` (form only), `LogIn Page/backend/server.js` (no login route) | None (no automated test) | Not implemented |
| FR-14 | The LogIn and VPS Express servers answer a root request with a plain-text response | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§7](../02-arc42/07-deployment-view.md) | `LogIn Page/backend/server.js`, `VPS Production/Server/index.js` | None (no automated test) | Implemented |
| FR-15 | An admin can sign out from the admin sidebar | Button text in `Restaurant Website/foodio/components/admin/AdminSidebar.tsx` | [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R11) | `Restaurant Website/foodio/components/admin/AdminSidebar.tsx` (the Sign Out button has no handler) | None (no automated test) | Not implemented |
| FR-16 | The VPS server answers `GET /login` with a placeholder response | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§3](../02-arc42/03-context-and-scope.md) | `VPS Production/Server/index.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The Foodio layout works on phones and desktops | `README.md` (responsive design) | [arc42 §10](../02-arc42/10-quality-requirements.md) (Q-01) | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` | Manual check only (no automated test) | Unverified |
| NFR-02 | Foodio code is typed with TypeScript in strict mode | `README.md` (TypeScript for type safety) | [arc42 §4](../02-arc42/04-solution-strategy.md), [ADR-0002](../04-adr/0002-nextjs-app-router-for-foodio.md) | `Restaurant Website/foodio/tsconfig.json` | None (no automated test) | Implemented |
| NFR-03 | The VPS server reads its port from an environment variable | Inferred from code; the root notes mention env files | [arc42 §7](../02-arc42/07-deployment-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R5) | `VPS Production/Server/index.js` (reads `PORT`; no env file loader) | None (no automated test) | Partial |
| NFR-04 | Remote images are allowed only from one host | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) (images) | `Restaurant Website/foodio/next.config.ts` | None (no automated test) | Implemented |
| NFR-05 | Admin pages require a signed-in admin (target) | Sign-in page admin hint (`Restaurant Website/foodio/app/sign-in/page.tsx`); security target in arc42 §10 | [arc42 §10](../02-arc42/10-quality-requirements.md) (Q-04), [§11](../02-arc42/11-risks-and-technical-debt.md) (R1) | None found. `Restaurant Website/foodio/app/admin/layout.tsx` has no access check | None (no automated test) | Not implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 16 |
| Non-functional requirements (NFR) | 5 |
| Total requirements | 21 |
| With automated tests | 0 |
| Implemented | 9 |
| Partial | 6 |
| Not implemented | 5 |
| Unverified | 1 |
| Removed | 0 |

## Gaps

### Requirements without automated tests

All 21 requirements have no automated test. The repository has no test files. The `test` script in `LogIn Page/package.json` is a placeholder that exits with an error, and the Foodio project defines no `test` script.

### Documented or visible features missing from the code

- FR-03: menu sort does nothing (`Restaurant Website/foodio/components/FoodMenuSection.tsx`).
- FR-06: confirming an order does not place it (`Restaurant Website/foodio/components/CartModal.tsx`).
- FR-11: sign-in and register do not authenticate (`Restaurant Website/foodio/app/sign-in/page.tsx`).
- FR-12: the "A" shortcut is described on the sign-in page but not implemented.
- FR-13: the LogIn Page has no login route and its form sends nothing.
- FR-15: the admin Sign Out button has no handler (`Restaurant Website/foodio/components/admin/AdminSidebar.tsx`).
- NFR-05: admin pages are open to anyone with the URL (`Restaurant Website/foodio/app/admin/layout.tsx`).
- `Restaurant Website/CLAUDE.md` names `components/AuthModal.tsx`, which is not in the repository.
- The LogIn sign-up link is `href="#"` (`LogIn Page/index.html`).

### Partial and unverified

- NFR-01 cannot be decided from reading the code alone (how the layout looks on a real phone).
- FR-06 and FR-08 to FR-10 are `Partial` because all edits and orders live in memory only (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R7).
