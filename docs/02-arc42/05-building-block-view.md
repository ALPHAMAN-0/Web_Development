# 5. Building block view

This section lists the parts of the repository and what each one holds.

## Level 1: the projects

The four runnable parts are on [C4 Level 2: Container](../03-c4-model/02-container.md). The three projects do not import each other. The root folder holds only notes.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Root notes | Project overview, run commands, older architecture notes. They are not code | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md`, and the short notes `Foodio_*.md`, `LogIn_*.md`, `VPS_*.md` |
| LogIn Page | Login form (HTML and CSS) | `LogIn Page/index.html`, `LogIn Page/style.css` |
| LogIn Server | Express server with one route (`GET /`) | `LogIn Page/backend/server.js` |
| Foodio Web App | Restaurant site with customer and admin pages | `Restaurant Website/foodio` |
| VPS Production Server | Express server with two routes | `VPS Production/Server/index.js` |

Not applicable: no exercise groups. The repository holds applications, not a set of exercises.

## Level 2: LogIn Page and LogIn Server

Not applicable: the two parts are one HTML file, one stylesheet and one server file. Level 1 already describes them.

## Level 2: VPS Production Server

Not applicable: one file, `VPS Production/Server/index.js`, holds the whole server.

## Level 2: Foodio Web App

The component diagram is on [C4 Level 3: Component](../03-c4-model/03-component.md). The table below gives the same parts with their source paths.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Root layout | Fonts, metadata, and the `CartProvider` wrapper | `Restaurant Website/foodio/app/layout.tsx` |
| Home page | Navbar, hero, categories and footer | `Restaurant Website/foodio/app/page.tsx` |
| Food menu page | Full menu with category filter and search | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/components/FoodMenuSection.tsx` |
| My orders page | Sample orders with a status stepper | `Restaurant Website/foodio/app/my-orders/page.tsx`, `Restaurant Website/foodio/components/MyOrdersSection.tsx`, `Restaurant Website/foodio/components/OrderCard.tsx` |
| Sign-in page | Sign-in and register forms (UI only) | `Restaurant Website/foodio/app/sign-in/page.tsx` |
| Navigation | Sticky navbar, mobile menu, cart badge, cart modal trigger | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/CartModal.tsx` |
| Food cards and quantity | Menu cards and the quantity dialog that adds to the cart | `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx`, `Restaurant Website/foodio/components/CategoriesSection.tsx` |
| Hero and footer | Landing hero, circular images and footer | `Restaurant Website/foodio/components/HeroSection.tsx`, `Restaurant Website/foodio/components/CircularImage.tsx`, `Restaurant Website/foodio/components/Footer.tsx` |
| Cart state | Cart items, totals and actions | `Restaurant Website/foodio/components/CartContext.tsx` |
| Admin layout and pages | Sidebar layout; menu, categories and orders pages; `/admin` redirects to the menu page | `Restaurant Website/foodio/app/admin/layout.tsx`, `Restaurant Website/foodio/app/admin/page.tsx`, `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx` |
| Admin components | Tables, item and category modals, order details modal, status dropdown, image picker, sidebar | `Restaurant Website/foodio/components/admin` |
| Data modules | Menu items, categories and sample orders | `Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts` |
| Static assets | Food and logo images | `Restaurant Website/foodio/public/images` |

## Important interfaces

- **Cart interface:** `useCart()` returns the items, `addItem`, `removeItem`, `updateQuantity`, `clearCart`, `totalAmount` and `totalItems` (`Restaurant Website/foodio/components/CartContext.tsx`). Components use it instead of their own state.
- **Data types:** `FoodItem`, `AdminFoodItem`, `Order`, `OrderItem` and `OrderStatus` (`Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts`).
- **HTTP routes:** the LogIn Server has `GET /`. The VPS Production Server has `GET /` and `GET /login`. No route accepts a request body.

**Evidence:** the folder listing of the repository, `Restaurant Website/foodio/app`, `Restaurant Website/foodio/components`, `Restaurant Website/foodio/data`, `LogIn Page/backend/server.js`, `VPS Production/Server/index.js`.
