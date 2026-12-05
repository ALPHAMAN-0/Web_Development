# C4 Level 3: Component, Foodio Web App

This diagram zooms into the Foodio Web App, the only container with meaningful internal structure. The other three containers are one file or two small files each, so they have no Level 3 diagram: "No component diagram for LogIn Page, LogIn Server or VPS Production Server: each is one or two files (see Level 2)."

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    admin(["<b>Admin</b><br/>[Person]"])
    subgraph foodioBoundary ["Foodio Web App [Container: Next.js 16]"]
        rootlayout["<b>Root Layout</b><br/>[Component: Next.js layout]<br/>Loads fonts and metadata, wraps every page in Cart Provider"]
        cartprovider["<b>Cart Provider</b><br/>[Component: React Context]<br/>Holds cart items, totals and cart actions"]
        navbar["<b>Navbar</b><br/>[Component: React client component]<br/>Sticky navigation, mobile menu and cart badge"]
        menu["<b>Food Menu Section</b><br/>[Component: React client component]<br/>Filters the menu by category and searches by name"]
        foodcard["<b>Food Card and Quantity Modal</b><br/>[Component: React client component]<br/>Chooses a quantity and adds an item to the cart"]
        cartmodal["<b>Cart Modal</b><br/>[Component: React client component]<br/>Changes quantities, removes items, confirms the order (clears the cart only)"]
        orders["<b>My Orders Section</b><br/>[Component: React client component]<br/>Lists sample orders with a status stepper"]
        signin["<b>Sign-in Page</b><br/>[Component: Next.js page]<br/>Sign-in and register forms (UI only)"]
        adminlayout["<b>Admin Layout</b><br/>[Component: Next.js layout]<br/>Adds the admin sidebar. No access check"]
        adminpages["<b>Admin Pages</b><br/>[Component: Next.js pages]<br/>Menu, categories and orders pages. Edits live in page state"]
        admincomp["<b>Admin Components</b><br/>[Component: React components]<br/>Tables, item and category modals, status dropdown, image picker"]
        data["<b>Static Data Modules</b><br/>[Component: TypeScript modules]<br/>Menu items, categories and sample orders"]
    end

    visitor -->|"Renders pages through<br/>[HTTP]"| rootlayout
    rootlayout -->|"Provides cart to"| cartprovider
    rootlayout -->|"Renders"| navbar
    navbar -->|"Reads item count from"| cartprovider
    navbar -->|"Opens"| cartmodal
    menu -->|"Shows"| foodcard
    foodcard -->|"Adds items through"| cartprovider
    cartmodal -->|"Reads and clears"| cartprovider
    menu -->|"Reads menu from"| data
    orders -->|"Reads sample orders from"| data
    admin -->|"Opens admin pages through"| adminlayout
    adminlayout -->|"Renders"| adminpages
    adminpages -->|"Uses"| admincomp
    adminpages -->|"Reads and edits copies of"| data

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor,admin c4person
    class rootlayout,cartprovider,navbar,menu,foodcard,cartmodal,orders,signin,adminlayout,adminpages,admincomp,data c4component
    style foodioBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Root Layout | Component | Next.js layout | Fonts (Playfair Display, Inter), metadata, wraps pages in the provider | `Restaurant Website/foodio/app/layout.tsx` |
| Cart Provider | Component | React Context | Cart items, merge by name, totals, `useCart` hook | `Restaurant Website/foodio/components/CartContext.tsx` |
| Navbar | Component | React client component | Sticky nav, mobile menu below the `md` breakpoint, cart badge | `Restaurant Website/foodio/components/Navbar.tsx` |
| Food Menu Section | Component | React client component | Category filter and name search. The Sort button has no handler | `Restaurant Website/foodio/components/FoodMenuSection.tsx`, `Restaurant Website/foodio/app/food-menu/page.tsx` |
| Food Card and Quantity Modal | Component | React client component | Menu card and the dialog that adds to the cart | `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx` |
| Cart Modal | Component | React client component | Quantity change, remove, total. "Confirm Order" clears the cart and stores nothing | `Restaurant Website/foodio/components/CartModal.tsx` |
| My Orders Section | Component | React client component | Sample order list and status stepper | `Restaurant Website/foodio/components/MyOrdersSection.tsx`, `Restaurant Website/foodio/components/OrderCard.tsx`, `Restaurant Website/foodio/app/my-orders/page.tsx` |
| Sign-in Page | Component | Next.js page | Sign-in and register forms. Submit calls `preventDefault` and nothing else | `Restaurant Website/foodio/app/sign-in/page.tsx` |
| Admin Layout | Component | Next.js layout | Sidebar around the admin pages. No access check. The Sign Out button has no handler | `Restaurant Website/foodio/app/admin/layout.tsx`, `Restaurant Website/foodio/components/admin/AdminSidebar.tsx` |
| Admin Pages | Component | Next.js pages | Menu, categories and orders pages. `/admin` redirects to `/admin/menu` | `Restaurant Website/foodio/app/admin/page.tsx`, `Restaurant Website/foodio/app/admin/menu/page.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx` |
| Admin Components | Component | React components | Tables, item and category modals, status dropdown, image picker | `Restaurant Website/foodio/components/admin` |
| Static Data Modules | Component | TypeScript modules | Menu items, categories and sample orders. Edits are copies in page state | `Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Root Layout | Cart Provider | Wraps every page | React render tree |
| Navbar | Cart Provider | Reads the item count | `useCart` |
| Navbar | Cart Modal | Opens the cart dialog | React state |
| Food Card and Quantity Modal | Cart Provider | Adds an item with a quantity | `addItem` |
| Cart Modal | Cart Provider | Reads the cart, removes items, clears it on confirm | `useCart` |
| Food Menu Section | Static Data Modules | Reads menu items and categories | ES module import |
| My Orders Section | Static Data Modules | Reads sample orders | ES module import |
| Admin Layout | Admin Pages | Renders the page inside the sidebar layout | Next.js nested layout |
| Admin Pages | Admin Components | Uses tables and modals | React props and callbacks |
| Admin Pages | Static Data Modules | Edits copies in React state. Nothing is saved | ES module import and `useState` |

The Sign-in Page is a route with no link to the cart or the data. The Food Card and Quantity Modal shows its dialog from the menu page.

**Evidence:** the `Restaurant Website/foodio/app` and `Restaurant Website/foodio/components` folders, `Restaurant Website/foodio/data`, and the imports in those files.
