# 8. Crosscutting concepts

## Components and state

- Foodio components are function components. Local UI state (open or closed dialogs, active tab, search text) is kept with `useState` in the component that needs it.
- The cart is shared through `CartProvider` and the `useCart` hook in `Restaurant Website/foodio/components/CartContext.tsx`. `useCart` throws an error if it is used outside the provider.
- Admin state (menu items, categories, orders) lives in the state of each admin page. Nothing is shared between pages.

## Routing and layout

- Foodio uses the Next.js App Router. Each route is a `page.tsx` under `Restaurant Website/foodio/app`.
- The root layout `Restaurant Website/foodio/app/layout.tsx` wraps every page in `CartProvider`.
- The admin folder has its own layout, `Restaurant Website/foodio/app/admin/layout.tsx`, which adds the sidebar.
- The admin index page `Restaurant Website/foodio/app/admin/page.tsx` redirects to `/admin/menu`.
- Navigation links are in `Restaurant Website/foodio/components/Navbar.tsx`. The active link is found by comparing `usePathname()` with each link.

## Styling and design tokens

- Tailwind CSS 4 is loaded through PostCSS (`Restaurant Website/foodio/postcss.config.mjs`). Theme colours are declared in `@theme` in `Restaurant Website/foodio/app/globals.css`: primary, cream, accent, text dark and text muted.
- Fonts are set in the root layout with `next/font/google`: Playfair Display (serif) and Inter (sans).
- Layouts use the `md:` and `lg:` breakpoints.

## Validation

- The LogIn form uses HTML `required` on both fields (`LogIn Page/index.html`). The sign-in form uses `type="email"` (`Restaurant Website/foodio/app/sign-in/page.tsx`). No other validation runs in the browser.
- The quantity input in `Restaurant Website/foodio/components/QuantityModal.tsx` keeps values at 1 or more.
- The cart's `updateQuantity` ignores values below 1 (`Restaurant Website/foodio/components/CartContext.tsx`).
- The admin item and category modals have their own form handlers (`Restaurant Website/foodio/components/admin/AddEditItemModal.tsx`, `Restaurant Website/foodio/components/admin/AddEditCategoryModal.tsx`). Their rules were not checked in this pass.
- The Express servers parse JSON bodies with `express.json()`, but no route reads a body (see R6).

## Error handling

- No API exists, so no API error handling exists.
- Foodio has no `error.tsx` or `not-found.tsx` file. Next.js default error pages apply.
- The Express servers have no error middleware. Unknown routes get Express's default 404 response (inferred from Express behaviour).

## Logging

- The LogIn Server and the VPS Production Server log one line when they start (`console.log`). They log nothing else.
- Foodio does not log.

## Authentication and authorisation

- Not implemented. The sign-in and register forms call `preventDefault` and do nothing else (`Restaurant Website/foodio/app/sign-in/page.tsx`).
- Admin pages have no access check. The admin layout and the admin pages render for anyone who knows the URL (see R1).
- The LogIn Page and the VPS `/login` route do not check credentials.
- The Express servers allow every origin through `cors()` with default options (see R4).

## Persistence

- Foodio uses no database and no browser storage. Menu data and sample orders come from TypeScript modules in `Restaurant Website/foodio/data`.
- Cart contents and admin edits are kept in React state. They are lost on page reload.
- Not applicable for the LogIn Server and the VPS Production Server: they store no data.

## Images

- Foodio uses `next/image` for its food, logo and hero images (eight files import it).
- Local images are under `Restaurant Website/foodio/public/images`. Remote images are allowed only from `images.unsplash.com` (`Restaurant Website/foodio/next.config.ts`). No remote image URL is used in the data files.

## Internationalisation

- Foodio is in English only. The HTML language is set to `en` in the root layout. Prices are written as `$` text in the data and are parsed by removing the `$` sign.

## Configuration

- Foodio has no configuration beyond `next.config.ts` and `tsconfig.json`.
- The VPS Production Server reads `PORT`. The LogIn Server uses a fixed port.

**Evidence:** `Restaurant Website/foodio/app/layout.tsx`, `Restaurant Website/foodio/components/CartContext.tsx`, `Restaurant Website/foodio/app/admin/layout.tsx`, `Restaurant Website/foodio/app/sign-in/page.tsx`, `Restaurant Website/foodio/next.config.ts`, `Restaurant Website/foodio/postcss.config.mjs`, `LogIn Page/index.html`, `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`.
