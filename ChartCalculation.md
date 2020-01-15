[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/ProjectForce/force-app/main/default/aura/ChartCalculation)

This component displays various metrics on the status of projects.

**Attributes**

| name    | type   |
|---------|--------|
| trainingsWithProjects | Integer |
| overlappedProjects | Integer |
| numberOfProjects | Integer |

**Event Handler**

| name | value | action |
|------|-------|--------|
| init | this | c.doInit |

**Server-Side Controller**

[ChartCalculationController](https://github.com/revaturelabs/ProjectForce/wiki/Chart-Calculation-Controller)