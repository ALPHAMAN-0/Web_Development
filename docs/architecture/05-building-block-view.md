# 5. Building block view

## Level 1: projects in the repository

The three projects do not import each other. The root folder holds only notes and documentation.

```mermaid
flowchart TD
  Root["Root notes and docs"]
  LP["LogIn Page"]
  RW["Restaurant Website foodio"]
  VPS["VPS Production Server"]

  Root -.-> LP
  Root -.-> RW
  Root -.-> VPS
```

The dotted lines mean "described by" (the root notes describe each project). They are not code imports.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Root notes and docs | Project overview, run commands, older architecture notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md` |
| LogIn Page | Login form (HTML and CSS) and a small Express server | `LogIn Page` |
| Foodio | Restaurant site with customer and admin pages | `Restaurant Website/foodio` |
| VPS Production Server | Express server with two routes | `VPS Production/Server` |

Not applicable: no exercise groups. The repository holds applications, not a set of exercises.

## Level 2: LogIn Page

Not applicable: the project has two source files for the frontend and one file for the backend. Level 1 already describes them. Frontend: `LogIn Page/index.html` and `LogIn Page/style.css`. Backend: `LogIn Page/backend/server.js`.

## Level 2: VPS Production Server

Not applicable: one file, `VPS Production/Server/index.js`, holds the whole server.

## Level 2: Foodio

```mermaid
flowchart TD
  Layout["Root layout and routes"]
  Public["Public components"]
  AdminUI["Admin components"]
  Cart["CartContext provider"]
  Data["Data modules"]

  Layout --> Cart
  Layout --> Public
  Layout --> AdminUI
  Public --> Cart
  Public --> Data
  AdminUI --> Data
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Root layout and routes | Fonts, metadata, provider wrapping, page composition | `Restaurant Website/foodio/app` |
| Home page | Navbar, hero, categories and footer | `Restaurant Website/foodio/app/page.tsx` |
| Food menu page | Full menu with filter and search | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` |
| My orders page | List of sample orders with a status stepper | `Restaurant Website/foodio/app/my-orders/page.tsx`, `Restaurant Website/foodio/components/MyOrdersSection.tsx`, `Restaurant Website/foodio/components/OrderCard.tsx` |
| Sign-in page | Sign in and register forms (UI only) | `Restaurant Website/foodio/app/sign-in/page.tsx` |
| Navigation | Sticky navbar, mobile menu, cart badge, cart modal trigger | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/CartModal.tsx` |
| Food cards and quantity | Menu cards and the quantity dialog that adds to cart | `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx`, `Restaurant Website/foodio/components/CategoriesSection.tsx` |
| Hero and footer | Landing hero, circular images and footer | `Restaurant Website/foodio/components/HeroSection.tsx`, `Restaurant Website/foodio/components/CircularImage.tsx`, `Restaurant Website/foodio/components/Footer.tsx` |
| Cart state | Cart items, totals and actions | `Restaurant Website/foodio/components/CartContext.tsx` |
| Admin layout and pages | Sidebar layout; menu items, categories and orders pages | `Restaurant Website/foodio/app/admin/layout.tsx`, `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx`, `Restaurant Website/foodio/app/admin/page.tsx` |
| Admin components | Tables, modals, status dropdown, image picker, sidebar | `Restaurant Website/foodio/components/admin` |
| Data modules | Menu items, categories and sample orders | `Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts` |
| Static assets | Food and logo images | `Restaurant Website/foodio/public/images` |

The admin folder `Restaurant Website/foodio/app/admin` has a `page.tsx` that redirects to `/admin/menu`.
