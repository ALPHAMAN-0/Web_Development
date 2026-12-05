# C4 model

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, from the whole system down to its parts. Each page here is one level. The diagrams are the single source for the names used in [arc42](../02-arc42/README.md) and the [ADRs](../04-adr/README.md).

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The collection as one box, its people and external systems | Everyone |
| 2 | [02-container.md](02-container.md) | The four runnable projects and how they talk to users | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the Foodio Web App | Developers |
| 4 | [04-code.md](04-code.md) | Classes or entities of one component (only where it helps) | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the projects run (local development, VPS) | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Names are the same on every level, in arc42 and in the ADRs. The names list is in [01-system-context.md](01-system-context.md).
6. Only what exists. Every element and arrow is backed by code or config, and the evidence is listed under each diagram.

The data stores are not drawn. The projects keep no database and no browser storage. Foodio data lives in TypeScript modules, shown as the Static Data Modules component on Level 3.
