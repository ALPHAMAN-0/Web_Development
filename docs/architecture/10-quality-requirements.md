# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  Q["Quality"]
  Q --> U["Usability"]
  Q --> M["Maintainability"]
  Q --> O["Operability"]
  Q --> S["Security"]
  U --> U1["Responsive layout"]
  M --> M1["Typed code"]
  M --> M2["Consistent file layout"]
  O --> O1["Configurable port in VPS server"]
  S --> S1["Access control for admin pages"]
```

The tree lists the goals from [section 1](01-introduction-and-goals.md). Security is included because the code currently has none. Its scenario is a target, not a current behaviour.

## Quality scenarios

Each scenario states what happens today. Where the target differs, it is marked as a target.

| ID | Quality | Scenario | Response today | Measure |
|----|---------|----------|----------------|---------|
| Q-01 | Usability | A visitor opens the Foodio menu on a phone-width screen | The navbar switches to a hamburger menu below the `md` breakpoint (`Restaurant Website/foodio/components/Navbar.tsx`) | Manual check. No automated test. |
| Q-02 | Maintainability | A developer adds a new Foodio page | A new folder with `page.tsx` is added under `Restaurant Website/foodio/app` (see [section 2](02-architecture-constraints.md)) | `npm run build` in `Restaurant Website/foodio` completes (not run in this pass) |
| Q-03 | Operability | An operator starts the VPS server on a chosen port | The server listens on the value of `PORT` and logs `Server running on port` (`VPS Production/Server/index.js`) | Start log line shows the port. Without `PORT` the listen call gets no port (inferred: Node then picks a random free port). |
| Q-04 | Security (target) | A visitor opens an admin URL without signing in | The admin page renders (no check). Target: the visitor is sent to the sign-in page. | Target not met. See R1 in [section 11](11-risks-and-technical-debt.md). |
| Q-05 | Maintainability | A developer changes the cart logic | Only `Restaurant Website/foodio/components/CartContext.tsx` holds the logic. Components call `useCart`. | Code review. No automated test. |

No performance or availability targets are written in the repository. None are proposed here.
