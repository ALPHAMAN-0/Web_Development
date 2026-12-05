# 10. Quality requirements

This section gives the quality tree for the goals in [section 1](01-introduction-and-goals.md) and five scenarios. Each scenario states what the code does today. Where the target differs, it is marked as a target.

## Quality tree

```mermaid
flowchart LR
  Q["Quality"]
  Q --> U["Usability"]
  Q --> M["Maintainability"]
  Q --> O["Operability"]
  Q --> S["Security (target)"]
  U --> Q1["Responsive layout (Q-01, NFR-01)"]
  M --> Q2["Typed code (Q-05, NFR-02)"]
  M --> Q3["Consistent file layout (Q-02)"]
  O --> Q4["Configurable port in VPS server (Q-03, NFR-03)"]
  S --> Q5["Access control for admin pages (Q-04, NFR-05)"]
```

Security is included because the code has none. Its scenario is a target, not a current behaviour.

## Quality scenarios

Source, stimulus and response are given for each scenario. Where the repository states no measure, the measure is `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| Q-01 | Usability | A visitor opens the Foodio menu on a phone-width screen. Response: the navbar switches to a hamburger menu below the `md` breakpoint (`Restaurant Website/foodio/components/Navbar.tsx`) | Manual check only. No automated test | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| Q-02 | Maintainability | A developer adds a new Foodio page. Response: a new folder with a `page.tsx` file is added under `Restaurant Website/foodio/app` (see [section 2](02-architecture-constraints.md)) | Target not defined. `npm run build` in `Restaurant Website/foodio` would show a broken page (not run for this record) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| Q-03 | Operability | An operator starts the VPS server on a chosen port. Response: the server listens on the value of `PORT` and logs `Server running on port` (`VPS Production/Server/index.js`) | The start log line shows the port. Without `PORT`, the listen call gets no port (inferred: Node then picks a random free port) | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| Q-04 | Security (target) | A visitor opens an admin URL without signing in. Response today: the admin page renders. Target: the visitor is sent to the sign-in page | Target not met. See R1 in [section 11](11-risks-and-technical-debt.md) | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| Q-05 | Maintainability | A developer changes the cart logic. Response: only `Restaurant Website/foodio/components/CartContext.tsx` holds the logic, and components call `useCart` | Code review. No automated test | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

No performance or availability targets are written in the repository. None are proposed here.

**Evidence:** `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/tsconfig.json`, `Restaurant Website/foodio/components/CartContext.tsx`, `VPS Production/Server/index.js`, `Restaurant Website/foodio/app/admin/layout.tsx`.
