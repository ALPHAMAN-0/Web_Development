# 6. Runtime view

Four scenarios show how the code runs. The first three are in Foodio. The fourth is the LogIn form, which shows what happens today. The participant names match [C4 Level 2](../03-c4-model/02-container.md) and [Level 3](../03-c4-model/03-component.md).

## Scenario 1: add an item to the cart

A visitor adds a menu item with a chosen quantity. The code is in `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx` and `Restaurant Website/foodio/components/CartContext.tsx`.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant FC as Food Card
  participant QM as Quantity Modal
  participant CC as Cart Provider
  participant NB as Navbar

  V->>FC: Click Add to Cart button
  FC->>QM: Open with isOpen true
  V->>QM: Set quantity and click Add to cart
  QM->>CC: addItem with name, price, image, quantity
  CC-->>NB: totalItems changes, badge updates
  QM->>FC: onClose closes the dialog
```

If the same item name is added again, the quantities are added together. The price is parsed from the text price (`"$15.00"`) into a number.

## Scenario 2: confirm the order in the cart

The cart dialog is in `Restaurant Website/foodio/components/CartModal.tsx`. Confirming the order clears the cart in memory. No network request is made and no order is saved.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant NB as Navbar
  participant CM as Cart Modal
  participant CC as Cart Provider

  V->>NB: Click cart icon
  NB->>CM: isOpen true
  V->>CM: Click "Confirm Order"
  CM->>CC: clearCart
  CM->>NB: onClose, dialog closes
  Note over CC: Cart is empty and nothing is stored
```

## Scenario 3: admin changes an order status

The admin orders page is `Restaurant Website/foodio/app/admin/orders/page.tsx`. The status control is `Restaurant Website/foodio/components/admin/StatusDropdown.tsx`. The change lives in the page state only, so a page reload restores the sample data.

```mermaid
sequenceDiagram
  participant A as Admin
  participant SD as Status Dropdown
  participant OT as Orders Table
  participant P as Admin Pages

  A->>SD: Choose a new status
  SD->>OT: onChange with status
  OT->>P: onStatusChange with id and status
  P->>P: Replace the order in the list
  P-->>OT: Table re-renders with new status
```

No access check runs before this. The admin layout (`Restaurant Website/foodio/app/admin/layout.tsx`) renders for anyone who knows the URL. See [risks](11-risks-and-technical-debt.md), R1.

## Scenario 4: submit the LogIn form (current behaviour)

The form in `LogIn Page/index.html` has two required fields and a submit button. It has no `method`, no `action` and no script. The HTML default is a GET request to the same page, so the browser reloads `index.html` with the field values in the URL (inferred from standard HTML form behaviour). The LogIn Server is never called. This is a known gap and a security risk (see R2).

```mermaid
sequenceDiagram
  participant V as Visitor
  participant F as Login form in index.html
  participant B as Browser
  participant S as LogIn Server port 3001

  V->>F: Fill username and password, click Login
  F->>B: Submit with default GET to same page
  B-->>V: Page reloads with values in the URL
  Note over S: No request reaches this server
```

**Evidence:** `Restaurant Website/foodio/components/FoodCard.tsx`, `Restaurant Website/foodio/components/QuantityModal.tsx`, `Restaurant Website/foodio/components/CartContext.tsx`, `Restaurant Website/foodio/components/CartModal.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx`, `Restaurant Website/foodio/components/admin/StatusDropdown.tsx`, `LogIn Page/index.html`.
