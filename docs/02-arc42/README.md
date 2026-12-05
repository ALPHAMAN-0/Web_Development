# arc42 architecture documentation

The Web_Development repository is a learning collection of four small web projects, written in the [arc42](https://arc42.org) template. Three are small Express and HTML projects: the LogIn Page with its server, the LogIn Server, and the VPS Production Server. The fourth, the Foodio Web App, is a Next.js restaurant site and is the largest part. Each project has its own `package.json` and runs on its own. The projects share no code, no database and no API.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Learning goals, the four projects, quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Runtime and framework versions, module systems, and fixed conventions |
| 3 | [Context and scope](03-context-and-scope.md) | Visitors, admins, the maintainer, npm and Google Fonts, with the ports used |
| 4 | [Solution strategy](04-solution-strategy.md) | Framework, static data, cart state and independent projects, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | The four projects, and the parts inside the Foodio Web App |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: add to cart, confirm order, change order status, submit the LogIn form |
| 7 | [Deployment view](07-deployment-view.md) | Local run commands, the one environment variable, and what is not configured |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | State, routing, styling, validation, errors, logging, authentication (none) and persistence (none) |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to the five ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and five quality scenarios with their current response |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Ordered list of gaps, including the admin access gap and the LogIn form gap |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read section 1 (goals), section 3 (context with the [C4 Level 1 diagram](../03-c4-model/01-system-context.md)), section 4 (strategy) and section 5 (building blocks, with the [C4 Level 2 diagram](../03-c4-model/02-container.md)).

The requirements are in the [traceability matrix](../05-rtm/README.md). The C4 diagrams are in the [C4 model](../03-c4-model/README.md), and the decisions are in the [ADR index](../04-adr/README.md).
