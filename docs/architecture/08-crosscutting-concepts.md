# 8. Crosscutting concepts

## Components and state

- Foodio components are function components. Local UI state (open or closed dialogs, active tab, search text) is kept with `useState` in the component that needs it.
- The cart is shared through `CartProvider` and the `useCart` hook in `Restaurant Website/foodio/components/CartContext.tsx`. `useCart` throws an error if it is used outside the provider.
- Admin state (menu items, categories, orders) lives in the state of each admin page. Nothing is shared between pages.

## Routing and layout

- Foodio uses the Next.js App Router. Each route is a `page.tsx` under `Restaurant Website/foodio/app`.
- The root layout `Restaurant Website/foodio/app/layout.tsx` wraps every page in `CartProvider`.
- The admin folder has its own layout, `Restaurant Website/foodio/app/admin/layout.tsx`, which adds the sidebar.
- The admin index page `Restaurant Website/foodio/app/admin/page.tsx` redirects to the menu admin page.
- Navigation links are in `Restaurant Website/foodio/components/Navbar.tsx`. The active link is found by comparing `usePathname()` with each link.

## Styling and design tokens

- Tailwind CSS 4 is loaded through PostCSS. Theme colours are declared in `@theme` in `Restaurant Website/foodio/app/globals.css`: primary, cream, accent, text dark and text muted.
- Fonts are set in the root layout with `next/font/google`: Playfair Display (serif) and Inter (sans).
- Layouts use the `md:` and `lg:` breakpoints.

## Validation

- The login and sign-in forms use HTML attributes only: `required` in `LogIn Page/index.html` and `type="email"` in `Restaurant Website/foodio/app/sign-in/page.tsx`.
- The admin item and category modals have their own form handlers. Their rules were not fully checked in this pass (TODO: verify in `Restaurant Website/foodio/components/admin/AddEditItemModal.tsx` and `Restaurant Website/foodio/components/admin/AddEditCategoryModal.tsx`).
- The quantity input in `Restaurant Website/foodio/components/QuantityModal.tsx` ignores values below 1.

## Error handling

- No API exists, so no API error handling exists.
- Foodio has no `error.tsx` or `not-found.tsx` file. Next.js default error pages apply.
- The Express servers have no error middleware. Unknown routes get Express's default 404 response (inferred from Express behaviour).

## Logging

- The LogIn server and the VPS server log one line when they start (`console.log`). They log nothing else.
- Foodio does not log.

## Authentication and authorisation

- Not implemented. The sign-in and register forms call `preventDefault` and do nothing else (`Restaurant Website/foodio/app/sign-in/page.tsx`).
- Admin pages have no access check. The admin layout and the admin pages render for anyone who knows the URL (see R1).
- The LogIn Page and VPS `/login` route do not check credentials.
- The Express servers allow every origin through `cors()` with default options.

## Persistence

- Foodio uses no database and no browser storage. Menu data and sample orders come from TypeScript modules in `Restaurant Website/foodio/data`.
- Cart contents and admin edits are kept in React state. They are lost on page reload.
- Not applicable for the LogIn and VPS projects: they store no data.

## Images

- Foodio uses `next/image` for all food, logo and hero images.
- Local images are under `Restaurant Website/foodio/public/images`. Remote images are allowed only from `images.unsplash.com` (`Restaurant Website/foodio/next.config.ts`). No remote image URL is used in the data files.

## Internationalisation

- Foodio is in English only. The HTML language is set to `en` in the root layout. Prices are written as `$` text in the data and are parsed by removing the `$` sign.

## Configuration

- Foodio has no configuration beyond `next.config.ts` and `tsconfig.json`.
- The VPS server reads `PORT`. The LogIn server uses a fixed port.
